<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Firmware trace and HWPerf

The firmware offers two observability channels: a **circular trace** (log events for
debugging) and **HWPerf** (binary performance packets). Both go to shared-memory buffers
that the host reads. With the mainline driver, **only the trace is consumed**: HWPerf is
optional for a mainline-compatible reimplementation.

> **Provenance.** Trace layout, groups, entry format and the host side: **P**
> (`pvr_rogue_fwif.h`, `pvr_rogue_fwif_sf.h`, `pvr_fw_trace.c`). Values seen at run time:
> **O**.

## Firmware trace (`rogue_fwif_tracebuf`)

- Control structure `rogue_fwif_tracebuf`: `log_type`, one `rogue_fwif_tracebuf_space`
  per thread (`trace_pointer`, `trace_buffer_fw_addr`, `assert_buf`),
  `tracebuf_size_in_dwords`, `tracebuf_flags`. The ring is 12000 dwords.
- `log_type` selects the active **log groups** (`ROGUE_FWIF_LOG_TYPE_GROUP_*`, mask
  `ROGUE_FWIF_LOG_TYPE_GROUP_MASK = 0x80007FFE`) plus bit 0 `ROGUE_FWIF_LOG_TYPE_TRACE`
  (trace on). The mainline host always sets bit 0 when any group is enabled. Value seen:
  `0x4FFE` (groups) / `0x4FFF` (groups + trace).
- The host changes the groups with KCCB `ROGUE_FWIF_KCCB_CMD_LOGTYPE_UPDATE` (after writing
  `log_type`) and reads the ring (mainline debugfs `trace_0`, mask in `trace_mask`, initial
  mask from the `init_fw_trace_mask` module parameter).

### Entry format

Each entry is: one **SFID** word `0x70000000 | (n_params << 16) | (group << 12) | id`, a
64-bit timestamp, then `n_params` 32-bit parameters. An entry is valid if
`(word & 0xFFF00000) == 0x70000000`. The host decodes the SFID against the public table of
format strings (`pvr_rogue_fwif_sf.h`), so **the reimplementation must emit the SFIDs and
parameter counts exactly as in that table** for the host to print them. Group and id
numbers used in these documents are listed in [trace-ids](trace-ids.md).

### Useful events for validation

| Event (decoded text) | Group / id | Meaning |
|---|---|---|
| `Kick TA` / `Kick 3D` / `Kick 3D TQ` / `Kick Compute` | MAIN 119 / 120 / 121 / 122 | a data master was started |
| `Client command header DM = …, client CCB = …, cmd = …` | MTS 9 | dispatch of a cCCB command |
| `cCCB Woff update = …, DM = …, FWCtx = …` | MAIN 14 | the host updated a cCCB write offset |
| `KCCB Slot …: Cmd=0x…, OSid=…` / `Return value …` | MTS 19 / 17 | Kernel CCB command processed |
| `HW poll … failed (reg:… val:…)` | HWR 13 | hardware poll failed → HWR path |
| `Discarded cmd on DM… FWCtx=…` | HWR 14 | command discarded during HWR |
| `GPU ready to be powered down` / `GPU deinit` / `GPIO disabled` | POW 6 / MAIN 144 / MISC 4 | power-off sequence |
| `Unknown Client CCB Command …` | MAIN 171 / 172 | unknown command type in a cCCB |

## HWPerf

- HWPerf is controlled by `ROGUE_FWIF_INICFG_HWPERF_EN` and by the KCCB commands
  `ROGUE_FWIF_KCCB_CMD_HWPERF_UPDATE_CONFIG`, `HWPERF_CTRL_BLKS`,
  `HWPERF_CONFIG_ENABLE_BLKS`, `HWPERF_SELECT_CUSTOM_CNTRS`, `HWPERF_CONFIG_BLKS`
  (`rogue_fwif_hwperf_ctrl` and related structures are public).
- The **packet format** of the HWPerf stream is **not** in the public headers, and the
  mainline driver does not read it. A mainline-compatible reimplementation may accept the
  HWPerf KCCB commands, return `CMD_EXECUTED`, and emit no packets.
- The cCCB `ROGUE_FWIF_CCB_CMD_TYPE_NULL` (210) command must still be processed (fences and
  updates) even if HWPerf is not implemented.

### Counters for pipeline statistics (answers Q59)

> **Provenance.** **O**: every group and bit of five counter blocks (geometry, rasterisation, hub, texture and shader) was tried with draws and dispatches of
> known size. The names of the registers are public (**P**).

**1. What is counted exactly.** `SELECT0` = mask of bits, `group << 16`, `mode << 21`. With mode 0 the counter counts the cycles in which the bit is set; with
mode 1 it adds up the value of the masked bits.

| Value | Block | `SELECT0` | Result |
|---|---|---|---|
| Primitives that enter | `ROGUE_CR_TA_PERF` (`0x7600`) | `0x00008000` | exact, up to 4 194 304 |
| Primitives fully outside of the volume | same | `0x00002000` | exact, also in 6 scenes of random triangles |
| Primitives that face away (culling on) | same | `0x00001000` | exact in regular scenes and in 5 of 6 random ones; 476 instead of 477 in the other. **Includes** those that are also outside |
| Primitives that leave, after clipping **and** culling | same | `0x00070080` | exact in regular scenes. In random ones it is higher than the primitives that are left, which fits a count of the parts of each clipped primitive; not checked one by one |
| Vertex shader invocations | hub, `ROGUE_CR_HUB_BIFPMCACHE_PERF` (`0x7800`) | `0x000D0001` | exact, also with indices that reuse vertices |
| Fragments, times 2 | `ROGUE_CR_RASTERISATION_PERF` (`0x7700`) | `0x0023001F` | exact **without a depth test**: equal to a precise occlusion query, up to 12 719 498 |
| Workgroups | hub, `0x7800` | `0x00100020` | exact, tried with 32 invocations per workgroup |

- **Input vertices** have no counter. For a direct draw the driver knows the number.
- **Compute invocations** are the workgroups times the local size.
- **Fragments with a depth test:** half of the counter was not even an integer in one test. Don't use it there. It also counts what is visible to the
  rasteriser, not each start of a shader.
- **Clipper output** in Vulkan comes before culling, and no counter gives it directly. Primitives that leave plus those that face away is only an
  estimate: the second value also has primitives that are fully outside, and counts a clipped primitive once and not once for each part. Whether that is good enough for the rules of Vulkan was not tested.

The other registers of a block:

| Block | Control | `SELECT0` | Counter 0 |
|---|---|---|---|
| geometry (it has 4 counters, 8 bytes apart) | `0x7600` | `0x7608` | `0x7650` |
| rasterisation | `0x7700` | `0x7708` | `0x7750` |
| hub | `0x7800` | `0x7808` | `0x7850` |

Control: bit 0 enables, bits 1 to 4 clear the counters.

**2. Inside a job.** No way was found to read them between two draws. They are plain registers: read them before and after a job. A query that starts or
ends inside a job needs the job to be split there.

**3. What changes the counts.**

- **Another context that runs at the same time** is counted too: two processes gave the sum of both. Every data master that a counter covers must
  be alone.
- **Large geometry** that needs much of the parameter buffer: the geometry counts stay exact. It was not checked that a partial render happened in
  these tests, so its effect is not known.
- **A render that is stored and resumed:** not measured.

**4. Setup and cost.** The control and selection registers are enough, with the normal clock gating. The jobs take the same time with the counters on
(2.000 ms against 1.995 ms). A power-off of the GPU clears all of them, so set them again after each power-on.

> The trace is the main **functional validation** tool for the reimplementation: comparing
> the sequence of events (kicks, command headers, completions, power) with the expected one
> confirms the behaviour without looking at the original binary.
