# PNG Squeeze — png-squeeze-01-run-20261127

[![png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/zenganteng0987/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/zenganteng0987/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless PNG re-compressor for the make.fun png-squeeze-01-run-20261127 bounty.
`main.ts` (Node 22, no dependencies) reads the 8 stored RGBA screenshots of a
set from `/input/<id>/image.png` and writes the smallest lossless PNG it can
for each to `/output/<id>/image.png`, inside one 60-second wall budget.

How it squeezes, per image:

1. **Colour-type reduction** — palette (≤256 colours, transparent entries
   first so `tRNS` stays short), grey / grey+alpha, RGB / RGBA, or a `tRNS`
   key when every non-opaque pixel is one fully transparent value.
2. **Per-row filter choice** — fixed filters, minimum-sum, fewest distinct
   byte pairs, or brute force (each row's five filters weighed by a real
   level-4 deflate after the 32 KiB written before it).
3. **Screening** — every form × filter choice is weighed by zlib level 6
   (the scale compressor's setting); the winner is re-deflated at level 9
   (default and `Z_FILTERED` strategies) and the smallest stream wins.

Deterministic: no clock, no randomness, fixed work per image, so two runs
write byte-identical files. If one image ever fails, the entry falls back to
an exact copy of its stored input, so the instance stays answered.
