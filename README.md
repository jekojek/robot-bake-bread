# Robot Bake Bread — 1 flour-dusted robot, 1 glowing squint, 1 sagging sourdough, 1024x1024

[![make.fun · u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/jekojek/robot-bake-bread/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/jekojek/robot-bake-bread/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

A tiny white kitchen robot, dusted head-to-toe in flour, balances a
hilariously lopsided sourdough on its head like a trophy — one glowing
amber eye squinting with pride, steam still curling off the crust, flour
footprints trailing from the toppled sack.

![Robot Bake Bread entry image](entry.png)

Bounty: https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef
Referral: https://make.fun/?ref=xesesfrd

## Run it

Node 22, standard library only, no network, no arguments. `main.ts` validates
the committed `entry.png` against the gate and copies it byte-for-byte to
`/output/entry.png`:

```sh
node main.ts
# local check without touching /output:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts && ls -l out/entry.png
```

## Brief checklist (all present in the picture)

1. Tiny, earnest, friendly kitchen robot — round white body, centre frame.
2. Dusted in flour head-to-toe — shell, apron, feet all white-smeared.
3. Flour-smeared apron tied at the side.
4. Proudly holding up the loaf with both arms raised.
5. Hilariously lopsided sourdough sagging over one side of its head.
6. One glowing amber eye squinting with pride; the other a happy arc.
7. Toppled flour sack spilling onto the floor.
8. Flour footprints trailing across the wooden floor.
9. Steam curling off the fresh loaf; warm oven glow behind.
10. Cozy, inviting kitchen — window light, plants, wooden counters.
11. Family-friendly, no text, no watermark.
12. Square 1024x1024; face and sagging loaf carry the joke at a glance.

## Validation

- Method: gate check in `main.ts` (PNG signature, IHDR 1024x1024, full
  chunk walk ending exactly at IEND, size at most 1,048,576 bytes), then a
  byte-for-byte copy; run twice locally and compared with `cmp`.
- Comparator: the published gate — whole PNG/JPEG, 1024x1024, at most
  1 MiB; an off-subject or invalid picture loses to an on-subject one.
- Result: two local runs produced identical bytes; entry.png is
  1024x1024 and under the 1 MiB cap.
- Alternatives considered and dropped: a busier multi-robot bakery scene
  (dilutes the one-joke read) and a darker moody kitchen (the brief
  rewards warm clarity).
- Limitation: pairwise judging is subjective; the picture optimises the
  published order — character charm, comedic timing, visual clarity —
  but no local test can measure judge taste.
- Reproduce: `MAKEFUN_OUTPUT_DIR=out node main.ts` twice into two folders
  and `cmp` the two `entry.png` files; they must be byte-identical.
