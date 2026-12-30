<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Data master kicks

A **kick** programs the GPU registers to start a unit of work and starts the unit. Each
task type has its kick, triggered by dispatch ([client-ccb](client-ccb.md)). This page
describes at a high level what each kick does. Register addresses are in
[registers](registers.md).

> **Full kick detail:** the registers to program and the ordering dependencies are in
> [kick-geometry-ta](kick-geometry-ta.md) (geometry) and
> [kick-compute-and-3d](kick-compute-and-3d.md) (compute, fragment and transfer).

## Steps common to every kick

1. **Activate the context's memory context (BIF)** (below).
2. **Program the context's register set** in the GPU register bank (XPU broadcast on
   multicore).
3. **Load the command parameters** (the kick structure, mostly host-prepared register
   values, see [command-structs](command-structs.md)) into the unit's registers.
4. **Start** the unit and record the DM's execution state (context, offset, kick time,
   deadline).
5. Emit the kick's trace entry.

## Memory context (BIF) activation

Each `rogue_fwif_fwmemcontext` (page catalogue `pc_dev_paddr`, breakpoint) is bound to one
of the **slots 1–7** of `ROGUE_CR_BIF_CAT_BASE` on every kick. Slot 0 belongs to the
firmware itself.

Behaviour requirements:

- if the chosen slot **already holds the same page catalogue**, do **not** invalidate the
  MMU (this is what makes consecutive kicks of the same context cheap);
- when changing a slot's page catalogue, **invalidate the MMU first and then program the slot**
  (`ROGUE_CR_BIF_CTRL_INVAL` = `0x0C`, plus the SLC and PM TLB steps; exact sequence
  [below](#changing-the-owner-of-a-slot-answers-q51));
- a slot in use by a running DM **must not** be reused by another context;
- the **policy** for choosing the slot to reuse is free (LRU, round-robin, refcount…);
- the slot occupancy state is also walked during **power teardown** (`POW_OFF`, before
  signalling `power_sync = 1`) and in HWR, so the chosen bookkeeping structure must be
  walkable in finite time without corrupting active slots (see
  [power-management](power-management.md)).

### Changing the owner of a slot (answers Q51)

> **Provenance.** Unless marked otherwise: **D**, from the v1.1 image. *Measured* is **O**, at 307.2 MHz with Linux 7.4 and Mesa. *Modified*
> means the original image with a single behaviour changed.

Every write is a broadcast and every poll covers all active cores:

1. `BCAST[0x3818] = 0x10` (SLC flush/invalidate of the MMU's data); poll `0x3820` bit 2 until 0.
2. `BCAST[0x12A0] = 0x0C`; poll those bits until 0.
3. If the GPU units are powered: `BCAST[0x1348] = 1`; poll bit 0 until 0.
4. **Only then** write the new base to `BCAST[0x1208 + 8 * slot]`, low word, then high word.
5. Then select the slot in the field of the data master in `0x1240`/`0x1244`.

If a poll fails, the activation fails and the job is not kicked. No USC, PDS, TPU or MCU flush
happens here: those caches are flushed at the end of every job
(see [kick-compute-and-3d](kick-compute-and-3d.md)).

**The shortcut without invalidation** compares the base that the slot register **really holds** (read back,
bits 39:12) with the page catalogue of the context. It does not trust a software copy.

**When a slot may change.** The rule is about the slot, not about the GPU. A slot may change while other data masters run, and the
firmware waits for none of them:

- a slot is in use from the activation for a kick until that job is finished, stored or discarded;
- only a slot with no user can receive another catalogue;
- if no slot is free, the job is not kicked and is tried again later.

Nothing is written to `0x1240` when a slot is released, so an idle data master keeps selecting the slot while the base changes.

**Order of reuse.** The reference reuses the slot that was released **longest ago**. A slot that has just been released is the last candidate.

Earlier versions of this spec gave `0x1C` as the value of `0x12A0`. The right writes are those of steps 2 and 3. For the flags of a
`MMUCACHE` command, see [kernel-ccb](kernel-ccb.md#mmucache-and-running-jobs-answers-q48-d-o).

#### Measured: which write matters

Ten contexts alive at once on the 7 slots, each with the same virtual addresses and different data. Compute jobs
in turn, the GPU always powered, every output word checked. Every job changes the owner of a slot.

| `0x3818 = 0x10` | `0x12A0` | `0x1348 = 1` | Wrong jobs |
|---|---|---|---|
| yes | `0x0C` | yes | **0** of 400 (original) |
| yes | `0x1C` | yes | **0** of 1000 |
| yes | `0x1C` | no | **0** of 1000 |
| yes | `0x0C` | no | **0** of 1000 |
| no | `0x0C` | yes | **0** of 1000 |
| no | `0x0C` | no | **0** of 1000 |
| yes | `0x04` | yes | **0** of 1000 |
| yes | `0x04` | no | **0** of 1000 |
| yes | `0x08` | yes | **993** of 1000 |
| yes | `0x08` | no | **993** of 1000 |
| yes | `0` | yes | **393** of 400 |
| yes | `0` | no | **993** of 1000 |
| no | `0` | yes | **993** of 1000 |
| no | not written | no | **93** of 100 |

- **Bit 2 of `0x12A0` (page catalogue) is necessary and sufficient** in this test. Nothing else replaces it.
- Bit 4 in `0x12A0` changes nothing, and the poll still ends.
- Without bit 2, the first wrong job is always job 7 (counting from 0), the first one that reuses a slot. Its output is written to the
  buffer of **another context**. There is no fault, no hang and no reset.
- Jobs that touch many pages hide the problem: with 1 MiB of input per context, 100 of 100 jobs passed with `0x12A0 = 0`.

`0x3818` and `0x1348` were not needed in this test. Keep them: it did not cover page tables in the SLC that change, nor the PM.

**Not measured:** transfers, and the invalidation *after* the new base (the reference always does it before). A stale catalogue
gave wrong data here, never a hang, so a hang at a slot change has another cause.

## Geometry kick (TA / DM 2 and 6)

- Loads the geometry buffers from `rogue_fwif_cmd_geom` (0x70 B): VHeap, TPC, TE region
  headers, list stack pointers (ALIST/MLIST), Parameter Buffer base.
- Binds the HWRTData to the HW context and configures the local/global freelist.
- On multicore, geometry runs on the **primary core**. The second geometry pipe (DM 6) uses
  the second core of the active core list.
- Starts the geometry unit (TA).

## Fragment kick (3D / DM 3)

- Loads `rogue_fwif_cmd_frag` (0x1E0 B): ISP configuration, tiles in flight, dusts,
  partition mask, ZS/MSAA buffers.
- Binds the HWRTData already tiled by geometry.
- Starts the 3D (fragment) unit. It can be a **partial render** (`FRAG_PR`) started by the
  SPM (see [partial-render-spm](partial-render-spm.md)).

## Transfer kick (TQ)

- `rogue_fwif_cmd_transfer` (0xC0 B). Blit/resolve through the 3D pipeline (TQ_3D), the TDM
  (TQ_TDM) or 2D (TQ_2D), depending on the type.

## Compute kick (CDM / DM 4)

- `rogue_fwif_cmd_compute` (0x60 B): compute PDS/USC state, work-group configuration.
- Activates the memory context, programs the register set and starts the CDM.

## Completion

The GPU signals completion in `ROGUE_CR_EVENT_STATUS` (HW2, IRQ task). The firmware handles
the completion of the corresponding DM:

- updates the HWRTData and freelist state (geometry), flushes the TPC, etc.;
- **flushes the DM's caches** (front-end, USC/PDS, TPU, MCU fence, then SLC) **before**
  retiring, so the host never sees the job done before its output is written back (see
  "Completion: per-job cache flush" in [kick-compute-and-3d](kick-compute-and-3d.md));
- retires the command from the cCCB and processes the updates (see
  [client-ccb](client-ccb.md));
- re-evaluates scheduling for the DM, to see whether more work is ready.
