<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- Copyright (C) 2026 Thalles Campagnani -->

# `F16SOP` — encoding and behaviour

`F16SOP` computes two (or four) 16-bit sums of products in one instruction. Its meaning is public, but
its binary encoding is not in Mesa. This page gives the encoding.

> **Provenance.** Everything here is **O**: measured on a **BXE-2-32** (36.29.52.182) by placing hand-made
> instructions in a compute shader and reading the results. No firmware, driver or compiler was analysed for it.
> The names of the operands follow the public pages of Imagination (**P**, see
> [public description](#public-description)). The group header, the source fields and the destination fields
> are those that Mesa already encodes (**P**, `src/imagination/pco`).

> **How sure is it.** A model written only from the rules below was compared with the GPU, with random
> encodings and random inputs, two thirds of them with denormals, infinities and NaN: **96,000 of 96,000 results were
> equal in every bit**, over the five forms described here. To test your own encoder, start with the [quick check](#quick-check).

## Public description

The meaning of the instruction is public (**P**): the page *F16SOP* of the *PowerVR Instruction Set Reference* of Imagination, and
the page on the FP16 pipeline of its *Low-level GLSL* performance guide.
The rest of this page is what was measured.

| Item | What the public pages say |
|---|---|
| Operation | Two results: `j = (a*e) jop (b*f)` and `k = (c*g) kop (d*h)` |
| Operators | `add`, `sub`, `min`, `max`, `rsub` for both; `jop` can also be `mad` |
| `mad` form | Four results: `a*e+v`, `b*f+x`, `c*g+w`, `d*h+y` |
| Sources | `a`–`d` from S0–S5; `e`–`h` from S0–S5 or a special term `min(s1, 1 - s0)` |
| Half of a source | `.E0` or `.E1` on each source |
| Modifiers | The syntax shows negation on `a`–`d` and "one minus" on `e`–`h`. The guide also mentions absolute value and clamp on the inputs, and clamp on the result. **The two pages do not agree.** |
| Destination | `j` to a half of W0, `k` to a half of W0 or W1. The results can also be written as 32-bit floats |
| Phase | Phase 0; it uses the whole main ALU. A move from S3 to W1 can go with it |
| `U8` | Variants with 8-bit sources and results, selected by byte `.E0`–`.E3` |

## Operation

| Form | Results |
|---|---|
| SOP | `j = (a*e) jop (b*f)` and `k = (c*g) kop (d*h)` |
| MAD | `a*e + v`, `b*f + x`, `c*g + w`, `d*h + y` |

## Place in the instruction group

- Main ALU group, phase 0 only (`oporg` = p0). `da` is 3, as for any other phase 0 instruction.
- Order of the bytes: header (3), `F16SOP`, lower sources, upper sources, destinations, padding.
- **There is no ISS byte.** With one, the group did not write its results.
- If no upper source is used, one `00` byte stands in their place, as Mesa already does.
- W0 only, W1 only, or both can be written (`w0p`, `w1p`). The other register is not touched.
- The next group can use the result at once. No wait is needed.

## Length

`B0` is the first byte of the instruction. Bits are written `B3[5:4]`.

| `B4[2:1]` | `B5[7:6]` | Length | Form |
|---|---|---:|---|
| not 3 | 0 | 6 | SOP, short, fixed `a`–`d` (S2, S3, S4) |
| not 3 | 1 | 6 | SOP, short, fixed `a`–`d` (S0, S3 as F32) |
| not 3 | 2 | 10 | SOP, medium |
| not 3 | 3 | 11 | SOP, full |
| 3 | bit 6 = 1 | 14 | MAD, full |
| 3 | bit 6 = 0 | 14 | MAD with fixed operands. Only partly understood: **do not use** |

**Recommendation:** implement the 11-byte SOP and the 14-byte MAD first. They can express everything, and their fields are regular.
The short forms only save space.

## Fields common to all SOP forms

| Bits | Meaning |
|---|---|
| `B0` | `0x94` (`main_op` = 4, `ext0` = 1, `sngl_op` = 4). `0x84` behaves the same |
| `B1[3:0]`, `B1[7:4]` | selectors of `e` and `f` |
| `B2[3:0]`, `B2[7:4]` | selectors of `g` and `h` |
| `B3[0]`–`B3[3]` | one minus `e`, `f`, `g`, `h` |
| `B3[5:4]` | what `j` is: 0 = `a`, 1 = `b`, 2 = the operation, 3 = the operation, saturated to 0–1 |
| `B3[7:6]` | the same for `k`: 0 = `c`, 1 = `d`, 2 = the operation, 3 = saturated |
| `B4[2:0]` | `jop`: 0 add, 1 sub, 2 min, 3 max, 4 add (see [constants](#the-constants-zero-and-one)), 5 rsub. 6 and 7 mean MAD |
| `B4[5:3]` | `kop`: the same values, except that 6 and 7 act as 0 |
| `B4[7:6]` | destination, below |

`sub` is first minus second. `rsub` is second minus first.

| `B4[7:6]` | W0 | W1 |
|---:|---|---|
| 0 | `j` in the low half, `k` in the high half | S3 (all 32 bits) |
| 1 | `k` in the low half, `j` in the high half | S3 |
| 2 | `j` as F32 | `k` as F32 |
| 3 (`U8`) | S0 with two bytes replaced by `j` and `k` | S0 |

**In the `U8` destination, `B3[5:4]` and `B3[7:6]` change meaning:** they are the byte number (0–3) that receives `j`
and `k`, and both results always come from the operation. The value is saturated to 0–1 and becomes 0–255, to the nearest.
If the two byte numbers are equal, `j` is the one written.

**W0 is always written whole.** To keep one half of a register, pass that half through `j` or `k` (modes 0 and 1), or use `U8`.

## Selectors

The full forms have 5 bits per operand. The other forms have only the first 16 codes.

| Code | Source | Code | Source |
|---|---|---|---|
| `00`, `01` | S0 low, high | `0E` | `min(S1 as F32, 1 - S0 low)` |
| `02` | S1 as F32 | `0F` | `min(S1 as F32, 1 - S0 high)` |
| `03`, `04` | S2 low, high | `10`, `11` | S5 low, high |
| `05`, `06` | S3 low, high | `12`, `13`, `14` | S0, S2, S3 as F32 |
| `07` | S4 as F32 | `15` | `min(S1 as F32, 1 - S0 as F32)` |
| `08` | S5 as F32 | `16`, `17` | zero |
| `09` | constant zero | `18`–`1B` | S0 byte 0–3 (`U8`, value / 255) |
| `0A`, `0B` | S1 low, high | `1C`–`1F` | `min(S1 as F32, 1 - S0 byte 0–3)` |
| `0C`, `0D` | S4 low, high | | |

- The `min` codes exist only for `e`–`h`. For all other operands they give zero.
- **There is a single `min` unit, and `e` controls it.** If `e` has a `min` code, then `f`, `g` or `h` with **any** `min` code
  receives the same value as `e`. If `e` does not have one, they receive zero.
- One minus has no effect on a `min` code.

## SOP, full (11 bytes, `B5[7:6]` = 3)

| Bits | Meaning |
|---|---|
| `B5[0]`–`B5[5]` | saturate `a`, `b`, `c`, `d`, `e`, `f` to 0–1 |
| `B6[3:0]`, `B6[7:4]` | selectors of `a` and `b` |
| `B7[3:0]`, `B7[7:4]` | selectors of `c` and `d` |
| `B8[0]`–`B8[3]` | negate `a`, `b`, `c`, `d` |
| `B8[4]`, `B8[5]` | saturate, absolute value of S1 inside the `min` unit |
| `B8[6]`, `B8[7]` | saturate `g`, `h` |
| `B9[0]`–`B9[7]` | absolute value of `a` … `h` |
| `B10[0]`–`B10[7]` | bit 4 of the selector of `a` … `h` |

Order on each operand: absolute value, saturate, then negate (`a`–`d`) or one minus (`e`–`h`).
In the `min` unit, the absolute value and saturate bits of `e` act on S0, before the one minus.

## MAD, full (14 bytes, `B4[2:1]` = 3, `B5[6]` = 1)

`B0`–`B2`, `B3[3:0]`, `B6`, `B7`, `B9` and `B10` are the same as in the full SOP. The others change:

| Bits | Meaning |
|---|---|
| `B3[4]`–`B3[7]` | floor of `v`, `x`, `w`, `y` |
| `B4[0]` | 1 = F16 results, 0 = `U8` results |
| `B4[3]` | bit 4 of the selector of `w` |
| `B4[4]`–`B4[7]` | saturate `v`, `x`, `w`, `y` |
| `B5[0]`–`B5[3]` | saturate the **results** `a*e+v`, `b*f+x`, `c*g+w`, `d*h+y` |
| `B5[4]`, `B5[5]` | saturate `e`, `f` |
| `B5[7]` | bit 4 of the selector of `y` |
| `B8[0]`–`B8[3]` | negate `a`, `b`, `c`, `d` |
| `B8[4]`, `B8[5]` | bit 4 of the selectors of `v` and `x` |
| `B8[6]`, `B8[7]` | saturate `g`, `h` |
| `B11[3:0]`, `B11[7:4]` | selectors of `v` and `x` |
| `B12[3:0]`, `B12[7:4]` | selectors of `w` and `y` |
| `B13[0]`–`B13[3]` | absolute value of `v`, `x`, `w`, `y` |
| `B13[4]`–`B13[7]` | negate `v`, `x`, `w`, `y` |

| Result | F16 | `U8` |
|---|---|---|
| `a*e+v` | W0 low | W0 byte 0 |
| `c*g+w` | W0 high | W0 byte 1 |
| `b*f+x` | W1 low | W0 byte 2 |
| `d*h+y` | W1 high | W0 byte 3 |

- With `U8` results, W1 receives S0.
- `a`–`d` have no saturate here.
- Order on `v`, `x`, `w`, `y`: floor, absolute value, saturate, negate.
- **Exception:** if the addend uses code `09` (constant zero), the floor bit acts on the first factor instead: on `a`, `b`, `c` or `d`,
  before its other modifiers.

## The shorter SOP forms

**6 bytes, `B5[7:6]` = 1.** `a` and `b` are S0 as F32, `c` and `d` are S3 as F32. `B5[0]`–`B5[5]` saturate `a`–`f`, as in the
full form. There is no negate and no absolute value.

**10 bytes, `B5[7:6]` = 2.** `B6` and `B7` select `a`–`d`, as in the full form, with 4 bits. The modifiers belong to the **source**, not to the operand, in these groups:

| Group | Codes |
|---:|---|
| 0 | `00`, `01`, `0A`, `0B`, `0C`, `0D` |
| 1 | `02` and the `min` unit (both S0 and S1) |
| 2 | `03`, `04` |
| 3 | `05`, `06` |
| 4 | `07` |
| 5 | `08` |

| Bits | Meaning |
|---|---|
| `B5[0]`–`B5[5]` | saturate groups 0–5 |
| `B8[0]`–`B8[3]` | negate `a`, `b`, `c`, `d` |
| `B8[4]`, `B8[5]`, `B8[6]` | codes `00`, `03`, `05`: 1 = low half, 0 = the whole source as F32 |
| `B9[0]`–`B9[5]` | absolute value of groups 0–5 |

**6 bytes, `B5[7:6]` = 0.** `a` = S2 low, `b` = S3 as F32, `c` = S2 high, `d` = S4 as F32. `B5[0]`–`B5[5]` saturate the same groups, but only for
`e` and `f`, never for `g` and `h`. `B5[0]` also saturates `b` and `c`, and `B5[3]` also saturates `a` and `d`. For the `min` unit, `B5[1]` acts only on S0.
In this form, code `05` reads S2 high, not S3 low.

## Arithmetic

- **Each product is rounded to F16 first, and then the sum is rounded to F16.** Both round to nearest, ties to even. It is **not** a fused operation, also in the MAD form.
- F32 sources are converted to F16 before anything else, to nearest even. Above the F16 range they become infinity.
- The F32 destination only changes the format. **It adds no precision**: the value was already rounded to F16.
- Denormals: the arithmetic reads them as zero and writes zero instead of them, keeping the sign. Modes 0 and 1 (pass), with an F16 destination, keep a denormal half as it is.
- Overflow gives infinity.
- `0 * inf` and `inf - inf` give NaN, always written as `7E00` (`7FC00000` with the F32 destination).
- `min` and `max` return the operand that is not NaN. For zeros of opposite sign, `min` gives -0 and `max` gives +0.
- Saturate turns NaN into 0.
- `1 - 1` in the one minus modifier gives -0.

### The constants zero and one

Code `09` is more than a value: the hardware skips work for it. This only shows with zeros, denormals, infinities and NaN, but it gives a clean way to write simpler operations.

| Operand | Effect |
|---|---|
| `f` or `h` = code `09` | The second product is exactly zero, even if `b` or `d` is an infinity or NaN. With operators 0 and 1 the sum is skipped too, so the first product comes out as it is (a -0 stays -0). Operator 4 does make the sum, so -0 becomes +0 |
| any of `e`–`h` = code `09` with one minus | The multiplication by 1 is skipped: `a`–`d` pass as they are, denormals and the sign of a NaN included. `min` and `max` then compare and return them unchanged. A sum with something else still turns denormals into zero |
| `v`, `x`, `w` or `y` = code `09` | The sum is skipped, and the product comes out as it is |

`e` or `g` with code `09` and no one minus is an ordinary zero: `inf * 0` gives NaN.

So `a * e` alone is operator 0 with `f` = `09`, `a + b` is `e` = `f` = `09` with one minus on both, and `min(a, b)` is the same with operator 2.

## Speed

Loops at 307.2 MHz, cycles for each group, with 64 invocations per workgroup:

| Group | Independent, 64 workgroups | Independent, 1 workgroup | Each uses the previous result, 1 workgroup |
|---|---:|---:|---:|
| `FMAD` (one 32-bit result) | 8 | 8 | 16 |
| `F16SOP`, 6 bytes (two results) | 8 | 8 | 16 |
| `F16SOP`, 14 bytes MAD (four results) | 8 | 8 | 16 |

An `F16SOP` costs the same as one `FMAD`, for the throughput and for the wait of a dependent instruction. The gain for
16-bit code is therefore up to two sums of products, or four multiply-adds, for the price of one 32-bit multiply-add.

## Examples

Whole groups, run on the board. S0–S5 = r5, r0, r1, r2, r3, r4. W0 = r7, W1 = r8.

| Bytes | Effect |
|---|---|
| `3A 82 00 · 94 9A 9A A0 00 00 · C5 60 00 41 · C2 63 00 44 · 47 FF F1 FF` | r7 = { low: S2 low × S1 low, high: S2 high × S1 low } |
| `3A 86 00 · 94 9A 9A A0 00 00 · C5 60 00 41 · C2 63 00 44 · 87 48 FF` | the same, and r8 = S3 |
| `3A 82 00 · 94 9A 9A A0 80 00 · C5 60 00 41 · C2 63 00 44 · 47 FF F1 FF` | r7 = S2 low × S1 low, as F32 |

With `S1` = (1.25, 1.75) and `S2` = (0.5, 0.75), the first gives `3B803900` = (0.625, 0.9375).

## Quick check

1. Run the first example with every half different. Compare both halves and check that r8 did not change.
2. Change `B1` to `BA` (adds `b*f`, that is S3 × S1 high) to confirm `b` and `f`.
3. Repeat with the full form: `94 9A 9A A0 00 C0 33 44 00 00 00` in place of the six bytes.

A wrong length showed itself in a harmless way: the results went to another register or were not written. In all the
runs (several thousand encodings, including wrong lengths), **no encoding hung the GPU**. Keep the lockup detection on anyway.

## Not measured

- Other instructions in phases 1 and 2 of the same group. An `MBYP` in phase 1 was accepted and W0 stayed correct, but it was not shown to be useful.
- Predication, the repeat field, and sources or destinations outside the temporaries.
- The meaning of the 14-byte MAD with `B5[6]` = 0.
