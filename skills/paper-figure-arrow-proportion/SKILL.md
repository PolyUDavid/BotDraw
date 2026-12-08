---
name: paper-figure-arrow-proportion
description: >-
  Use when redrawing paper-figure A-PPT connectors: ban triangle-only /
  triangle+line fakes; prefer native PPT a:ln headEnd (Daniel t19u); enforce
  balanced head/tail clarity and gate before PASS.
---
# Paper figure arrow proportion + native PPT (t19u)

**Daniel t19u：** 交付箭头 = **PPT 原生线箭头**（见 [paper-figure-native-ppt-arrows](sand-workflow:paper-figure-native-ppt-arrows)）。禁止三角形 shape 加线。

Companion: [botdraw](sand-workflow:botdraw), [paper-figure-quality-merge](sand-workflow:paper-figure-quality-merge).

## Gold
- MSO：`a:ln` + `a:headEnd`/`a:tailEnd` on `cxnSp` or line；dash 用 `prstDash`；头清晰、线可见。
- 比例：`head` 与 `w` 协调，禁裸三角、巨三角、hairline。
- 方向对齐 ORIG。

## Hard bans
1. 三角 shape + 线段拼箭头
2. 有向边无 headEnd
3. 箭头不明显或方向反

## Gates
`qa/<fig>_native_arrow_gate.json` + 目视 SBS。详见 native-ppt-arrows。
