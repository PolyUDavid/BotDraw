---
name: botdraw
description: >-
  PRIMARY entry for BotDraw paper-figure redraw: 1:1 editable A-PPT (optional
  Blender B). Locked stack t12–t19 + throughput (t22u). Runtime: load THIS once
  (not 20+ Skill calls). Next bots load botdraw first.
---
# botdraw — BotDraw 入口（主入口 · 可复制 · 又快又好）

仓库：[PolyUDavid/BotDraw](https://github.com/PolyUDavid/BotDraw)

**下一台 bot：只加载本技能。** 别名 `internaldraw` / `internaldraw-2` → 本技能。

## Runtime vs Catalog（Daniel t22u · 防变慢）
| 模式 | 做什么 |
|------|--------|
| **Runtime（画图时）** | **只 Skill 一次 botdraw**（本文件已含硬标准）。然后直接量测→写 builder→跑 gates→SBS。禁止把下面 Catalog 当 checklist 逐条再加载。详见 [paper-figure-throughput](sand-workflow:paper-figure-throughput)。 |
| **Catalog（复制/培训）** | 下列技能是验收细则与沉淀；克隆仓库或写新 bot 时按需读全文，**不是每图画一次**。 |

**吞吐：** 模板锁后目标 ≥6–10 张 A-PPT/小时。单图 >150 tool calls 仍无 SBS = 违规。同失败类最多 2 次全量 rebuild，再 → `STOP_SAME_CLASS` 干净重画。

## 新 bot 预调试
[paper-figure-onboard-selftest](sand-workflow:paper-figure-onboard-selftest) → `qa/onboard_selftest.json` `ready:true`。

## 状态轴
`measurement` · `source_review` · `visual_review` · `owner_acceptance` · `native_application_review` · `delivery_integrity` — [paper-figure-quality-merge](sand-workflow:paper-figure-quality-merge)。禁改旧 FAIL 报告。

## Catalog 加载表（复制用 · 非 Runtime 仪式）
0 onboard-selftest · 1 **botdraw** · 2 quality-merge · 3 **throughput (t22u)** · 4 data-provenance · 5 gold-bar-calibration · 6 media-slot-harmony · 7 fig01-gold-bar · 8 full-omml · 9 source-symbol-audit · 10 arrow-proportion · 11 **native-ppt-arrows (t19u)** · 12 scene-ui · 13 illustrator-layer-trace · 14 type-calibration + text-layout-clearance · 15 **ocr-proportion-layout (t13u)** · 16 **mso-pptx-fidelity (t12u)** · 17 **textbox-adapt (t17u)** · 18 **chart-label-boxes (t18u)** · 19 **box-containment (t19u)** · 20 font-renderer-proof · 21 layout-distribution · 22 semantic-overlap-exceptions · 23 spatial-ocr-pairing · 24 layout-gates (+2) · 25 hierarchical-measure + dense-region · 26 indistinguishable-gate · 27 a-ppt / faithful-replica / vector-ui · 28 b-blender · 29 unified-delivery · feedback-to-skill。

## Daniel 增补
| 标记 | 技能 | 要点 |
|------|------|------|
| t12u | mso-pptx-fidelity | PowerPoint 为准；未开 PPT → NOT_PERFORMED |
| t13u | ocr-proportion-layout | OCR 字号比例+布局 |
| t15u | （行为） | 只在 box 跑 |
| t16u | fig01-gold-bar | Inside 短标题；禁 caption pile 微移 |
| t17u | textbox-adapt | 一语义一框；禁孤字母行 |
| t18u | chart-label-boxes | 点标注单框单行 |
| t19u | box-containment + native-ppt-arrows | 子不越父；`a:ln`+headEnd，禁三角拼线 |
| **t22u** | **throughput** | **Runtime 只加载 botdraw 一次；measure→build→gate；禁技能仪式与微移循环** |

## 硬标准（画时对照，不必再 Skill）
1:1 · 真 OMML · 零叠字叠图 · 原生箭头 · 子框在父内 · 媒体槽完整 · B 禁灰块糊图 · 门禁绿≠目视 PASS。

## 每图流水线（快）
1. OCR/量测 → `diag/<fig>_ocr_*.json`（每图一次）
2. 写/跑 **一个** builder → `out_A/<fig>.pptx`
3. 批跑 gates + containment/arrows JSON
4. LO 导出 + SBS → parent 目视；FAIL 则整图/整区重画，不 nudge

## PASS 前
```bash
python3 tools/quality_sync.py selftest
FIG_ROOT=<figroot> python tools/ocr_font_overlap_gate.py A FigXX
FIG_ROOT=<figroot> python tools/layout_type_shape_gate.py A FigXX
```
+ SBS + native_arrow + containment。
