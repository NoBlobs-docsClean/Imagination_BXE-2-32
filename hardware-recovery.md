<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Hardware recovery (HWR)

HWR (*hardware recovery*) detects a hung or faulting GPU and recovers it without bringing
down the firmware or the host.

> **Provenance.** Flags, enums, the HWR log layout and the cleanup contract: **P**
> (`pvr_rogue_fwif.h`, `pvr_fw.c`, `pvr_ccb.c`). Recovery flow and timing: **O** (trace) +
> **D**.

## Detection

- **MMU fault / page fault:** the MMU page-fault event in `ROGUE_CR_EVENT_STATUS` (or a
  diversion through the fault page, see [memory-model](memory-model.md)) indicates an
  invalid access by a job. The IRQ task sees the event.
- **Failed hardware poll:** the firmware polls GPU registers (e.g. waiting for a bit in
  `ROGUE_CR_EVENT_STATUS` after a kick). If a poll fails (unexpected value or timeout), the
  firmware records the poll address/mask/count in `rogue_fwif_sysdata.cr_poll_addr`,
  `cr_poll_mask`, `cr_poll_count` and triggers HWR (HWR type `ROGUE_HWRTYPE_POLLFAILURE`).
  Trace HWR id 13 `HW poll … failed (reg:… val:…)`.
- **Watchdogs:** the BG task checks the deadlines armed at each kick (see the per-DM
  execution state in [scheduler](scheduler.md)). A DM that does not finish in time is an
  overrun (`ROGUE_HWRTYPE_OVERRUN`).
- **Progress check:** separately from the deadline, a periodic check compares the DM's progress
  registers and its USC slots. A DM in which nothing moves for several checks is a **lockup**,
  long before `max_deadline_ms`. See [progress check](#progress-check-answers-q45).

## Progress check (answers Q45)

> **Provenance.** Unless marked otherwise: **D**, from the v1.1 image. *Measured* is **O**, at 307.2 MHz with Linux 7.4 and Mesa. *Modified*
> means the original image with a single behaviour changed.

The progress check is separate from `max_deadline_ms`. Both are evaluated by the same periodic check, first
the deadline and then the progress.

### Period and budget

There is one timer per data master, armed at the kick and again after each check. The period is **31250 ticks** of
`ROGUE_CR_TIMER`, i.e. 8 million core cycles: 13 ms at 614.4 MHz.

- Each kick receives a budget of checks: **4**, or **16** for compute.
- A check that sees progress sets the budget to 3, or 15 for compute.
- A check that sees none takes 1 away.
- At 0: if another data master is known to be progressing (bit 4 of `hwr_state_flags`), this one receives
  one more check. Otherwise it is a **lockup**.

**Measured (original, BXE at 307.2 MHz).** One tick is 256 core cycles.

| What | Value |
|---|---|
| Time between two checks | 31322 to 31336 ticks, mean 31324, over 1149 intervals: 26.1 ms (13.05 ms at 614.4 MHz) |
| Budget of compute | the first check leaves 15, then 14 after each check with progress, so 16 at the kick and 15 later |
| Budget of geometry and fragment | the first check leaves 3, then 2, so 4 at the kick and 3 later |
| Compute job in which nothing moves | lockup **533550 ticks** after the kick: 445 ms (222 ms at 614.4 MHz) |

The stopped job was a work-group in which half of the invocations wait for a barrier that the others never reach. It was declared at the
**17th** check, not at the 16th: the first two checks still saw progress, and 15 without progress followed. For the same reason
a geometry or fragment should take about 5 checks, or 65 ms at 614.4 MHz (*calculated, not measured*).

The check does nothing for a data master that is idle or stopped by the out-of-memory handling. While a
shader breakpoint is active it only arms the timer again.

### What is sampled

On every core that runs the job. All registers are 64 bits wide:

| Data master | Registers |
|---|---|
| Geometry | `0x40E0`, `0x4600` (selector `0x8000`), `0x5000`, `0x5020`, `0x5028`, `0x5030`, `0x5060` |
| Fragment, transfer | `0x40D8`, `0x4600` (selector `0x8000`), `0x5038`, `0x5040`, `0x5048`, `0x5050`, `0x5058` (selector `0x83E0`), `0x5068` (selector `0x8238`) |
| Compute | `0x40F8`, `0x4600` (selector `0x8000`) |

A *selector* is a register that chooses which instance is read: write the index (0 here) to it by broadcast before the read.

Public names (**P**, `pvr_rogue_cr_defs.h`). The other registers of the table have no name there:

| Address | Name | Address | Name |
|---|---|---|---|
| `0x5000` | `ROGUE_CR_USC_UVS0_CHECKSUM` | `0x5048` | `ROGUE_CR_TFPU_PLANE0_CHECKSUM` |
| `0x5020` | `ROGUE_CR_PPP_SIGNATURE` | `0x5050` | `ROGUE_CR_TFPU_PLANE1_CHECKSUM` |
| `0x5028` | `ROGUE_CR_TE_SIGNATURE` | `0x5058` | `ROGUE_CR_PBE_CHECKSUM` |
| `0x5030` | `ROGUE_CR_VCE_CHECKSUM` | `0x5060` | `ROGUE_CR_PDS_DOUTM_STM_SIGNATURE` |
| `0x5038` | `ROGUE_CR_ISP_PDS_CHECKSUM` | `0x5068` | `ROGUE_CR_IFPU_ISP_CHECKSUM` |
| `0x5040` | `ROGUE_CR_ISP_TPF_CHECKSUM` | `0x8238` | `ROGUE_CR_RASTERISATION_INDIRECT` |
| | | `0x83E0` | `ROGUE_CR_PBE_INDIRECT` |

"No progress" needs **all** of these to be unchanged since the previous check:

1. the registers of the table;
2. the number of USC slots that the data master occupies. `0x4178` and `0x4180` hold one nibble per
   slot, for 32 slots, with 0 = geometry, 1 = fragment, 2 = compute;
3. the state register of each of those slots, `0x41D8 + 8 * slot`, against the value **saved at the previous check** and between reads
   in a row (next section).

The slots are examined only when the registers of the table have not changed.

### Reads of the slot state (answers Q56)

> **Provenance.** The rule: **D**. The table: **O**, original image at 307.2 MHz.

- The 64-bit state of a slot is compared with the value **saved at the previous check**. A difference is progress.
- If it is equal, the slot is read again a few times in a row, without a delay. A difference between these reads is progress too.
- One slot with progress is enough for the whole data master.
- Every check must leave a recent value of **every** slot of the data master for the next one.

How many times to read again, and in which order to look at the slots, is the choice of the implementation.

So the state **is** compared with the previous check. That is what makes the test safe for a shader that changes its state rarely: the two values are
26 ms apart, not some cycles.

| Job | Checks where the registers did not change | Slot examined |
|---|---|---|
| Fragment, 16x16 pixels, 4 samples, loop of 1.5 million rounds | 224 of 971 | the **first** slot already showed progress, in all 226 checks of slots |
| Compute stopped at a barrier | 15 | its only slot kept the same value in all 15, then lockup |

In the stopped job, all the reads of the slot took less than 55 ticks (46 us), which fits reads without a delay.

### Long shaders

A shader that works changes its slot state, so it counts as progress, for as long as
it runs. An endless loop does the same and goes to the **deadline**. A job in which nothing moves
is caught by the **progress check**.

**Measured (original, BXE):** an endless loop, in compute and in a fragment shader, passed every progress check and ended at the
**30 s deadline** (36000000 ticks) with reset reason 3. The stopped compute job described above ended with reset reason 1.

### What is reported

| Case | `hwr_type` | Reset reason, culprit | Reset reason, others | Counter |
|---|---|---|---|---|
| Lockup | 0 (unknown failure), unless a page fault or a failed poll explains it | 1, guilty lockup | 2, innocent lockup | `hwr_dm_locked_up_count` |
| Deadline | 1 (overrun) | 3, guilty overrunning | 4, innocent overrunning | `hwr_dm_overran_count` |

If **several** data masters were running at a lockup, none can be blamed and **all** are reported as
innocent (2). In a deadline the culprit is known, because it is the owner of the timer.

## Recovery flow

```
detect a fault (MMU fault / poll / watchdog)
   └─ rogue_fwif_sysdata.hwr_state_flags: clear HARDWARE_OK, set RESET_IN_PROGRESS
      (+ GENERAL_LOCKUP / DM_STALLING / FW_FAULT as applicable)
   └─ hold scheduling (trace HWR id 8 "Hold scheduling due lockup …")
   └─ for each DM: "DM… ready for HWR" (HWR id 32)
   └─ identify the culprit: "Analysis DM…: Lockup FWCtx … Need to skip to next command" (HWR id 28)
   └─ "Begin hardware reset (HWR Counter=…)" (HWR id 61):
        reset the GPU core (ROGUE_CR_SOFT_RESET), flush/invalidate the SLC
   └─ "HWR: Reset HW" (MAIN id 27), "GPU Units init" (MAIN id 69)
   └─ "Finished hardware reset (HWR Counter=…)" (HWR id 62)
   └─ per-DM recovery:
        - discard the failed command ("Discarded cmd on DM… FWCtx=…", HWR id 14)
        - move the context to the next safe command ("Recovery DM…: FWCtx … skipped to
          command @ …", HWR id 24)
        - update hwr_recovery_flags[DM] and the HWR counters
        - "Recovery DM…: DM fully recovered" (HWR id 25)
   └─ ask the host for FREELISTS_RECONSTRUCTION if needed (see partial-render-spm)
   └─ hwr_state_flags = HARDWARE_OK (| DM_RUNNING_OK); reschedule
```

`hwr_state_flags` bits (public): `ROGUE_FWIF_HWR_HARDWARE_OK` bit 0,
`RESET_IN_PROGRESS` bit 1, `GENERAL_LOCKUP` bit 3, `DM_RUNNING_OK` bit 4, `DM_STALLING`
bit 5, `FW_FAULT` bit 6, `RESTART_REQUESTED` bit 7.

Observed: from lockup to recovery, about 0.43 ms. See
[observed-sequences](observed-sequences.md).

## Reset sequence (answers the clean team's Q11)

The complete ordered sequence run from the IRQ task once a lockup/fault is confirmed
(**D**/**O**):

1. **Stop the DMs** and hold scheduling (HWR state `RESET_IN_PROGRESS`).
2. **Wait for the SLC to go idle** — poll `ROGUE_CR_SLC_STATUS0` (bit 2
   `FLUSH_INVAL_PENDING` clear), after a flush/invalidate via `ROGUE_CR_SLC_CTRL_FLUSH_INVAL`.
3. **Disable partial renders** (`ROGUE_CR_PM_PARTIAL_RENDER_ENABLE = 0`).
4. **Pulse `ROGUE_CR_SOFT_RESET`** through the **XPU broadcast** bank, then release it:
   - assert: low word (`0x0100`) = `0xF3FFFC1D`, high word (`0x0104`) = `0xFFEFFFF8`, then the
     same with bit 34 set too, after the data cache is written back
     ([details](#detailed-bus-quiesce-and-pmta-state-reset-during-hwr-answers-q29b-item-4-do));
   - release: first `0x13FFFC1D`/`0xFFEFFE00`, then both words = 0.

   These bits reset the GPU data-master/pipeline units **but not the MIPS core or the MTS
   (Garten) wrapper**, so the firmware keeps running. With `LAYOUT_MARS` present the MIPS
   core sits in its own (MARS) power/reset domain, consistent with these bits not touching
   it. The firmware does **not** use `ROGUE_CR_SOFT_RESET2` in recovery. (Earlier
   versions of this spec gave `0x13FFFC1D`/`0xFFEFFE00` as the assert value. It is the first
   write of the release.)
5. **Re-initialise the GPU units** — re-run the whole GPU-units init (exec bases, SLC,
   unit defaults, event routing), i.e. section A of [boot-gpu-init](boot-gpu-init.md), and
   **rebuild the BIF page-catalogue slots** (`ROGUE_CR_BIF_CAT_BASE1..7`).
6. **Per-DM recovery:** skip/retire the guilty command, clear the DM lockup flags and its
   events (`ROGUE_CR_EVENT_CLEAR`), request freelist reconstruction if needed.
7. **Resume scheduling** — set `hwr_state_flags = HARDWARE_OK` and **kick the MTS**
   (`ROGUE_CR_MTS_SCHEDULE`).

So the clean team's draft order ("soft reset → SLC flush/invalidate → GPU units init →
re-enable MTS routing") is close but incomplete: the SLC wait and **disable partial
renders** come **before** the reset; the reset is a **pulse** (not assert-and-hold); after
it, **re-init the units and rebuild the BIF catalogue** and then do the **per-DM
skip/retire** before kicking the MTS. The MTS per-DM event routing is re-established as part
of the units re-init (section B of boot-gpu-init).

### Detailed bus quiesce and PM/TA state reset during HWR (answers Q29b item 4, D/O)

When a geometry/fragment lockup occurs, `SOFT_RESET` alone is not enough to leave PM/TA
usable for subsequent renders. The full per-core reset and PM/TA state teardown is:

1. **Quiesce BIF/MMU/SLC before `SOFT_RESET`:**
   - stall BIF/MMU requests (`CR[0x1340] |= 1`), poll `CR[0x1350] & 0xFF == 0` and
     `CR[0x1338] & 0xFFFF == 0`;
   - invalidate the MMU caches (`BCAST[0x3818] = 0x10`, `BCAST[0x12A0] = 0x0C`, `BCAST[0x1348] = 1`,
     each with its poll; corrected by Q51, earlier versions said `0x1C`), issue a MIPS write barrier;
   - poll `CR[0x03C8] & 0x20 == 0x20` and `CR[0x3898] & 0xFF == 0xFF` (SLC idle).
2. **Two-stage `SOFT_RESET` assert and release:**
   - assert `BCAST[0x0100] = 0xF3FFFC1D`, `BCAST[0x0104] = 0xFFEFFFF8`, and read both words back;
   - write back the whole D-cache + write barrier;
   - write `BCAST[0x0100] = 0xF3FFFC1D`, `BCAST[0x0104] = 0xFFEFFFFC` (the same value plus bit 34) and read `0x0100`;
   - release: write `0x13FFFC1D`/`0xFFEFFE00`, read `0x0100`, then write `0` to both words.
3. **Post-reset unit & cache cleanup:**
   - re-run GPU-units init ([boot-gpu-init](boot-gpu-init.md) section A);
   - unstall BIF/MMU (`CR[0x1340] &= ~1`);
   - write `BCAST[0x1608] = 0x78001` and poll `0x1608` bit 0 == `0`;
   - flush/invalidate SLC (`BCAST[ROGUE_CR_SLC_CTRL_FLUSH_INVAL] = 1`, poll
     `ROGUE_CR_SLC_STATUS0` bit 2 == `0`);
   - rebuild the BIF page-catalogue table.
4. **Reset PM/SPM hardware and firmware tracking state:**
   - unpause PM allocation and deallocation: `BCAST[0x02A0] = CR[0x02A0] & ~3`;
   - disable partial renders: `BCAST[ROGUE_CR_PM_PARTIAL_RENDER_ENABLE] = 0`;
   - reset internal SPM state and SPM flags to `0`;
   - **clear all tracked active PM HWRTData slots (PM ctx 0 and 1) and all tracked loaded
     PM freelist slots to `0`** so the next geometry/fragment kick reloads them from scratch;
   - **request `ROGUE_FWIF_FWCCB_CMD_FREELISTS_RECONSTRUCTION`** from the host for every
     freelist that was loaded in any PM slot or attached to any active HWRTData. Because
     `SOFT_RESET` discards the PM's live page-allocation state, skipping freelist
     reconstruction leaves the freelists inconsistent and causes subsequent geometry kicks
     (including on HWRTData 0) to stall;
   - in DM 2 (GEOM) per-DM recovery, clear `hwrtdata.flags` bit 10 (`0x400`, mid-TA context
     store resume flag);
   - **do not clear `hwrtdata.geom_caches_need_zeroing` (`+0x114`)** during HWR. Leaving it
     `1` causes the **next** `FIRSTKICK` on that HWRTData to CPU-zero the TPC
     (`tail_ptrs_dev_addr`, `tpc_size`) and RTC (`rtc_dev_addr`, `0x300` bytes — which is
     what emits `Zero RTC for FWCtx`), followed by `CR[0x0258] = 1`, `0x0290`/`0x0198`, and
     `0x0C68 = 1` (see [kick-geometry-ta](kick-geometry-ta.md)).
   - HWR does **not** touch `0x0D20` directly; the next geometry kick reprograms `0x0D20`
     from `rta_ctl.active_render_targets`.

## When the recovery fails: `REQUEST_GPU_RESTART` (answers Q55)

> **Provenance.** Causes, conditions and flags: **D**. The sequence: **O**, in recoveries with a copy of the image that counts every hardware reset as
> failed (the reset itself still runs): 4 of 4 runs gave the same result. The renders that waited (step 6) were in 2 of them.

**1. When.** The firmware sets `FW_FAULT` (bit 6 of `hwr_state_flags`) and carries on when:

- in a recovery: the MMU cache can't be invalidated, the SLC doesn't get idle or can't be flushed, or **3 hardware resets in a row** fail;
- outside of one: an unknown command in a client or kernel CCB, or a cache flush that fails after the host has rebuilt the freelists
  ([below](#errors-of-the-parameter-manager-answers-q57)). Earlier versions of this page said "an error of the parameter manager", which was wrong.

The request is not sent at that point. It is sent **after the recovery has ended**, when all of these are true:

- `FW_FAULT` is set;
- `RESTART_REQUESTED` (bit 7) is clear;
- **no data master is busy**.

Right after sending it, the firmware sets `RESTART_REQUESTED`, so there is only one request. Both bits are cleared by the initialisation of the firmware, at
**every** boot, cold or warm.

**2. After the failure.** The recovery is **finished**, and nothing new starts. While `FW_FAULT` is set the scheduler kicks nothing, even though
`HARDWARE_OK` is set again so that the recovery can end.

**3. Jobs.**

| Job | What happens | Notification |
|---|---|---|
| Running at the failure | retired **before** the restart: skipped, fences signalled | the normal one of the recovery (1 or 2, …); nothing extra for the restart |
| Waiting | stays in its queue and runs **after** the restart | none |
| Waiting 3D whose geometry was lost | discarded at its kick after the restart, as in a recovery that works | none (see [below](#is-the-host-told-about-a-discarded-3d-answers-q54)) |

The freelist reconstructions are requested too, and in the test they completed before the power-off.

**4. Warm boot.** The firmware must still know, after a warm boot, which contexts have commands left. If there are any, it schedules them by itself at the
end of the boot. It doesn't wait for a kick from the host. How to keep that information is the choice of the implementation.

**Observed order**, with a render that hangs, a compute job and more renders waiting:

1. 3 hardware resets, then the fault;
2. running jobs skipped, their fences signalled;
3. freelists requested and reconstructed;
4. the host asks for a forced idle and a forced power-off;
5. warm boot, 1.0 to 1.4 ms after the fault;
6. the renders that waited are kicked, **without a new kick from the host**, and their images are correct.

A firmware that forgets its contexts at the warm boot loses them, because the mainline host doesn't kick them again. That fits the
jobs that never end in your test.

## Errors of the parameter manager (answers Q57)

> **Provenance.** Rows 1 to 3 of the table and the effect on the jobs: **O**, with copies of the image that cause each error on purpose. Causes and
> limits: **D**. The case with several data masters running is **D** only.

**No error of the PM sets `FW_FAULT` by itself.** Its errors are recovered like any other hang or page fault. The only restart comes from a step that
follows a recovery (row 3).

| Error | How it is found | Reset reason | GPU restart |
|---|---|---|---|
| A poll of a PM register never ends | the poll itself, after about 65 ms | 2 (innocent) for every data master that runs | no |
| Page fault of the PM | `ROGUE_CR_EVENT_STATUS` bit 9, like every page fault | 1 (guilty) if one data master runs, 2 if several | no |
| The flush of the firmware's own data fails after `FREELISTS_RECONSTRUCTION_UPDATE` | the poll of the SLC | the one of the recovery that came before | **yes** |
| Inconsistent freelist | not checked | — | — |

**1. The time limit.** 78125 ticks of `ROGUE_CR_TIMER` (65 ms at 307.2 MHz), and twice that for `PM_3D_MEM_FREE` (bit 8 of `EVENT_STATUS`). The wait
also ends at once if `ROGUE_CR_BIF_FAULT_BANK0_MMU_STATUS` reports a fault. The rule is the same for all of the polls: page management and its
acknowledge (`0x02A0`/`0x02A8`), `0x0250`, `0x0258`, `0x0190`, `0x0288`, `0x1348`. The failed poll goes to the HWR log and to `sysdata`.

**2. The recovery is tried at once.** It doesn't wait for the periodic lockup check.

**3. The job that hit it** counts as running, even when the poll fails before the start of the hardware. So its data master doesn't stay busy:

1. its command is skipped and its fences are signalled;
2. its context gets the notification, with the reason of the table;
3. its 3D is discarded later, without a notification of its own (see [below](#is-the-host-told-about-a-discarded-3d-answers-q54));
4. the next renders are correct.

**4. Freelists and HWRTData.** They are handled as in every recovery: the reconstruction is requested right after the reset, before any restart, and the
HWRTData that use them are marked `HWR`.

**5. The flush that fails (row 3).** When the host answers a reconstruction, the firmware writes back and invalidates its own cached data, so that it
reads the new freelists. If the flush doesn't end, it sets `FW_FAULT` and still completes the reconstruction. The restart then follows the
[rules above](#when-the-recovery-fails-request_gpu_restart-answers-q55). In the test, the warm boot came 0.7 ms after the fault, and the next render was correct.

**6. How to recognise a fault of the PM.** Bits 45:40 of `ROGUE_CR_BIF_FAULT_BANK0_REQ_STATUS` have the requester, `0x30` for the PM. Bits 51:46 tell
which list: 1 is the MLIST of the geometry. The codes come from the public kernel driver of the manufacturer (**P**; the other values are in
[kick-geometry-ta](kick-geometry-ta.md)). The fault below is **O**, and fits them.

`PM_FAULT` is bit 28 of another register, `ROGUE_CR_BIF_MMU_STATUS` (`0x12D0`). It was **not read** in the test, so it is not known if it gets set. An
earlier version of this page said that it stayed 0, which was wrong.

```
address written to CR[0x02D8/0x02DC]:  0x80_00180000 changed to 0x90_00180000 (not mapped)
ROGUE_CR_BIF_FAULT_BANK0_MMU_STATUS (0x12B0) = 0x2041, request status 0x0000709000180000
```

**7. Safe ways to cause one.** The board recovered from each of them:

- **page fault:** a wrong MLIST address, not mapped. The test changed the value on its way to `CR[0x02D8/0x02DC]`; a wrong `pm_mlist_dev_addr` in the
  HWRTData gives the same value;
- **poll:** a test build that waits for `CR[0x0258]` to read 1 instead of 0. The register clears itself, so the value never comes;
- **restart:** the same build, which also counts the flush of item 5 as failed.

A switch in a scratch register (`ROGUE_CR_SCRATCH0`) lets the test turn the error on for one job.

## HWR log (`rogue_fwif_hwrinfobuf`)

Each recovery is logged in a `rogue_hwrinfo` entry (see
[data-structures](data-structures.md)): fault data (union of BIF info — request status,
MMU status, page-catalogue address, which identifies the context —, MMU info, poll info,
MIPS TLB info), `cr_timer`/`os_timer`, `frame_num`, `pid`, `active_hwrt_data`,
`hwr_number`, `event_status` at the time, `hwr_recovery_flags`, **`hwr_type`**
(`enum rogue_hwrtype`, e.g. `ROGUE_HWRTYPE_BIF0FAULT = 3`, `ROGUE_HWRTYPE_MIPSTLBFAULT = 8`),
`dm`, `core_id`, and the `ROGUE_CR_TIMER` ticks of kick / reset start / reset finish /
freelist ready.

The buffer holds `ROGUE_FWIF_HWINFO_MAX` (16) entries: the first 8 are never overwritten,
the last 8 are a ring. Counters: `hwr_counter`, `write_index`,
`hwr_dm_locked_up_count[DM]`, `hwr_dm_overran_count[DM]`, `hwr_dm_recovered_count[DM]`, …

## Cleanup (KCCB `ROGUE_FWIF_KCCB_CMD_CLEANUP`)

The host asks for resources to be released with the KCCB `CLEANUP` command
(`ROGUE_FWIF_CLEANUP_FWCOMMONCONTEXT`, `_HWRTDATA`, `_FREELIST`, `_ZSBUFFER`). The firmware
may only clean an **idle** resource.

**Return contract (ABI, critical):** the return slot is a **bit mask**.

| Situation | Return slot |
|---|---|
| resource cleaned now **or already clean** | `ROGUE_FWIF_KCCB_RTN_SLOT_CMD_EXECUTED` (`0x1`) |
| resource still in use (pending submitted commands, DM running) | `CMD_EXECUTED \| ROGUE_FWIF_KCCB_RTN_SLOT_CLEANUP_BUSY` (`0x3`) — the host returns `-EBUSY` and retries |

The host waits for `CMD_EXECUTED` and then tests the `CLEANUP_BUSY` bit. Every path must
produce one of these results explicitly. Answering "busy" for a resource that is already
clean makes the host retry until it gives up, and the resource stays stuck.

## Context robustness (Vulkan device loss)

Contexts have `rogue_fwif_fwcommoncontext.robustness_address`. On a reset that affects a
context, the firmware can notify the host through FWCCB
`ROGUE_FWIF_FWCCB_CMD_CONTEXT_RESET_NOTIFICATION`, which reports device loss to the Vulkan
application.

## Interaction with power management

HWR and power management share state:

- during HWR **no** new work is scheduled (overlap rules, see [scheduler](scheduler.md));
- the power teardown walks the same BIF slot state that HWR resets (see
  [power-management](power-management.md)). Both paths must leave that state consistent;
- a power transition must not start while a recovery is in progress.

## Discarded geometry and subsequent 3D commands (answers Q42, D)

1. **Discard check on `hwrtdata.state == HWR (9)` before kicking 3D (or non-first TA):**
   when the kick is about to load the `HWRTData` into the PM, and **before** touching any PM
   register (`new_state` is the `hwrtdata.state` that the kick would set):
   ```text
   if (new_state != HWRTDATA_STATE_KICKTAFIRST (2) &&
       hwrtdata.state == HWRTDATA_STATE_HWR (9))
       discard the command
   ```
   - When a queued `FRAG` (`new_state == 4`) or non-first `GEOM` (`new_state == 3`) sees
     `hwrtdata.state == 9 (HWR)` (set by the host's freelist-reconstruction handler for every
     `HWRTData` using a reconstructed freelist — which is why holding DM 2/3 until
     `FREELISTS_RECONSTRUCTION_UPDATE` is required), the kick **must not touch the GPU**: it
     deactivates the BIF memory context, clears `fw_com_ctx_flags &= ~0xFF`, logs HWR id 15
     (`Discarded cmd on DM3 (reason=1) …`), **retires the command and updates its UFOs/fences**.
   - On the next frame's `FIRSTKICK` (`new_state == 2`), `new_state == 2` bypasses the `== 9`
     check, transitions `hwrtdata.state` from `9 → 2`, and subsequent frames run cleanly
     without a second fault.
2. **Clearing `HWRTDATA_HAS_LAST_GEOM` when HWR retires a DM 2 command:**
   when HWR retires a running DM 2 geometry command during recovery, it clears bit 10 of
   `hwrtdata.flags` (`hwrtdata.flags &= ~0x400`); on DM 3 it clears bit 0 of
   `fw_com_ctx_flags` (`&= ~1`).
3. **Innocent / waiting DM 2 context during a DM 3 HWR:**
   at reset time, **every** DM with a running context — except DM 3 aborted
   mid-partial-render (`PR running`: the DM is freed, without retiring the final 3D
   command) — is marked `NEEDS_SKIP` and **retired (discarded)** during recovery,
   **not** retried. Discarding the waiting DM 2 geometry is therefore normal; the follow-up 3D
   fault occurs only if the `hwrtdata.state == 9 (HWR)` discard check above is missing.

### Is the host told about a discarded 3D? (answers Q54)

> **Provenance.** **D**, and **O** in 6 of 6 recoveries: 4 with the original image (3 with only renders, 1 with a compute job too) and 2 with the
> copy of the image that counts every hardware reset as failed (with a compute job too).

**No.** The reference sends no `CONTEXT_RESET_NOTIFICATION` for a command that is discarded at its kick. It writes the trace line
`Discarded cmd on DM3 (reason=1) …`, retires the command and signals its fences, as described above.

The notification is sent only:

- during the recovery, once for each data master that had a context **running** at that moment;
- for an out-of-memory that is not allowed (reason `0x10`).

What was observed, with a 3D that hangs while the geometry of another process runs:

1. The host gets two notifications, both with reason 2 (`INNOCENT_LOCKUP`, because two data masters ran): one for the fragment context that hung,
   one for the **geometry** context of the innocent process.
2. The 3D of that innocent render is discarded at its kick, with no notification of its own. Its image stays without content and its fence is
   signalled.
3. Renders of other processes that waited, with freelists that no running job used, are kept and give correct images.

So in this case the host does hear about the innocent render, but through its geometry. A 3D whose geometry had already ended, and that is
discarded only because it shares a freelist with a running job, is lost **without any** notification (**D**, not observed). Your firmware may send one as
an improvement, but the reference doesn't.
