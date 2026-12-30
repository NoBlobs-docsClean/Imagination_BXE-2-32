<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Capabilities for OpenGL 4.6 and OpenGL ES 3.2 — BXE-2-32 (answers Q63 to Q72)

What the hardware can do, measured on the SpacemiT K1 on 2026-12-26 and 27, with the mainline kernel and Mesa. **O** = measured on this GPU, **P** = public source, **likely** = neither.
"Not measured" means that nothing is known. No firmware was analysed for this page. "Original firmware" is v1.1; "free firmware" is v1.2 of this project.

| Question, item 1 | Answer | Source |
|---|---|---|
| Q63: geometry shaders | **yes**, with 4 vertex tasks and a plain draw before them; the free firmware v1.2 works as it is | **O** |
| Q65: tessellator | **no** | **O** |
| Q66: a change in the firmware | **yes**, a small one: 4 vertex tasks | **O** |
| Q67: work-group of 1024 invocations | **no**: 512 is the maximum | **O** |
| Q68: render of 16384 pixels | **no**: 8192. It can be made from four renders | **O** |

## Q63 and Q64 — geometry shaders

### The recipe that works (O)

With these four things, geometry shaders were right with the original and with the free firmware:

1. **4 vertex tasks:** `PDS_CTRL` (`0x0600`), bits 15:8.
2. **A plain draw of 300 to 600 vertices before the geometry shader**, first in the same job or in the job before it. It can be invisible (triangles with no area).
3. A vertex task of 4 blocks and a geometry shader task of 3 to 5 blocks: see [Size of the tasks](#size-of-the-tasks-o).
4. The size of the vertex equal to `OUTPUT_SEL.vtxsize`, and a maximum of vertices that counts each `cut`.

**Why the plain draw: a small plain draw makes the next job with a geometry shader hang, every time.** Up to 288 vertices in the job before it hang, 300 or more don't (12 to 13 batches of 24). Vertices of all the instances count.
It happens with both firmwares, so the firmware is not the cause. The reason inside the hardware is not known. These things don't help: the small draw repeated 20 times, a wait of 3 seconds, a compute job between them, more registers.
Turning the GPU off between the two jobs helps. A geometry shader after another one, or after a large draw, is fine. With 3 to 96 plain vertices in the same job the result was not reliable.

| With the recipe | Exact runs |
|---|---|
| 100 draws in a job, 25 draws in a job, 409600 primitives | 6 of 6 each |
| parameter buffer of 4 MB, with partial renders | 4 runs with 6 wrong pixels each |
| **free firmware v1.2**, a buffer that grows, 409600 primitives | **12 of 12** |
| the same, 819200 primitives | 4 of 4 |

### The output limit (O)

The input of the geometry shader is always right. What gets lost is its **output**, when the tasks that run together have too much of it. Then vertices of different tasks mix (wrong pixels) or the geometry hangs.

Measured with a slow shader, 3000 input vertices and an output vertex of 5 dwords, against the exact number of pixels:

| Vertex tasks allowed (`PDS_CTRL`, bits 15:8) | Largest "maximum of vertices" that is right | First one that fails |
|---|---|---|
| 4 | 20 | 24, in half of the runs |
| 8 | 12 | 16 |
| 16 | 6 | 8 |
| 24 | 4 | 6, sometimes |
| 3, 5, 6, 7, 9, 10, 12, 14, 15 | no reliable size | |

**Use only 4, 8 or 16 tasks.** The other numbers up to 15 give wrong pixels even with a small output. The task holds `instances × maximum of vertices`, so use one instance for each task. Above 16 tasks the register makes no difference.
Fast shaders often pass above the limit, because their tasks don't overlap, so a fast test proves nothing.

**The free firmware v1.2 with the default number of tasks:** in draws of 409600 primitives 0 of 6 were exact, and the original passed 24 of 24. Only draws in which the parameter buffer **grows** fail: with a fixed buffer of 48 MB all are right.
The free firmware takes longer to answer the out-of-memory event. With 4 tasks that time is enough. See [partial-render-spm.md](partial-render-spm.md#time-to-answer-an-out-of-memory-event-o).

### Size of the tasks (O)

Too few registers in `VDM_STATE5` give rare hangs that look like a fault of the firmware. With 4 registers for each block of `vs_usc_unified_size`:

- **Vertex task:** 2 blocks hung in 10 to 30% of the large draws; 4 blocks passed 12 of 12.
- **Geometry shader task:** 1 to 3 blocks gave the same result. Many draws in one job were not measured.
- More is not always better: 7 blocks were worse than 3. The exact rule is not known.

### Control stream (O)

`VDM_STATE0` with `gs_enable = 1` and `gs_present = 1`. `gs_present` announces **4** words, `hs_present` 2 and `ds_present` 4. The words come **after** the ones of the vertex shader, in the same block or in
a block of their own. `gs_enable = 1` without them hangs the geometry, and the normal recovery works.

| Word | Bits | Field |
|---|---|---|
| 1 | | address of the PDS data |
| 2 | | address of the PDS code |
| 3 | 7:0 | size of an output vertex, in dwords. It must be **equal** to `vtxsize` of `OUTPUT_SEL`: any other value gives wrong pixels or a hang |
| 3 | 17:8 | maximum of vertices for one instance, where each `cut` **counts as one more**: 3 vertices and a `cut` need 4 |
| 3 | 22:18 | instances for each primitive, minus 1 |
| 3 | 31:23 | no effect seen |
| 4 | | the layout of `VDM_STATE5`: 5:0 PDS data size, 9:6 PDS temporaries, 15:10 unified size, 24:16 common size, 29:25 maximum of instances for each task. The unified size must hold the registers that the PDS program writes, times the instances, or the tasks overwrite each other |

### Path of the data (O)

1. The vertex shader writes its outputs to **coefficient registers**, which are in the common store allocation of its batch, and not to the UVS.
2. The geometry shader reads them from the same allocation, at `slot × stride`. The shaders do the whole copy.

- `vs_usc_common_size` of the vertex shader must not be 0. With 0, the vertex shader never runs and the geometry tasks repeat without end.
- The writes must be complete before the vertex task ends. Reading a written register back was enough; without it the geometry shader read garbage.
- The `DOUTU` of the vertex shader must be conditional (`cc = 1`), as in Mesa. With `cc = 0` it hangs.

### PDS registers at the start (O)

| Register | Vertex shader | Geometry shader |
|---|---|---|
| T0 | vertex index | instance of the geometry shader (0 to 31) |
| T1 | instance index | primitive ID, which starts again at each instance of the draw |
| T2 | **slot in the batch** | slots of vertices 1 to 4, 8 bits each, the first in the low byte |
| T3 | 0 | slots of vertices 5 and 6 |

The program of the geometry shader only needs the `DOUTW` of these values and the `DOUTU`. Batches of 24 vertices were seen for triangle lists, and smaller ones with a small `cam_size`. Let one vertex task hold a whole batch (`vs_max_instances`).

### Primitives and output (O)

| Topology | Order of the vertices |
|---|---|
| triangle list | (0,1,2) (3,4,5) |
| triangle strip | (0,1,2) (1,3,2) (2,3,4) (3,5,4) |
| triangle fan | (0,1,2) (0,2,3) |
| lines with adjacency | 4 slots |
| triangles with adjacency | 6 slots |

The hardware also puts together points, lines and line strips, and it handles primitive restart.

- Write a vertex to the UVS from address 0, then `emit`. `cut` ends a strip. The task ends with `endtask`. With `emit` and `endtask` together on the last vertex and no `cut`, nothing was drawn.
- Each invocation can emit a different number, also none. No count has to be given.
- 256 vertices in one invocation, as two strips of 128, worked only in a draw of one task at a time. With 1000 vertices nothing is drawn.
- Buffers and atomics work in the shader.
- **The object type of the ISP sets the kind of the output primitive** (triangle 0, line 1, point 2 to 4), in the usual state words. The three values of `gs_output_topology` change nothing.
- **Order in the output vertex:** position, varyings, point size, layer.
- **Varyings** reach the fragment shader with the exact values. The **layer** works for each primitive and for each strip (3 layers), and **textures** work in the geometry shader.
- **`gl_PrimitiveID` in the fragment shader:** the public bits (`primitiveid` of the `DOUTI`, `pres_prim_id`, `generate_primitive_id`) change nothing, in any combination. Pass T1 of the geometry shader as a flat varying: right in 64 of 64 primitives.
- **Speed:** 3000 vertices took 4.1 ms, against 3.7 ms without a geometry shader.
- There is no viewport for each primitive: see Q72.

### Limits against the API (O)

| Limit | OpenGL 4.6 | Hardware |
|---|---|---|
| invocations for each primitive | 32 | **32**: 1, 2, 4, 8, 16 and 32 were exact with 409600 triangles |
| vertices for each invocation | 256 | **20** `emit` + `cut` with 4 vertex tasks, 8 with 8 tasks and vertices of 5 dwords. 32 loses triangles and 64 hangs |
| components of all of its vertices | 1024 | maximum of vertices × dwords of a vertex: **185** with 4 tasks, 100 with 8. 4092 to 4095 of 4096 triangles from 244 dwords, and 100 to 200 lost from 265. 16 tasks already lose some with 36 |
| components of one output vertex | 128 | 129 to 131 dwords in tiny draws. The fragment shader reads varyings right up to dword 124 |
| components of one input vertex | 64 | **68** dwords (position and 64 components) with a `cam_size` of 6, and 32 dwords with 24 |

Both limits of the output hold together: at most 20 vertices **and** at most 185 dwords.

**For the 256 vertices and 1024 components of OpenGL (likely):** split the shader into up to 32 hardware invocations. Each one runs the whole shader and emits only its own window of vertices. This was not built.

**Large input vertices:** the common size of the vertex task (`VDM_STATE5`, bits 24:16, in units of 16 dwords) must be `batch × dwords / 16`, rounded up. Twice that size hung with 32 dwords or more. With 64 dwords a batch of 12 hung and a batch of 6 was right. A batch of 6 is
enough for a triangle with adjacency.

## Q65 — tessellation

**There is none (O).** `tess_enable`, `hs_present` and `ds_present` change nothing. The words are skipped and never used, even with addresses that are not mapped, and the draw comes out as usual.

**Patches as input of a geometry shader work (O).** With `PATCH_LIST`, no `tess_enable` and `patch_count` set, there is one invocation for each patch. Sizes 1 to 10 were right with the usual state. T2 has the slots of the first four vertices and T3 the next ones; the
vertices of a patch follow each other in the batch, so the first slot is enough. Sizes 8, 16, 24, 25 and 32 were right with
`cam_size` at least as large as the patch. With the usual 24, a patch of 32 gives a page fault.

**For the emulation:** use compute shaders. With the output limit, a geometry shader can only make a few triangles for each task at full speed.

## Q66 — what the firmware must do

**One thing: 4 vertex tasks (O).** The control stream has all the rest. A hang is found and recovered like any other.

- The limit is `PDS_CTRL` (`0x0600`), bits 15:8. Use 4, 8 or 16; 4 gives the most room for the output of each task.
- **It can change for each job (O)**, when a plain draw of 300 vertices or more is there too: 4, 8, 16 and the default value written before every draw were right in 44 of 44. Without the plain draw, every second geometry shader hung. An earlier version of this page said
  that the write itself was the cause: that was wrong.
- **The simple solution is a fixed limit of 4 in the initialisation.** Plain draws stay right and take the same time: 3.0 ms with 4 tasks and 3.3 with the default for 3000 vertices. With 1 or 2 tasks plain draws hang.
- **The plain draw belongs in the driver.** The firmware doesn't know which job has a geometry shader.
- The recovery runs the initialisation again, so the register goes back to the value that is written there.
- `pds_ctrl` of `rogue_fwif_cmd_geom` is only for two errata, by the comment in the kernel header (**P**), so it is not a limit for one job.
- **Out of memory:** a fast answer to the event gives more margin. See [partial-render-spm.md](partial-render-spm.md#time-to-answer-an-out-of-memory-event-o).
- **Partial render in the middle of a geometry shader: works (O)**, with nothing more from the firmware.
- **Store and resume of the geometry (O):** the switch happens only **between** draws of a job, never inside one. The mainline driver has it off for geometry by default (`ctx_switch` 0xc; 0xe turns it on). With the original firmware and the recipe, 8 runs for each case:

  | Job, and what interrupts it | Result |
  |---|---|
  | 200 draws, draws of 3000 vertices | 8 exact |
  | 200 draws, draws of 30 vertices | 7 exact, one with 10 wrong pixels |
  | 25 draws, draws of 30 vertices | 5 exact, the others with 10 to 28 wrong pixels |
  | 25 draws, draws of 3000 vertices | the first one hung; the rest of the series is not valid |

  Plain geometry was exact in all of its runs. The job that interrupts is also "the job before", so a small one may cause the hang of the recipe. A plain draw at the start of each resume was not tried.
- **Errata:** no public BRN in Mesa for this GPU (`BRN70165`, `BRN72168`, `BRN72463`, `BRN74056`) is specific to geometry shaders (**P**). The hardware issues found in practice are the output/task limit and the hang after a small plain draw above (**O**).

## Q67 — compute

**1 and 2. The CDM counts the tasks of a group modulo 16 (O).** Without any barrier:

| Tasks asked for | Invocations | Invocations that ran |
|---|---|---|
| 16 | 512 | 512 |
| 17 | 544 | 32 |
| 24 | 768 | 256 |
| 32 | 1024 | 512 |

So a group has at most 16 tasks, that is **512 invocations**, for any shape. The job may end without an error, with invocations missing. With barriers it hangs or gives wrong results.
This GPU runs 16 compute tasks at the same time, which is one full group. **No register value raised that number (O).** The compute field of `PDS_CTRL` (`0x0600`, bits 31:24) can only lower it:

| Field | Tasks at the same time |
|---|---|
| 4, 8, 16 | 4, 8, 16 |
| 32, 48, `0x40` (default), `0x7F`, `0x90` to `0xC0` | 16 |
| `0x81`, `0x82`, `0x84`, `0x88` | 1, 2, 4, 8 (bit 31 doesn't count) |

With less than 16, a group of 512 invocations with a barrier hangs.

**3. Barriers:** the one of Mesa is software, with two counters in coefficient registers (**P**). No hardware barrier that gives the slot back is known.

**4. Other work in the slots: no deadlock (O).** 400 groups of 512 invocations with barriers, five times, while one process drew vertices and another one drew large targets without a pause. All results were right, and the time was 4 to 5 times longer.

**5. Another way to give 1024:** none. 512 × 2 is accepted, and half of the group doesn't run. The shader must be split at its barriers, or run as more than one group with memory in place of the shared registers.

**6. Shared memory:** up to 16128 bytes in coefficient registers work (**O**). 16384 hangs in a shader with a barrier, because the two counters pass the 4096 registers. The kernel reports 4096 registers for it (**O**).

**7. 32 KiB:** ordinary memory works, with 32768 bytes and 16 groups (**O**). Mesa already does it above a limit. No other local memory is known.

## Q68 — 16384 pixels

**1. The maximum of a render is 8192 (O).** In a target 16384 pixels wide, every primitive that stays below 8192 is right. A primitive with one vertex above 8192 **disappears whole**, with no error.
The limit is therefore in the positions of the vertices, as Mesa says for the 13.4 format. Targets of 8224 and 8320 pixels drew nothing at all. Which block drops them was not found.

**2. Four renders: yes.** A twiddled image of 16384 × 16384 has the same memory as four images of 8192 × 8192 one after the other (**O**):

| Part | Offset, in bytes |
|---|---|
| top left | 0 |
| bottom left | 1 × `8192 × 8192 × bytes per texel` |
| top right | 2 × the same |
| bottom right | 3 × the same |

This was checked with a clear of each part and a read of the whole. So each render gets the address of its part, and the viewport moves by 8192. The fragment shader must add 8192 to its position. A linear target works with an offset in
the address too: see item 5. `ISP_RENDER_ORIGIN` holds the first tile of a render (**P**), but the public job structures only have it for transfers; it was not tried.

**3. 16.8:** Mesa already sets this bit (**P**), and the limit is 8192 with it. With the value 0 the limit is the same (**O**): 8190 is right, and a primitive that reaches 8200 disappears.

**4. The texture unit reads 16384 × 16384 (O):** also 6 layers, 15 levels, the linear layout and cube maps. `texelFetch` and nearest sampling with normalised coordinates were exact, also at 1/16 from the border of a texel.
The checks were windows of 512 pixels at the corners, in the middle and around 8192. Linear filtering was right to 0.1 of 255, half a texel and a quarter of a texel away from the centre, up to 16384 × 16384. Shaders can also write it.

**5. The PBE writes it, when the job is not larger than 8192 (O):** a job 8192 wide was right in linear memory with rows of up to 32768 texels, from any column tried. For the twiddled layout, use the address of the part, as in item 2.
Mesa today cuts the destination of a clear or a copy at 8192 and leaves the rest undefined. That has to be fixed in the driver.

**6. Compression and depth buffers above 8192 (O):**
- **Depth buffers (`D32_SFLOAT`, twiddled):** work up to 8192 × 8192 in one render. In a direct 16384 × 16384 render, nothing (not even a clear) is written past 8192. Splitting into **four 8192 × 8192 renders** at the same four quadrant offsets as item 2 (`0..3 × 8192 × 8192 × 4`) works, and the texture unit reads all four quadrants up to 16384 × 16384.
- **Framebuffer compression (8×8 twiddled `R8G8B8A8_UNORM`):** PBE write + TPU read works up to 8192 × 8192, and the **TPU reads compressed 16384 × 16384** surfaces cleanly up to `(16383, 16383)` (with the 32 MiB of headers below the data base `A`). Because headers sit immediately below `A`, a 16384 × 16384 target split into four 8192 × 8192 PBE passes cannot use compression directly (each quadrant's headers would land in the previous quadrant's pixel data).

**7. Vertices outside of the target:** in a target of 1024 pixels, vertices up to 1 000 000 pixels outside, on the left and on the right, were right (**O**). `BRN70165` did not show up in this test.

## Q69 — transform feedback

Measured with `VK_EXT_transform_feedback` of Mesa and one buffer.

1. **One stream only (O).** An `emit` to stream 1, 2 or 3 is captured as stream 0, with the same data. An `emit` to all four gives four vertices of stream 0, one after the other. `VTXSIZE`, the three sizes in `STATE_STREAM_OUT0` and the stream number of the
   instruction change nothing. The input register that should tell the streams (**P**) always reads 1.
   For several streams, draw once for each stream, with a shader that emits only that one (**likely**: each pass alone was measured, the whole sequence was not built).
2. **At its start** the program gets the streams that are present and the primitive ID (**P**). It reads the vertices from the vertex store with the stream-out instruction.
3. **Order (O):** the order of the API, with strips and fans already split, also with instances and primitive restart, and with a geometry shader. 30000 vertices came out complete.

   | Topology | Captured |
   |---|---|
   | strip of 7 | (0,1,2) (1,3,2) (2,3,4) (3,5,4) (4,5,6) |
   | fan of 6 | (0,1,2) (0,2,3) (0,3,4) (0,4,5) |
   | line strip of 5 | (0,1) (1,2) (2,3) (3,4) |

4. **Rasterised stream:** only stream 0, with `stream0_ta_output` (**P**). To draw another one, the compiler must put it in the place of stream 0.
5. **Counts (O):** the stream-out instruction counts in a persistent temporary: primitives needed in the high 32 bits, written in the low ones. There is no other known counter. The query of Mesa returns the sum of both and leaves the second value of the
   Vulkan query unwritten: that has to be fixed in the driver.
6. **Overflow: the hardware checks it, but only when the program asks (O).** Without the test bit the instruction **writes past the end of the buffer**. Mesa doesn't set it today: 144 bytes in a buffer of 48 wrote 96 bytes too many.
   What works is two passes:
   - the first pass has the test bit. It writes nothing, adds to "needed" and sets the overflow predicate of the stream, and the global one;
   - the second pass has the condition on one of these predicates. It writes, and adds to "written", only when all fits.

   With 100 bytes and 48 for each triangle, 2 whole triangles were written; with 100000 bytes, 2083. For several buffers, test all of them before the second pass and use the global predicate (**likely**; only one buffer was measured).
7. **Provoking vertex and adjacency:** the odd triangles of a strip come as in the table, with the first vertex kept in its place. Nothing else was found.

`TRANSFORM_FEEDBACK_QUERY_BITS` = 32 matches the size of each of the two counters.

## Q70 — 64 bits and atomics

1. **64-bit floats: likely none.** The public list of instructions has no operation for them, and the manufacturer's driver for a BXE-4-32, of the same family, reports `shaderFloat64` as not supported (**P**,
   [vulkaninfo](https://gist.github.com/Hugobros3/2eebbf0a398d6d305a94147af289c4dd)). Encodings outside of the list were not searched. So `double` has to be emulated with integers; its speed was not measured.
2. **Useful for the emulation (P):** 32 × 32 + 64 multiply-add, 64 + 32 add, add with carry, high half of a product, find the top bit, count bits, and the fused multiply-add of 32 bits for the exact error of a product.
3. **64-bit atomics:** none in the public list (**P**).
4. **Compare and exchange in memory:** not in the public list of atomics (add, sub, exchange, min, max, and, or, xor). The one of Mesa, a read and a write in an exclusive section, is right (**O**): 4096 invocations raised one counter
   to 4096 with no number repeated or lost.

## Q71 — texel buffers

1. **Three components work (O):** `U32U32U32` with a texel every 12 bytes, from 1000 to 16 777 216 elements. The first texel may be at any multiple of 12 bytes (1, 2, 3, 4, 8, 16 and 5461 texels tried). `F32F32F32` and `S32S32S32` are right too, with 100000 elements.
2. **A texture with one dimension and an index of 32 bits:** none known. The 2D image does the work.
3. **Maximum:** **134 217 728** elements of one component were right, as 8192 × 16384 (**O**). Rows of 16384 texels also work, so 268 435 456 is likely.
4. **Outside of the buffer: keep the comparison in the shader (O).** Without it, the GPU returns 0 only past the last **row** of the image. In the rest of the last row it reads the memory after the buffer.

## Q72 — viewports, lines and polygons

1. **One viewport (O).** The GPU always reads the words of one viewport. `view_port_count` for 2, 4 or 16 is ignored, and so is the index that the shader writes. If the words of a second viewport are there, the geometry hangs. So send one, and do the transform of the
   others in the shader.
2. **Polygons as lines or points: yes (O).** Only the object type of the ISP changes, to `LINE_FILLED_TRIANGLE` or `POINT_FILLED_TRIANGLE`; `pointlinewidth` is the width. A triangle of 27 × 14 pixels gave its 68 border pixels at width 1,
   195 at width 3, and 3 points. All three edges are drawn. The constant depth bias works for lines and points. Flat inputs have the value of the first vertex on all three edges and points. The slope bias works too, on triangles and on
   their lines: with a slope of 0.2 over 27 pixels, a factor of 5 moved the border of the depth test by 5 pixels. **Hiding an edge (O):** `PRIMITIVE_TOPOLOGY = TRI_LIST_EDGE` (8) consumes 4 indices per triangle (3 indices draw nothing; 4 draw indices `0..2`), but no value of the 4th index (`0`, `1..7`, `0xffffffff` in 32-bit; `0`, `7`, `0xff`, `0xffff` in 16-bit) hid any edge — all three edges were always drawn.
3. **Other kinds of lines, coverage for smooth edges:** nothing in the public definitions (**P**).
4. **Distance along a strip:** nothing in the public definitions (**P**).
5. **Bounding box:** no input for it is known in the tiling engine. It is safe to ignore, because the application only promises that the primitive is inside.
