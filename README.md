# png-squeeze

[![make.fun](https://make.fun/badge/Limit99/makefun-png-squeeze-2)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/rank/Limit99/makefun-png-squeeze-2.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/reward/Limit99/makefun-png-squeeze-2.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeeze 1280×720 RGBA screenshots into the smallest lossless PNG, for
[make.fun bounty png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127).

## How it works

`main.ts` (Node stdlib only, no network) rewrites each input PNG losslessly:

1. **Decode** the input to RGBA (full PNG decoder: colour types 0/2/3/4/6, bit depth 8,
   PLTE/tRNS, all five filters).
2. **Pick the best colour form**: a palette (≤256 colours, transparent entries first,
   ordered by count or by luminance), grey / grey+alpha when every pixel is grey, RGB / RGBA
   otherwise, or a tRNS key when there is exactly one fully transparent value no opaque
   pixel uses.
3. **Pick the best row filter**: a fixed filter (0/1/2/4), the minimum-sum heuristic, the
   fewest-distinct-pairs heuristic, or brute force (each row tried with all five filters,
   each weighed by zlib after the 32 KiB written before it). Every choice is weighed by
   zlib at level 6 plus its PLTE/tRNS chunk bytes; the smallest wins, first on a tie.
4. **Re-encode** the winner's filtered data with the best of a small fixed set of zlib
   settings (level, memLevel, strategy) and keep the smallest stream.

Deterministic: no clock, no randomness, fixed iteration order — two runs write identical
bytes. One image at a time, bounded memory, ~12 s for the 8 practice images on this machine.

## Practice set (local grade)

| instance | bytes | points |
|----------|------:|-------:|
| i001 | 12,496 | 718.37 |
| i002 | 51,852 | 705.54 |
| i003 | 106,644 | 674.38 |
| i004 | 105,605 | 696.32 |
| i005 | 16,552 | 742.25 |
| i006 | 178,606 | 690.73 |
| i007 | 60,890 | 701.87 |
| i008 | 24,897 | 714.16 |

Total **557,542 bytes, score 705,452** — above the kit's scale (666,661) and far above the
house baseline fixed-paeth (420,399).

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
