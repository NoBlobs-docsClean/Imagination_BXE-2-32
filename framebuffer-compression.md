<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# Framebuffer compression — memory layout and use

The PBE can compress the colour that it writes, and the texture unit can read it back. Mesa has the bits that turn it on,
but not the layout in memory. This page gives the layout.

> **Provenance.** The layout and the behaviour are **O**: measured on a **BXE-2-32** (36.29.52.182, 307.2 MHz) with the original v1.1 firmware and
> Mesa. The test rendered to memory filled with a pattern, looked at which bytes changed, and read the surface back with a texture.
> No firmware, driver or compiler was analysed for it, except in [role of the firmware](#role-of-the-firmware-answers-q50-d). Field names are **P**, from Mesa (`csbgen/rogue/pbestate.xml` and `texstate.xml`).

> **How sure is it.** A decoder written only from the rules below was compared with the GPU, with random pictures, sizes and
> 25 formats: **395,875 of 395,875 pixels were equal** (four seeds not used to write it). For the formats up to 32 bits per pixel
> the texture unit also returned all 312,674 pixels exactly. To test your own code, start with the [quick check](#quick-check).

## Summary

- Set `compression` in the PBE state and `compression_mode` = 2 (`FB_DIRECT_8X8`) in the texture state. Nothing else is needed: no register, no table and nothing from the firmware.
- **The headers are below the address, and the pixels are at the address.** Both state words take the address of the pixels.
- Lossless compression does **not** make the surface smaller. It needs 1/32 **more** memory. Only the lossy modes save memory.
- Use it for formats of up to 32 bits per pixel. The texture unit does not read 64 and 128 bits back correctly.
- **It is not always faster.** See [time](#time) before you turn it on by default.

## State words

| Where | Bits | Value |
|---|---|---|
| PBE `REG_WORD0` | 3 | `compression`: 1 = on |
| | 2 | block size: 0 = 8x8, 1 = 16x4 (linear only) |
| | 60 | must be **1** for linear surfaces of 8 and 16 bits per pixel, 0 otherwise. Without it, too few blocks are written and the read fails |
| | 61 | 32x2. The PBE accepts it, but the texture has no mode to read it. Leave 0 |
| | 62–63 | `tfbc_lossy`: 0 = lossless, 1 = 75 %, 2 = 50 %, 3 = 25 % |
| Texture `WORD1` | 54–55 | `compression_mode`: 2 = 8x8, 3 = 16x4 |
| | 56–57 | `lossy_compression_mode`: the same value as in the PBE. If they differ, the read is wrong |

- **The BXE follows the `TFBC` definitions of Mesa**: the lossy modes give exactly 75, 50 and 25 % of the size.
- **There is no indirect mode here.** The texture modes 4–7 set bit 56, which is the lossy level on this GPU. In Mesa, bit 60 of the PBE has two names,
  `comp_iaddr_mode` and `pair_tiles`. Here it acts as described above, not as an address mode.

## Tiles

A tile is **256 bytes of uncompressed pixels**. Its shape in pixels:

| Bits per pixel | Twiddled | Linear, 8x8 | Linear, 16x4 |
|---:|---|---|---|
| 32 | 8 x 8 | 8 x 8 | 16 x 4 |
| 16 | 8 wide x 16 high | 16 x 8 | 32 x 4 |
| 8 | 16 x 16 | 32 x 8 | 64 x 4: **do not use**, the read fails with many sizes |

- Twiddled surfaces ignore the 16x4 bit when they are written, and reading them as 16x4 fails. Always use 8x8 for them.
- **Order, twiddled:** Morton, with the lowest bit from y, over the width and height rounded up to powers of 2. This is the order of the uncompressed surface.
- **Order, linear:** row by row. The stride must be a multiple of the width of the tile. Any height works, if it is at least one tile.

## Addresses

For the address `A` in the state words and tile number `i`:

| | Place | Size |
|---|---|---:|
| Header | `A - 8 * (i + 1)` | 8 bytes |
| Data | `A + 256 * i` | up to 256 bytes |
| Data, lossy | `A + 192 * i`, `A + 128 * i`, `A + 64 * i` | up to 192, 128, 64 bytes |

- **Alignment of `A`: 64 bytes.** The PBE ignores the lower bits. Multiples of 64 up to 4096 were tested.
- **Allocation for `n` tiles:** `8 * n` bytes, rounded up to 64, below `A`, and `256 * n` bytes (or the lossy size) from `A` on. The unused bytes of a tile are not
  written.
- Example: 64x64 `R8G8B8A8` has 64 tiles: 512 bytes of headers from `A - 512`, and 16384 bytes of pixels.

### Mip levels

With `mipmaps_present`, the texture unit finds the levels by itself, and **leaves room for the headers of the next level**:

`A[l+1] = A[l] + data[l] + align(8 * tiles[l], 128)`

- `data` and `tiles` use the dimensions rounded up to powers of 2, halved for each level. Example, 64x64 with 32 bits: 0, 16896, 21120, 22272.
- The offsets are the same in the lossy modes, so a mip chain saves no memory.
- Measured for 32, 16 and 8 bits per pixel. For 8 bits the test only sees the address modulo 2048 bytes.
- **Levels smaller than a tile are read as uncompressed.** Their address was not measured.

### Layers

The step between layers does not change: it is the one of the uncompressed array (64x64 with 32 bits: 16384 bytes). So the headers of layer `n` fall on the last
pixels of layer `n - 1`. **Do not compress an array that is read through one view with several layers.** Separate views, each with one layer and its own address, are fine.

## Header

| Bits | Meaning |
|---|---|
| 15–0 | four widths of 4 bits: how many bits each channel uses per pixel. All 0 = a tile of one colour, without data |
| 28–16 | changes with the content, like a checksum. **The texture unit ignores it**: 0 and inverted values read back the same |
| 31–29 | always 0 in what we saw. Also ignored |
| 63–32 | the minimum of each channel |

**A tile of one colour writes only its header.** A clear therefore costs 8 bytes per 256. The colour is in bits 63–32, repeated to fill
32 bits for 8 and 16 bits per pixel (`0x1234` becomes `0x12341234`).

## Data

The tile is a list of 64 words of 32 bits (128 words of 16 bits for `R5G6B5`), in the order of the pixels in the uncompressed surface: row by row if linear, Morton if
twiddled. For each word, the stream has one delta per channel, lowest bit first, channel 0 first. The value is **`minimum + delta`**, modulo the size of the channel.

The size is words x sum of the widths / 8 bytes, rounded up to 16 bytes. A tile that cannot be compressed uses its 256 bytes and nothing more.

| Format | Channels of the word, lowest bit first |
|---|---|
| `R8`, `R8G8`, `R8G8B8A8`, `B8G8R8A8`, `A1R5G5B5`, `B4G4R4A4` | its four bytes, whatever they mean |
| `R5G6B5` | 5, 6 and 5 bits. In the header, each minimum has its own byte |
| `A2B10G10R10` | the word is rotated left by 2 first: then 2 (A), 10, 10, 10 |
| `B10G11R11` | rotated left by 10 first: then 10 (B), 11 (R), 11 (G) |
| `R16`, `R16G16` | two channels of 16 bits. Each has two widths: one for the low byte of the delta, one for the high byte |
| `R32_UINT` | one channel of 32 bits, with one width for each byte of the delta |
| `R32_SFLOAT` | the same, after a rotation by 1 to the left, so that the sign is the lowest bit |

`A2B10G10R10_UINT` is treated as the four bytes, not as 2:10:10:10.

The inside of a lossy tile was not studied.

## Formats

| Group | Lossless | Lossy |
|---|---|---|
| `R8`, `R8G8`, `R8G8B8A8`, `B8G8R8A8`, also sRGB | exact | works. Largest error for noise: 3, 9 and 47 of 255 |
| `R5G6B5`, `A1R5G5B5`, `A2B10G10R10`, `B10G11R11`, `R32_SFLOAT` | exact | **do not use**: large errors |
| `R16_SFLOAT`, `R16G16_SFLOAT` | exact | bad for noise (error of 0.1, 0.4 and 4 for values from 0 to 1) |
| `B4G4R4A4`, `R16_UINT`, `R16G16_UINT`, `R32_UINT` | exact | not measured |
| 64 and 128 bits per pixel | **the texture reads wrong values** | the same |

**64 and 128 bits.** The PBE writes each 8x8 pixels as 2 or 4 tiles, and tile `u` of `k` holds the bytes `u`, `u + k`, `u + 2k` and `u + 3k` of
each pixel. The texture unit does not put the bytes back in order. No other bit of the state words that we tried changed this.

**Samples.** 2 and 4 samples work, with exact results. The number of tiles is multiplied by the number of samples.

## Rules for the driver

1. **Small surfaces.** If the width or the height is smaller than a tile, the texture reads the surface as **uncompressed**, but the PBE still
   compresses it. Turn compression off for them. (Linear surfaces of 32 bits that are exactly one tile wide did work with any height.)
2. **Render area.** Every tile that the area touches is written whole, and its pixels outside the area become **zero**. Align the area to the tile, or load
   the whole tile first. Tiles that the area does not touch stay as they are.
3. **Before the first use, nothing is needed.** Headers full of `00`, `FF` or `A5` read as 0, without a fault or a hang.
4. **Barriers.** Nothing more than for an uncompressed surface. Eight rounds of render, read, clear, read on the same address, in one submission, gave exact results.
5. **CPU and display.** After the job ends, the CPU sees the compressed data in memory. It can decode it with the rules above. A display that does not know this format needs an
   uncompressed copy.

## Role of the firmware (answers Q50, D)

It does not know the layout, and it does almost nothing for compression:

- `fbcdc_state_table_base`, `fbcdc_large_state_table_base` and `tfbc_compression_control`: **never read** by this
  build.
- **No step of initialisation, kick or completion depends on whether a surface is compressed.** The state words that the
  host prepares are all that turns it on.
- **Between the write and the read:** only the normal flush at the end of each job. No invalidation
  specific to compression was found.
- **Choice of the format:** the firmware makes none.
- **CPU, display or another context:** the firmware does nothing.

`CR_FB_CDC_ZLS` gives a hint for depth (**P**): it counts the tiles of the compressor in units of "8x8x32 DWords".

## Time

1024x1024 `R8G8B8A8`, best of 4 runs, measured twice. The read is a compute shader that fetches each texel once.

| | Content | Uncompressed | Lossless | Lossy 50 % |
|---|---|---:|---:|---:|
| Render, all cases | all | 41.1–41.3 ms | 41.1 ms | 41.1 ms |
| Read, linear | all | 5.98 ms | 5.98 ms | — |
| Read, twiddled | one colour | 6.8–7.6 ms | 5.98 ms | 5.98 ms |
| | gradient | 6.4–8.0 ms | **14.1 ms** | 12.9 ms |
| | noise | 6.4–6.8 ms | **14.7 ms** | 10.3 ms |

- 5.98 ms is the cost of the shader itself, and the render is limited by the shader too. So this test does not show any gain of bandwidth.
- **Twiddled surfaces with real content were read about twice as slowly.** We do not know why, or whether it also happens with sampled textures of a real
  application. Measure with your benchmarks, where the memory is the limit, before you enable it.

## Quick check

1. Clear 64x64 `R8G8B8A8_UNORM`, twiddled, 8x8, in memory filled with a pattern. Expected: only the 512 bytes below the address change, to 64 headers with
   the colour in the high half.
2. Render noise. Expected: the 512 bytes below and the 16384 bytes from the address on, and headers that end in `8888`.
3. Read it with `compression_mode` = 2 and compare.

## Not measured

- Depth and stencil (`CR_FB_CDC_ZLS`): a different path.
- 3D images, the `TILED` memory layout, and rotation.
- Load of a compressed attachment by the background object.
- The order of the samples inside a tile.
- The benefit in a frame that is limited by memory.
