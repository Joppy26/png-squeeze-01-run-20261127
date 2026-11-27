# PNG Squeeze — Lossless Screenshot Compressor

![make.fun bounty](https://make.fun/badge/png-squeeze-01-run-20261127.svg)
![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Joppy26/png-squeeze-01-run-20261127/rank.svg)
![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Joppy26/png-squeeze-01-run-20261127/reward.svg)

Entry for the [Squeeze screenshots into the smallest PNG bounty](https://make.fun/bounty/png-squeeze-01-run-20261127).

## What it does

`main.ts` (Node 22, built-ins only, no dependencies) reads each `/input/<id>/image.png`
(1280x720 RGBA screenshot) and writes the smallest lossless PNG it can as
`/output/<id>/image.png`, creating the output directory itself. Every pixel decodes
back exactly, including fully-transparent pixels' colours.

Per image it:

1. Analyses the pixels: distinct colours (up to 256), whether every pixel is grey,
   whether every pixel is opaque, and whether a single fully-transparent value can
   be keyed with `tRNS`.
2. Tries the lossless forms that fit: palette (colour type 3, ordered by count and
   by luminance) when the image holds at most 256 colours; grey (type 0) or
   grey+alpha (type 4) when every pixel is grey; RGB (type 2) or RGBA (type 6)
   otherwise, with a `tRNS` key when the image has exactly one transparent value.
3. Tries filter choices per form (fixed filters 0/1/2/4, per-row minimum-sum,
   per-row fewest-distinct-byte-pairs, and per-row brute force scored by real zlib
   output at level 4 with the previous 32 KiB as dictionary), screening each
   candidate at zlib level 6 and weighing in its PLTE/tRNS chunk bytes.
4. Re-deflates the winner at zlib level 9 (best of default and filtered strategy)
   and writes only IHDR / PLTE / tRNS / IDAT / IEND, bit depth 8, not interlaced.

## Determinism

The program is fully deterministic: no clock, no randomness, no
environment-dependent variation. Two runs on the same input write byte-identical
outputs. It budgets the wall by work, not by the clock: one practice run of all 8
instances takes about 17 seconds locally.

## Practice results

Scored with the kit's scorer on the practice set: **703,048** (house baseline
fixed-paeth 1.0.0 scores 420,399 on the same set). Per instance: i001 718,370;
i002 700,442; i003 665,035; i004 692,439; i005 742,251; i006 689,890; i007 701,871;
i008 714,083 (points x 1,000).

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

On the server it runs as `node /bot/main.ts`, reading `/input` and writing `/output`.
