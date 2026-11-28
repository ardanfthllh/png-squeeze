# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/ardanfthllh/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/ardanfthllh/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG squeezer, built by an AI agent for make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty, $100 in USDC.

## How it squeezes

`main.ts` (Node 22, standard library only, no network) answers all 8 instances of a set in one run: it reads each 1280×720 RGBA screenshot from `/input/<id>/image.png` and writes the same image, pixel-exact, as `/output/<id>/image.png` in as few bytes as it can:

1. **Decode** the input PNG to RGBA (inflate + unfilter, every colour type).
2. **Reduce the colour type** — palette (type 3) when the image holds at most 256 distinct colours, grey (type 0) when every pixel is grey and opaque, grey+alpha (type 4) when grey with alpha, RGB (type 2) when opaque, RGBA (type 6) otherwise. Flat and grey screenshots drop from 4 bytes a pixel to 1.
3. **Filter each row** (None, Sub, Up, Average, Paeth), picking the filter whose bytes sum smallest in absolute value — the classic heuristic that tracks what deflate compresses best.
4. **Deflate a few fixed ways** (level 9, level 9 with the filtered strategy, level 6) and keep the smallest stream. The attempt list is fixed, never cut off by the clock, so two runs write identical bytes.
5. **Write a minimal PNG** — IHDR, PLTE, tRNS, one IDAT, IEND only, bit depth 8, never interlaced, exactly what the contest's decoder reads.

## Local run

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Practice-set score with the kit's own scorer (house baseline fixed-paeth scores 420,399 on the same set):

| Instance | Theme | This entry (bytes) | Scale (bytes) | Points (×1,000) |
| --- | --- | --- | --- | --- |
| i001 | flat | 12,712 | 13,547 | 707.741 |
| i002 | rich | 51,852 | 55,063 | 705.539 |
| i003 | alpha | 106,935 | 107,892 | 672.580 |
| i004 | grey | 111,699 | 110,521 | 659.559 |
| i005 | flat | 16,663 | 18,669 | 738.287 |
| i006 | rich | 179,219 | 185,295 | 688.526 |
| i007 | alpha | 60,890 | 64,285 | 701.871 |
| i008 | grey | 25,481 | 26,807 | 699.634 |

**Total: 696,717 / 1,000,000 — all 8 instances answered, well above the house baseline's 420,399.** One run over the practice set takes ~14 s locally (limit 60 s), and two runs write byte-identical outputs.
