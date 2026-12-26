<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Scheduler and data masters

The scheduler decides **which context runs on which data master (DM), and when**. It is
driven by interrupts (see [execution-environment](execution-environment.md)): the BG task
re-evaluates what is blocked, and the IRQ task reacts to completions and reschedules.

## Data masters (DM)

A **data master** is a GPU work unit with its own queue. DM indices are the public
`PVR_FWIF_DM_*` values (`fwcommoncontext.dm`):

| DM | `PVR_FWIF_DM_*` | Unit |
|---|---|---|
| 0 | `GP` | general purpose |
| 1 | `TDM` | transfer (TDM) |
| 2 | `GEOM` | geometry (TA) |
| 3 | `FRAG` | fragment (3D), also transfer through 3D |
| 4 | `CDM` | compute |
| 6 | `GEOM2` | second geometry (multicore only; not used on this single-core SoC) |

## State the scheduler must keep

The internal organisation is free. The behaviour requires, per DM:

- a **run list**: **ready** contexts (dependencies resolved), ordered by `priority`;
- a **wait list**: contexts **blocked** on a fence, re-evaluated on every BG task;
- the list nodes are the ABI fields `run_node` and `waiting_node` of
  `rogue_fwif_fwcommoncontext` (see [data-structures](data-structures.md)). Lists of
  different DMs are **independent**: each DM has its own;
- an **execution state**: running context, offset of the running command, kick time,
  deadline (watchdog) and lockup flags. It is used for preemption and HWR.

And globally:

- a **"DM has ready work"** mark per DM, set when a context enters the run list, plus a
  **deferred work** mark (with a deferral count);
- a **DM visiting order**, a permutation that balances geometry, fragment and compute. It
  can be reordered by deferral count and returns to the default when nothing was deferred.

## Scheduling cycle

Triggered by completion (IRQ task) or re-evaluation (BG task):

```
for each DM, in visiting order, if pending or deferred:
    if the DM already runs a context and nothing of higher priority waits: skip
    if the DM is held (lockup / freelist / power): log and skip
    take the context at the top of the run list
    resolve the remaining dependencies (fences); if ready:
        if the inter-DM overlap rules block it: defer
        if a higher-priority context waits behind the running one:
            request a context store of the running one (preemption) and defer
        else: record the DM's execution state and dispatch
              (see client-ccb → "Dispatching a task")
```

## Preemption (context store)

When a **higher-priority** context waits behind a lower-priority one running on a DM, the
firmware asks the running context to **save its state** and yields the DM:

- fragment → 3D store; compute → CDM store;
- **geometry is not preempted** (observed: the higher-priority request waits for the TA to
  finish);
- the reference **never forces the switch**, however late the store is: it waits for the store to
  complete ([below](#hard-context-switch-answers-q44)).

Preemption only happens on DMs where the OS config flags enable context switching
(`ROGUE_FWIF_INICFG_OS_CTXSWITCH_{FRAG,CDM,GEOM,TDM}_EN`). With the flags at 0 there is no
context switch. Observed sequences in [observed-sequences](observed-sequences.md).

### Hard context switch (answers Q44)

> **Provenance.** Unless marked otherwise: **D**, from the v1.1 image. *Measured* is **O**, at 307.2 MHz with Linux 7.4 and Mesa. *Modified*
> means the original image with a single behaviour changed.

**The reference never forces a store, of any data master.** A preemption asks for the store and waits, for as long as it takes.

**Measured (original, BXE).** With `ctx_switch` for geometry and fragment and an HCS deadline of **1 ms**, there were 17 preemptions.
The trace reported "Hard Context Switching: 0" for all of them. Fragment stores took 0.9 to 51 ms. The one geometry store took
**1293 ms**: the geometry went on, with 225 out-of-memory events, until it was finished, and it needed no resume. No HCS happened and every output was right.

*Recommendation:* do not force a store. It costs the interrupted job, and a healthy TA store can take more than a second.
Let it finish, with the normal deadline and the [progress check](hardware-recovery.md#progress-check-answers-q45) as the safety net.

**`0x0430` reading 1 does not mean that the store of a TA is done.** The reference looks at it only *after* the `TA_FINISHED` event, then polls
bit 0, and only then reads bit 1 (`NEED_RESUME`). Before that event the value means nothing.

What this means for an implementation:

1. **`hcs_deadline_ms` has no effect** in the reference, whatever its value. Ignoring it conforms.
2. The reference never sends reset reason **5** (`ROGUE_CONTEXT_RESET_REASON_HARD_CONTEXT_SWITCH`).
3. **If you do force a store**, a normal full recovery of the GPU is enough, also during a TA store. No extra step was needed, and
   no abort or acknowledge of a TA store is known.

   **Measured (modified: a store that takes more than 5 ms is forced).** In 2 of 2 runs the switch fired about 5 ms after the start of a TA store that had
   not finished. The normal full recovery ended with no failed poll in about 0.4 ms, the next jobs ran, and later tests passed on the same
   firmware. The host received reset reason 5. The interrupted job was **discarded**, so its image was wrong. A fragment store gave the same result.

   So a hang at this point is not a property of the hardware. See [hardware-recovery](hardware-recovery.md) for the recovery itself.
4. **`ROGUE_FWIF_INICFG_CTXSWITCH_PROFILE_*`** (bits 16–18), **`ROGUE_FWIF_INICFG_CTXSWITCH_MODE_RAND`** (bit 0) and
   **`ROGUE_FWIF_INICFG_CTXSWITCH_SRESET_EN`** (bit 1) have no effect in the reference. All three can be ignored.

### Observed store and resume per DM (answers Q24, O)

Black-box observation of the open v1.1 image on the board.
- **Enabling CSW:** the mainline driver leaves the OS config flags at 0, so the host was
  started with the flags `GEOM_EN | FRAG_EN | CDM_EN` set in
  `rogue_fwif_osdata.fw_os_config_flags`.
- **Workload:** two contexts of different priority (`vkfwtest pre-3d`, `pre-ta`,
  `pre-cdm`).
- **Data captured:** the public trace, plus reads of the contexts' `fw_com_ctx_flags`.

**When the firmware decides to store.** When a context of higher priority becomes ready on a
DM that is running a lower-priority context. Trace CSW id 38: `Higher priority context
scheduled for DM <n>. Prios (OSid, OSid Prio, Context Prio): Current: 0, 0, 0 New: 0, 0, 1.
Hard Context Switching: 0`. In all three runs the decision came from **priority**. No store
was triggered by a deadline or by the host.

**Fragment (DM 3): stored and resumed (10 times in `pre-3d`).**
```
"Higher priority context scheduled for DM 3 …"
"*** 3D context store start"
"*** 3D context store complete"        ~7 k timer ticks later, together with the 3D
                                        completion event ("3D finished, HWRTData0State=3")
"3D FWCtx <ctx> needs resume"           fw_com_ctx_flags of the stored context = 0x1
                                        (ROGUE_FWIF_CONTEXT_FLAGS_NEED_RESUME)
… the higher-priority 3D runs …
"*** 3D FWCtx <ctx> resume"
"Kick 3D: FWCtx <ctx> @ <same cCCB offset>, … CSW resume:1"
```
- **Same command:** the stored command is **not** retired. The **same command** (same cCCB
  offset) is kicked again with `CSW resume:1`, after its PM context 1 state is reloaded
  ("Loading stack-pointers … on context 1", "3D RTData … ready on HW context 1").
- **Store completion:** the store finishes through the normal fragment completion event; no
  separate completion event was seen.
- **Context-state buffer:** the context's `context_state_addr` stayed the same across all
  the stores.

**Geometry (DM 2): the store completes only when the TA finishes (`pre-ta`).**
```
"Higher priority context scheduled for DM 2 …"
"*** TA context store start"
"TA finished"                          ~170 ms later
"*** TA context store complete"
… higher-priority geometry runs; the stored context's fragment then runs normally
  (CSW resume:0) …
```
No geometry resume (`CSW resume:1` on a TA kick) was observed. The geometry is not
interrupted mid-way: the store request is satisfied at the end of the TA.

**Compute (DM 4): the store faults with an unmodified Mesa (`pre-cdm`).** The cause is in Mesa, and the store works once it is fixed: see
[below](#what-a-compute-store-needs-from-the-host-answers-q58).
```
"Higher priority context scheduled for DM 4 …"
"*** CDM FWCtx store start"
"MMU fault event: 0x00000200"
"BIF0 page fault detected (Core 0 MMU Status: 0x…1041 Req Status: 0x…1000000000d0)"
"GPU-0 has locked up" → HWR
"Analysis DM4: Lockup FWCtx: <low-priority ctx>. Need to skip to next command"
"Recovery DM4: FWCtx … skipped to command @ …"   (the stored compute command is discarded)
"Kick Compute: <high-priority ctx> …"             (runs and finishes)
```
- With the original firmware, mainline host and Mesa, a CDM context store ends in a page
  fault at a low address (`0xd0`) and an HWR. The preempted command is discarded, not
  resumed.
- The host causes it (answered by Q58). With an unmodified Mesa, keep CDM context
  switching off; the mainline default (flags 0) does so.

**Register side of the 3D store and resume (answers Q16m item 4, O).** A `vkfwtest pre-3d`
run was made with fragment context switching on (`ctx_switch=0x4`). There were 40
store/resume trace events and no recovery. The registers were sampled every ~10 µs:

- **Store:** no visible register change. The store-request register (`0x1000`) was never
  seen non-zero (a pulse shorter than a sample). The stored render ends with
  `PIXELBE_END_RENDER` like a normal one.
- **Resume:**
  1. The context-1 PM load puts back **the stored render's own catalogues** in
     `PM_CAT_BASE_*1`, and its region headers in `0x0F20`.
  2. Then, in one sample, **`ROGUE_CR_ISP_RENDER` (`0x0F08`) gets bit 4 (`0x10`)** and
     **`0x1020` takes a new value** (`0x25003`, `0x2E007`, `0x3900A`, `0x3C02B`, … across
     successive resumes). This matches the resume path of
     [kick-compute-and-3d](kick-compute-and-3d.md) phase F: the per-core saved state into
     `0x1020`, then `ISP_RENDER |= 0x10`.
  3. `0x0F08` returns to 0 at the next fragment load.
- `0x0298` and `0x01C8` read 0 throughout.

**3D context store and resume register protocol (answers Q40, D):**

1. **Telling a store from a normal end at `PIXELBE_END_RENDER`:**
   - When `PIXELBE_END_RENDER` fires and a store had been requested (`BCAST[0x1000] = 1`,
     only issued while `(CR[ROGUE_CR_ISP_RENDER] & 3) != 3` and not in `PR running`), clear
     the store-requested flag and clear the low byte of `fw_com_ctx_flags` (`&= ~0xFF`).
   - Read **`CR[0x0130]`** (`EVENT_STATUS`) and **`CR[0x1038]`** (ISP context-switch status)
     for each core *c* (`c = 0` on single-core BXE-2-32):
     - **Stored** iff **`(CR[0x0130] & 0x8) != 0` AND `(CR[0x1038] & 1) == 0`**.
     - **Finished normally (store request arrived too late)** iff **`(CR[0x1038] & 1) == 1`**:
       zero `frag_ctx_state.frag_reg_pm_deallocated_mask_status` (`+0x00`) and
       `frag_reg_dm_pds_mtilefree_status` (`+0x04`), and proceed with normal completion.
2. **State saved into `rogue_fwif_frag_ctx_state` on store:**
   - For each core *c* (`1` entry on single-core BXE-2-32):
     **`frag_ctx_state.frag_reg_isp_store[c]`** (`+0x0C + 4*c`) = **`CR[0x1008 + c * 0x80000]`**
     (`CR[0x1008]` on BXE-2-32).
   - Poll **`CR[0x03F8]`** until **`(val & 0xC2) == 0xC2`** (PM 3D store idle handshake; on
     timeout, clear `BCAST[EVENT_CLEAR] = 0x4108` and flush).
   - **`frag_ctx_state.frag_reg_pm_deallocated_mask_status`** (`+0x00`) = **`CR[0x0360]`**.
   - **`frag_ctx_state.frag_reg_dm_pds_mtilefree_status`** (`+0x04`) = **`CR[0x0370]`**.
   - Set `fw_com_ctx_flags |= stored_core_mask` (bit `0` = `NEED_RESUME` on BXE-2-32) and
     emit trace `CSW_7` (`"3D FWCtx 0x%08.8x needs resume"`).
3. **Resume writes in the 3D kick (after phases B–D, `BCAST[0x03D8]`, `CR[0x03E0]`, `CR[0x01C0]`,
   and before `BCAST[0x0F00] = 1`):**
   - **Normal kick** (`(fw_com_ctx_flags & 0xFF) == 0`): write `CR[0x0298] = 0` and
     `CR[0x01C8] = 0`.
   - **Resume kick** (`(fw_com_ctx_flags & 0xFF) != 0`):
     - for each core *c* with bit *c* set in `fw_com_ctx_flags`: write
       **`CR[0x1020 + c * 0x80000] = frag_ctx_state.frag_reg_isp_store[c]`** (single register
       `CR[0x1020]` on BXE-2-32);
     - **`BCAST[ROGUE_CR_ISP_RENDER] = CR[ROGUE_CR_ISP_RENDER] | 0x10`** (bit 4 = resume);
     - **`CR[0x0298] = frag_ctx_state.frag_reg_pm_deallocated_mask_status`** (`+0x00`);
     - **`CR[0x01C8] = frag_ctx_state.frag_reg_dm_pds_mtilefree_status`** (`+0x04`).
   - `fw_com_ctx_flags & 0xFF` is cleared at the next `3D finished` (before checking whether a
     new store happened) or immediately after `BCAST[0x0F00] = 1`.
4. **Completion of a stored render:**
   - **Skipped:** wait for `PM_3D_MEM_FREE` (`0x0130 & 0x100`), PM 3D timeout disable/restore,
     RTA layer advance/re-kick, command retire (`read_offset` remains on the same `FRAG`
     command so it is resumed later), and UFO updates.
   - **Still executed:**
     - `hwrtdata.state` (`+0xAC`): transitions `4` (`FINALRENDER`) → **`6`** (`3DCONTEXTSTORED`,
       not `3`), followed by the 3-step PM-MMU invalidation (`SLC 0x10`, `BIF_CTRL_INVAL 4`,
       `0x1348`) unless on a non-last RTA layer;
     - `BCAST[EVENT_CLEAR] = 0x8` (or `0x4008` if ZLS store);
     - full **DM 3 cache flush**;
     - release DM 3 running context, schedule the waiting higher-priority DM 3 context, and
       deactivate the BIF memory context.

**TA (geometry / DM 2) context store and resume register protocol (answers Q43, D):**

1. **Store request:** only when context switching is enabled for geometry
   (`ROGUE_FWIF_INICFG_OS_CTXSWITCH_GEOM_EN`) and no store is already pending.
   All base addresses and task descriptors come from the render context's
   `static_render_context_state.ctxswitch_regs[0]` (`struct rogue_fwif_geom_registers_caswitch`
   at render context `+0x130` for DM 2; `+0x1E8` for secondary DM 6), indexed by
   `buf = geom_core[0].geom_current_idx` of the context's `rogue_fwif_geom_ctx_state` (`u16` at
   `+0x20`, `0` = A, `1` = B):
   - `CR[0x0428/0x042C]` (64-bit) = `geom_reg_vdm_context_state_base_addr` (`+0`);
   - `CR[0x0CC0/0x0CC4]` (64-bit) = `geom_reg_ta_context_state_base_addr` (`+16`);
   - `CR[0x0438/0x043C]` (64-bit) = `geom_state[buf].geom_reg_vdm_context_store_task0` (`+24`);
   - `CR[0x0440]` (32-bit, low word) = `geom_state[buf].geom_reg_vdm_context_store_task1` (`+32`);
   - `CR[0x0448/0x044C]` (64-bit) = `geom_state[buf].geom_reg_vdm_context_store_task2` (`+40`);
   - `CR[0x0450/0x0454]` (64-bit) = `geom_state[buf].geom_reg_vdm_context_resume_task0` (`+48`),
     with its **low 32 bits OR'd with `cmd_geom.regs.vdm_context_resume_task0_size`** (at
     `cmd_geom` `+0x38`, or `+0x60` from the 40-byte cCCB command header);
   - `CR[0x0458]` (32-bit, low word) = `geom_state[buf].geom_reg_vdm_context_resume_task1` (`+56`);
   - `CR[0x0460/0x0464]` (64-bit) = `geom_state[buf].geom_reg_vdm_context_resume_task2` (`+64`);
   - (`geom_reg_vdm_context_store_task3..4` and `resume_task3..4` are **not** written on
     BXE-2-32 — they are only used when `VDM_OBJECT_LEVEL_LLS` is present.)
   - trigger store: **`CR[0x0468] = 1`** (`VDM_CONTEXT_STORE_START`).
2. **Store completion:** signalled by **`TA_FINISHED` (`EVENT_STATUS` bit 5, `0x20`)** — the
   same event as a normal TA completion (not `TA_TERMINATE` / OOM). When `TA_FINISHED` arrives
   with a store pending:
   - Clear the store-requested flag and poll **`CR[0x0430]`** (`VDM_CONTEXT_STORE_STATUS`)
     until **`(val & 1) == 1`**.
   - Check **`(CR[0x0430] & 2) != 0`** (bit 1 = `NEED_RESUME`):
     - if `0` (store request arrived too late, TA finished normally): clear
       `hwrtdata.flags &= ~0x400` and continue normal TA completion;
     - if `1` (stored): save **`CR[0x0418/0x041C]`** (64-bit VDM resume pointer) into
       `geom_core[0].geom_reg_vdm_call_stack_pointer` (`+0x00/+0x04`), set
       **`hwrtdata.flags |= 0x400`**, still run VHeap store (`CR[0x0260] = 1`), TPC flush
       (`CR[0x0C50] = 0x40000000`), RTC flush (`CR[0x0CB8] = 2`), and DM 2 cache flush, and
       do **not** retire the `GEOM` command.
3. **TA resume (in the geometry kick when `hwrtdata.flags & 0x400` is set):**
   - Write **`BCAST[0x0408/0x040C] = ctxswitch_regs[0].geom_reg_vdm_context_state_base_addr`**
     (instead of `cmd_geom.regs.vdm_ctrl_stream_base`);
   - flip the A/B buffer selector: **`geom_core[0].geom_current_idx ^= 1`** (`1 - cur`);
   - write **`CR[0x0418/0x041C] = geom_core[0].geom_reg_vdm_call_stack_pointer`**;
   - trigger TA as usual (`CR[0x0400] = 1`).

**CDM (compute / DM 4) context store and resume register protocol (D):**

1. **Store request:** only when context switching is enabled for compute
   (`ROGUE_FWIF_INICFG_OS_CTXSWITCH_CDM_EN`) and no store is already pending:
   write **`BCAST[0x0488] = 1`** (`CDM_CONTEXT_STORE_START`).
2. **Store completion (at `COMPUTE_FINISHED` when store was requested):**
   - Clear `BCAST[EVENT_CLEAR] = 4`, clear the store-requested flag, and poll **`CR[0x04A0]`**
     (`CDM_CONTEXT_STORE_STATUS`) until **`(val & 1) == 1`**.
   - For each core *c* (`c = 0` on BXE-2-32): if **`(CR[0x04A0 + c * 0x80000] & 2) != 0`**,
     set `stored_core_mask |= (1 << c)`.
   - If `stored_core_mask == 0` (finished normally): clear `fw_com_ctx_flags &= ~0xFF`, flush
     DM 4 caches, and retire the command normally.
   - If `stored_core_mask != 0` (stored): set
     `fw_com_ctx_flags = (fw_com_ctx_flags & ~0xFF) | stored_core_mask`, flush DM 4 caches,
     do **not** retire the `CDM` command, release DM 4, schedule the next context, and
     deactivate the BIF memory context.
3. **CDM resume (in the compute kick when `(fw_com_ctx_flags & 0xFF) != 0`):**
   - Program the standard CDM base registers (`BCAST[0x0480/0x0484]`, `BCAST[0x17A8/0x17AC]`,
     `BCAST[0x0498/0x049C]`).
   - Select buffer A (`0`) or B (`1`) from the context-state buffer flag (`& 1`), and for each
     core *c* with bit *c* set in `fw_com_ctx_flags` (`c = 0` on BXE-2-32):
     - **`CR[0x04D8/0x04DC + c * 0x80000]`** = selected A/B resume state buffer address;
     - **`CR[0x04E0 + c * 0x80000]`** = `cmd_cdm.cdm_resume_pds1` (`cmd + 0x64`).
   - Invalidate the MMU caches: `BCAST[0x3818] = 0x10`, `BCAST[0x12A0] = 0x0C`, `BCAST[0x1348] = 1`,
     each with its poll (corrected by Q51: earlier versions said `0x12A0 = 0x1C`).
   - Trigger **resume** (instead of `BCAST[0x0478] = 1`): write **`CR[0x0490 + c * 0x80000] = 1`**
     (`CDM_CONTEXT_RESUME_START`, `CR[0x0490] = 1` on BXE-2-32).

### What a compute store needs from the host (answers Q58)

> **Provenance.** **O**: the manufacturer's stack, with its own (closed) firmware, and the mainline stack with the original open firmware and an unmodified
> and a corrected Mesa.
> Programs and sizes: **P**, from the source of Mesa.

**A compute store works.** On the manufacturer's stack, 10 stores and 10 resumes were seen, and each store took 3.5 to 4.0 ms. On the mainline stack it works
with two corrections in Mesa, and none in the firmware:

| Mesa | Result |
|---|---|
| unmodified | write fault at `0xd0`, reset |
| correction 1 only | the store writes past its buffer until a page that isn't mapped (`0xDA_00041000`), reset |
| both | 68 stores in a shader with barriers and shared memory: every result correct, no reset |

**1. The access to `0xd0`** is a write of the unified shader (requester `0x10`, the data memory of the USC): it is the store shader that saves the shared
registers. The address should be that of its state buffer.

- **Correction 1:** `pvr_pds_generate_doutw()` puts the high half of the 64-bit address before the low half. The shader expects the low half first,
  so it writes near `0xDA`, the high half.
- **Correction 2:** the loop of the store shader (`load_store_sr`, `common.cl`) subtracts a whole block from the size that is left. When less than a block is
  left, the unsigned value wraps and the loop doesn't end. Subtract no more than what is left. The resume uses the same code.

**2. What must be saved:** only the shared registers. The CDM stores when no workgroup runs, so there are no temporaries, coefficients or local memory to
keep.

**3. Program of the resume:** the PDS code of Mesa is right for both; only the shader is different.

**4. Sizes in `CDM_CONTEXT_PDS1`:** those of Mesa are right, for the store and for the resume.

**5. State buffers.**

| Buffer | Size | A and B |
|---|---|---|
| Snapshot of the CDM (`CDM_CONTEXT_STATE_BASE`) | **80 bytes** are written (the last 8 are zero); Mesa declares 72. Alignment 16 | one only |
| Shared registers | 48 bytes, then the registers. The first word is the size, in units of 16 registers | two, each with its own store and resume programs |

The firmware changes between A and B: a store always writes to the buffer that the last resume did not read.

**6. When it happens.** The CDM starts no new workgroup and **waits for those that run**. One that waits at a barrier also runs to its end. So the delay
depends on the length of a workgroup:

| Length of a workgroup | Urgent dispatch: average | Worst |
|---|---|---|
| 1 | 17 ms | 18 ms |
| 10 times longer | 163 ms | 174 ms |
| 100 times longer | 1556 ms | 1758 ms |

Alone, the urgent dispatch takes 0.8 to 0.9 ms. Preemption helps with many short workgroups, and not with a few long ones.

**Not measured:** a store when the shader uses more shared registers than one block of the loop.

## Inter-DM overlap rules

Before starting a context on a DM, the firmware checks whether it may run **now**:

- blocked while **HWR is active**;
- blocked if **DM overlap is disabled** (`ROGUE_FWIF_INICFG_DISABLE_DM_OVERLAP`) and
  another DM is running;
- blocked according to the **TA/3D/CDM interlocks** of the running contexts and per-DM
  "serialise" flags, to respect pipeline and partial-render dependencies;
- for compute, priorities are compared with the running compute context.

### Multi-context DM 2 / DM 3 concurrency and PM freelist sync (answers Q38, D/O)

1. **Observed (`O`) — `vkfwtest stress` (4 concurrent devices) on manufacturer firmware:**
   with the updated Mesa (`pvr-bxe-2-32`, with `VK_SUBPASS_EXTERNAL` barriers) +
   kernel `powervr 1.1.0` + **manufacturer open firmware v1.1 (`build 6976702 OS`)**,
   `vkfwtest -k stress` passes **10/10** consecutive runs (`1572–1809 ms`, and **14/14**
   total including the full battery and repeatability runs) with **zero** `dmesg` lockups,
   overruns, or page faults. Earlier manufacturer-FW `stress` failures occurred with pre-fix
   Mesa builds lacking `VK_SUBPASS_EXTERNAL` barriers.
2. **Preemption (`D`):** when concurrent contexts have equal priority (as in `vkfwtest
   stress`), preemption / context-switch requests are **not** issued; preemption is only
   requested when a strictly higher-priority context arrives (`new_prio > running_prio`).
3. **Concurrent DM 2 + DM 3 PM freelist synchronisation (`D`):** DM 2 (TA) and DM 3 (3D)
   **do** overlap across different contexts, so when loading `HWRTData` into PM context `C`
   (`0` = TA, `1` = 3D) while the opposite PM context `O` (`1` or `0`) is running on another
   DM, the PM load must synchronise shared vs. separate freelists:
   - **Same-`HWRTData` handoff:** if DM 3 (`C = 1`) loads an `HWRTData` still tracked in PM
     context 0, save PM context 0's catalogues and clear its tracked slot (when not in SPM).
   - **Cross-context freelist conflict & PM pause (`CR[0x02A0]` / `CR[0x02A8]`):** for each
     freelist slot `i ∈ {0 (local), 1 (global)}`, compare the freelist that the `HWRTData` needs
     (`new_fl`, from `hwrtdata.freelists_fw_addr[i]`), the one now loaded in PM context `C`
     (`cur_fl`) and the one now loaded in `O` (`other_fl`). If `cur_fl != new_fl`:
     - if `cur_fl != NULL && cur_fl == other_fl`: pause `O` before touching PM registers, and
       do **not** store `cur_fl` from `C` (since `O` actively owns it);
     - else if `cur_fl != NULL`: store `cur_fl` from `C`;
     - if `other_fl == new_fl`: pause `O` and store `other_fl` from `O` before loading
       `new_fl` into `C` so `C` receives `O`'s up-to-date stack pointer.
     - **Pause TA alloc** (`O = 0`, when DM 2 is running): `CR[0x02A0] |= 1`, poll
       `CR[0x02A8] & 1 == 1` (unpause: `CR[0x02A0] &= ~1`, poll `== 0`).
     - **Pause 3D dealloc** (`O = 1`, when DM 3 is running a 3D render, not TQ_3D):
       `CR[0x02A0] |= 2`, poll `CR[0x02A8] & 2 == 2` (unpause: `CR[0x02A0] &= ~2`, poll
       `== 0`).
   - **Shared vs. separate PB mode (`CR[0x02B0]`):** after storing/loading the freelists and
     **before** unpausing `CR[0x02A0]`, write:
     ```text
     CR[0x02B0] = ((other_fl[0] != new_fl[0]) << 1) | (other_fl[1] != new_fl[1])
     ```
     (`bit 1` = different local freelist between TA and 3D; `bit 0` = different global
     freelist; `0` = shared).
   - **Unpause & PM-MMU invalidate:** unpause `CR[0x02A0]`, then invalidate the PM-MMU page
     catalogue for `1 << C` whenever `HWRTData` changed or on a first kick.
   - Omitting the PM pause, cross-context freelist store, or `CR[0x02B0]` update while two
     different contexts run concurrently on DM 2 and DM 3 corrupts PM freelist/page-table state
     across contexts (triggering `BIF0` page faults and DM 3 lockups).

## Partial render / SPM

Interactions with the partial-render subsystem (geometry out of PM memory) are in
[partial-render-spm](partial-render-spm.md). The scheduler respects the SPM state: for
example, it does not schedule the final fragment while a partial render is pending.

## Full path of a command (summary)

```
host writes the cCCB ─► KCCB KICK ─► context check: process fences
     ├─ blocked → DM wait list (re-evaluated every BG)
     └─ ready   → run list (priority) + DM marked pending
scheduling cycle (in DM visiting order)
     └─ dispatch by command type:
          ├─ GEOM  → geometry kick     ├─ FRAG → fragment kick
          ├─ TQ_3D → transfer kick     └─ CDM  → compute kick
GPU finishes → EVENT_STATUS → IRQ task
     └─ DM completion handling
          └─ retire the command → process updates → IRQ to the host
```
