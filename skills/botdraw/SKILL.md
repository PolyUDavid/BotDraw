---
name: botdraw
description: >-
  PRIMARY BotDraw entry: 1:1 A-PPT (+B). Locked t12–t19, t22 throughput, t23
  workflow-edges-complete. Runtime: Skill botdraw ONCE then measure→build→gate.
---
# botdraw — 主入口（可复制 · 又快又好 · 边完整）

仓库：[PolyUDavid/BotDraw](https://github.com/PolyUDavid/BotDraw)

**下一台 bot：只加载本技能。** `internaldraw` / `internaldraw-2` → 本技能。

## Runtime vs Catalog（t22u）
| 模式 | 做什么 |
|------|--------|
| **Runtime** | **Skill 一次 botdraw**。量测→一次 builder→批 gates→SBS。禁止把 Catalog 当 checklist 逐条再 Skill。见 [paper-figure-throughput](sand-workflow:paper-figure-throughput)。 |
| **Catalog** | 验收细则；克隆/培训时读，**不是每图画一遍**。 |

**吞吐：** 模板锁后 ≥6–10 张 A-PPT/时。单图 >150 tool calls 仍无 SBS = 违规。同失败类最多 2 次全量 rebuild → `STOP_SAME_CLASS`。

**边完整（t23u）：** 文字不叠 ≠ 工作流完整。必须有 `diag/<fig>_workflow_edges.json` + `qa/<fig>_workflow_edges_gate.json`；缺 ORIG 箭头/连线/分叉 → FAIL。见 [paper-figure-workflow-edges-complete](sand-workflow:paper-figure-workflow-edges-complete)。箭头 **量完就画**（边清单 → 一次 native `headEnd` 落盘）。

## Catalog（复制用）
0 onboard · 1 **botdraw** · 2 quality-merge · 3 **throughput** · 4 **workflow-edges-complete (t23u)** · 5 data-provenance · 6 gold-bar · 7 media-slot · 8 fig01-gold-bar · 9 full-omml · 10 source-symbol · 11 arrow-proportion · 12 **native-ppt-arrows** · 13 scene-ui · 14 illustrator-trace · 15 type-calibration + text-clearance · 16 **ocr-proportion** · 17 **mso-fidelity** · 18 **textbox-adapt** · 19 **chart-label-boxes** · 20 **box-containment** · 21 font-proof · 22 layout-distribution · 23 semantic-overlap · 24 spatial-ocr · 25 layout-gates · 26 hierarchical+dense · 27 indistinguishable · 28 a-ppt/replica/vector-ui · 29 b-blender · 30 unified-delivery · feedback-to-skill。

## Daniel 增补
| 标记 | 技能 | 要点 |
|------|------|------|
| t12u | mso-pptx-fidelity | PowerPoint 为准 |
| t13u | ocr-proportion-layout | OCR 字号+布局 |
| t15u | box-only | 云电脑跑 |
| t16u | fig01-gold-bar | Inside 短标题 |
| t17u | textbox-adapt | 一语义一框 |
| t18u | chart-label-boxes | 点标注单框 |
| t19u | containment + native-ppt-arrows | 子不越父；`a:ln`+headEnd |
| t22u | throughput | Runtime 一次加载；量→画→门禁 |
| **t23u** | **workflow-edges-complete** | **ORIG 每条工作流边都要在；量完就画；禁「箭头烧掉」** |

## 硬标准
1:1 · OMML · 零叠字叠图 · **工作流边完整** · 原生箭头 · 子在父内 · 媒体槽完整 · 门禁绿≠目视 PASS。

## 每图快流水线
1. OCR + **workflow edge 清单**（一次）
2. 一个 builder（文字+**全部边**一起画）
3. 批 gates（含 workflow_edges_gate + native_arrow + containment）
4. SBS → parent
