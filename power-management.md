<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Power management

The firmware implements **active power management (APM)**: it lets the GPU power domain be
turned off when the GPU is idle, and is restarted (warm boot) when work arrives.
Synchronisation with the host is critical: the host polls a power object and suspends or
resumes according to the result.

> **Provenance.** Command, enum and field names and the host sequence: **P**
> (`pvr_rogue_fwif.h`, `pvr_power.c`). Teardown order and the trace sequence: **O**.
> Requirements on idle detection: **D** + **O**.

## Power state

`rogue_fwif_sysdata.pow_state` (enum `rogue_fwif_pow_state`): `ROGUE_FWIF_POW_OFF` (0),
`ROGUE_FWIF_POW_ON` (1), `ROGUE_FWIF_POW_FORCED_IDLE` (2), `ROGUE_FWIF_POW_IDLE` (3, idle and
waiting for the host handshake). The firmware tracks idle/active per DM and the time idle
started (`rogue_fwif_sysdata.start_idle_time`).

The host considers the GPU idle when `pow_state == ROGUE_FWIF_POW_IDLE` **and** the KCCB is
empty (the state can be stale if a KCCB command has not been processed yet). The firmware
must therefore set `ROGUE_FWIF_POW_IDLE` only when it is truly idle, and leave it as soon as
it accepts new work.

## Power command (KCCB `ROGUE_FWIF_KCCB_CMD_POW`) and synchronisation

The host requests power transitions with the KCCB `POW` command
(`rogue_fwif_power_request`):

| `pow_type` | Meaning |
|---|---|
| 1 `ROGUE_FWIF_POW_OFF_REQ` | power off (`power_req_data.forced`) |
| 2 `ROGUE_FWIF_POW_FORCED_IDLE_REQ` | force idle without powering off (`power_req_data.pow_request_type`: `ROGUE_FWIF_POWER_FORCE_IDLE` / cancel) |
| 3 `ROGUE_FWIF_POW_NUM_UNITS_CHANGE` | change the number of active units (`power_req_data.num_of_dusts`) |
| 4 `ROGUE_FWIF_POW_APM_LATENCY_CHANGE` | change the APM latency |

Synchronisation: before each `POW` command the host writes `0` to the power sync object
(address in `rogue_fwif_osdata.power_sync_fw_addr`), sends the command, then polls the
object until it is non-zero, with a timeout. The firmware writes **`1`** there when **the
transition has finished**.

The mainline host suspend sequence is: `FORCED_IDLE_REQ` (`ROGUE_FWIF_POWER_FORCE_IDLE`) →
wait for sync → `OFF_REQ` (`forced = true`) → wait for sync → stop the firmware (MIPS held
in reset).

**Requirement (critical):**

- for **FORCED_IDLE**, signal with the GPU still on, after it has stopped accepting work;
- for **OFF**, signal **only after the whole teardown has completed** (caches, TLB, MMU,
  BIF slots). Every teardown step must finish in finite time.

If the signal does not arrive, the host suspend times out, runtime PM fails and the device
is marked lost. This is the most serious possible power-management failure.

> **Linux mainline runtime-PM note (O):** on the K1 board (`cac00000.gpu`),
> `power/control = auto` with `autosuspend_delay_ms = 50`. Make sure every MMIO write
> during idle reporting and teardown is `volatile` and flushed through the write barrier
> before raising `ROGUE_CR_MIPS_WRAPPER_IRQ_STATUS = 1` or writing `power_sync = 1`. See
> [board-testing-oracle](board-testing-oracle.md) for the suspend/resume test procedure.

## APM: power off when idle

- The APM latency is `rogue_fwif_sysinit.active_pm_latency_ms` (also in
  `rogue_fwif_runtime_cfg`). With latency `0` the firmware reports "ready to power down" as
  soon as it is idle. With latency > 0 it arms a timer (trace POW id 21 `Idle timer start…`)
  and reports when the timer expires without new work.
- **Only report "ready to power down" when the idle check actually found a power event.**
  The absence of an event must explicitly mean "do not power off". An undefined or
  ambiguous result here causes a spurious power-off at the first idle of a job.
- If work arrived recently, the power-off request is **cancelled** (trace POW id 18 `Cancel
  power off request int: …, ext: …, pow flags: …`).

### Teardown (before the OFF signal)

**First, save the live PM state** of every loaded HWRTData and freelist (**D**, **O**). Without it, a fragment
whose geometry ran before the power-off fails with a page fault at address 0. Registers and fields are
[below](#pm-state-to-save-at-power-off-answers-q47).

In the observed order: dusts and units turned off (trace MAIN id 145 `GPU units deinit`,
MAIN id 144 `GPU deinit`), GPIO disabled (MISC id 4 `GPIO disabled`), write-back of the
MIPS D-cache, MMU cache invalidation, **release/reset of the BIF slot state** (see
[data-masters](data-masters.md)), final cache operations and marking the firmware as no
longer active. Only then the power sync is signalled.

### PM state to save at power-off (answers Q47)

> **Provenance.** Unless marked otherwise: **D**, from the v1.1 image. *Measured* is **O**, at 307.2 MHz with Linux 7.4 and Mesa. *Modified*
> means the original image with a single behaviour changed.

After a geometry, part of the state of the parameter buffer lives **only in PM registers** until the fragment is
kicked. An SLC flush does not save it.

This happens **before** the units lose power. For each PM context that still has an HWRTData loaded:

1. If its `state` is 3 (geometry finished) and bit 2 of its `flags` is clear: `BCAST[0x3818] = 0x10` and
   poll; `BCAST[0x12A0] = 4` and poll; `BCAST[0x1348] = 1` and poll.
2. Copy the registers to the `rogue_fwif_hwrtdata`:

   | HWRTData field | PM context 0 (geometry) | PM context 1 (fragment) |
   |---|---|---|
   | `pm_alist_stack_pointer` (`+0x98`, 64 bits) | `0x0270` | `0x0280` |
   | `pm_mlist_stack_pointer` (`+0xA0`) | `0x02C0` | `0x02D0` |
   | `vce_cat_base[0]` (`+0x08`, 64 bits) | `0x1248` | `0x1268` |
   | `te_cat_base[0]` (`+0x48`, 64 bits) | `0x1250` | `0x1270` |
   | `alist_cat_base` (`+0x88`, 64 bits) | `0x1260` | `0x1280` |

3. Copy the **live** counters of each freelist loaded in that context to its `rogue_fwif_freelist`:

   | Freelist field | Local, ctx 0 | Local, ctx 1 | Global, ctx 0 | Global, ctx 1 |
   |---|---|---|---|---|
   | `current_stack_top` | `0x0348` | `0x0350` | `0x20C8` | `0x2088` |
   | `allocated_page_count` | `0x03A0` | `0x03A8` | `0x20D8` | `0x2098` |
   | `allocated_mmu_page_count` | `0x2000` | `0x2008` | `0x20E0` | `0x20A0` |

4. Mark the context as empty: no HWRTData and no freelist loaded.

The rest of the teardown follows. The bus and memory part is, in this order:

1. all timers are disarmed;
2. the **whole MIPS data cache is written back**, so that the values above reach memory, followed by a write
   barrier;
3. `BCAST[0x3818] = 0x10` and `BCAST[0x12A0] = 4`, each with its poll. There is no `0x1348` pulse here;
4. the slot bookkeeping is reset and the firmware is marked as stopped;
5. `pow_state` = OFF, barrier, and `power_sync = 1` last.

No general SLC flush was found here. The end of each geometry already flushed the SLC for its data
master.

**Measured (BXE).** The geometry was submitted alone, the host waited until the GPU was really suspended, and only then submitted the
fragment:

| Image | Power-offs between the two jobs | Result |
|---|---|---|
| original | 27, in five kinds of render, one with 131072 triangles | every pixel right, no reset |
| modified: no PM save at power-off | 1 | **page fault at address 0** in the fragment, guilty lockup, all pixels wrong |
| modified, without the power-off | 0 | every pixel right |

In the trace of the original, the values stored at the power-off (stack tops, page counts) are the same ones that are loaded at the
kick of the fragment after the boot, now in PM context 1.

## Warm boot (power on again)

When work arrives with the GPU off, the host powers the domain on and restarts the firmware,
which re-enters through the reset vector (`0xBFC00000`, see
[execution-environment](execution-environment.md)). The firmware re-initialises (the trace
shows the APM latency and core clock again: POW id 23 `Active PM latency set to …ms. Core
clock: … Hz`) and continues processing the KCCB. No PM state is restored at boot: the next kick that
uses an HWRTData loads it from memory. A healthy warm boot does **not** cause a
page fault.

### Contexts with work left (answers Q55)

After a warm boot the firmware still knows which contexts have commands left, and schedules them by itself at the end of the boot. The host doesn't
have to kick these contexts again. Observed after a GPU restart: see
[hardware-recovery](hardware-recovery.md#when-the-recovery-fails-request_gpu_restart-answers-q55).

### PM state after the warm boot (answers Q47)

**Nothing at boot.** The PM contexts start empty. The next kick that uses the HWRTData finds it not loaded and
loads everything from memory, by the normal sequence for loading an HWRTData
([kick-geometry-ta](kick-geometry-ta.md), PM load):

- the freelists, with the saved stack top and counts;
- the catalogue bases;
- the stack pointers, then the `0x0190` and `0x0288` pulses with their polls. This part is skipped only for the
  first kick of a new geometry (`state` 2), where they restart from zero. For a fragment it must not be skipped.

The registers to *load* the stack pointers are not the ones to *save* them: `0x0268`/`0x02B8` for
context 0 and `0x0278`/`0x02C8` for context 1.

## Core clock and DVFS

- The host gives the core frequency at boot (`rogue_fwif_sysinit.initial_core_clock_speed`)
  and later with KCCB `ROGUE_FWIF_KCCB_CMD_CORECLKSPEEDCHANGE`
  (`rogue_fwif_runtime_cfg.core_clock_speed`). Trace MAIN id 93 `Core clock set to … Hz`.
- **Requirement:** parameters derived from the clock (timer ticks per ms, APM deadlines and
  watchdogs) must be **recomputed from the real value received**. The firmware must never
  run with a `0` clock: timers and APM degenerate.
- The firmware can notify the host of changes through FWCCB
  `ROGUE_FWIF_FWCCB_CMD_CORE_CLK_RATE_CHANGE`.

## Trace "pow flags" field

The POW trace entries print a 32-bit *pow flags* word alongside power-request events. This
encoding is purely internal to a firmware implementation (only the trace prints it; the
host does not parse it), so a clean-room implementation may use any encoding it chooses.
Full power sequences are in [observed-sequences](observed-sequences.md).
