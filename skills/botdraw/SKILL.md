---
name: botdraw
description: >-
  PRIMARY BotDraw entry. Quality-first efficient accurate redraw (t27u); t12–t29
  craft locks; Runtime botdraw once.
---
# botdraw — 主入口

仓库：[PolyUDavid/BotDraw](https://github.com/PolyUDavid/BotDraw)

**下一台 bot：只加载本技能一次。**

## 优先级（t27u）
**质量好 + 高效准确。** 时间不卡死；禁随便搞；也禁技能仪式空转。历史「一批约 1h」= 能力参考，不是交差借口。见 [throughput](sand-workflow:paper-figure-throughput)。

## Runtime
Skill 一次 botdraw → 量测（边+motif+走线 ortho）→ 一次 builder → 批 gates → SBS。

## 锁定要点
- 边完整 [workflow-edges-complete](sand-workflow:paper-figure-workflow-edges-complete)
- 箭头走线 [native-ppt-arrows](sand-workflow:paper-figure-native-ppt-arrows)：**正交弯折优先、端点接满**（t29u），禁三角拼线
- A2D 精品 [a2d-gold-refine](sand-workflow:paper-figure-a2d-gold-refine) + `gold_bars/owner_a2d_t24u/`
- 框包含 / OCR 比例 / MSO / textbox / chart labels（t12–t19）

## Catalog
quality-merge · throughput · workflow-edges · a2d-gold-refine · native-ppt-arrows（t29u ortho） · containment · textbox-adapt · chart-label-boxes · ocr-proportion · mso-fidelity · illustrator-layer-trace · scene-ui · …（Runtime 不逐条加载）
