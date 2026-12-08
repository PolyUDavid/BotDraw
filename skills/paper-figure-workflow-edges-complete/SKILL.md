---
name: paper-figure-workflow-edges-complete
description: >-
  Use when paper-figure redraw is missing arrows, connector lines, forks, or
  workflow edges that exist in ORIG (Daniel t23u: text OK but arrows
  burned/incomplete). Measure every ORIG edge once, then draw native PPT
  connectors in one pass; gate edge_count vs ORIG. Locked into botdraw.
---
# paper-figure-workflow-edges-complete（Daniel t23u）

**失败类：** 文字不叠了，但 **箭头/连线/分叉/工作流边不完整**——相对 ORIG「烧掉」或漏画，流程看不清。

## 硬合同
1. **边清单先于绘制。** 对 ORIG（或金标）建 `diag/<fig>_workflow_edges.json`：每条有向/无向边含 `id, from, to, kind (solid|dash|curve|fork), head|tail, panel`。禁止凭印象少画。
2. **量完就画（配合 throughput）。** Runtime 只加载 [botdraw](sand-workflow:botdraw) 一次；边清单 → 一次 builder 用 [paper-figure-native-ppt-arrows](sand-workflow:paper-figure-native-ppt-arrows) 全部落成（`cxnSp`/`a:ln`+`headEnd`/`tailEnd`/`prstDash`）。禁止「先过文字门禁再回头补箭头」的多轮仪式。
3. **完整性门禁。** `qa/<fig>_workflow_edges_gate.json`：`n_redraw >= n_orig`（允许合理合并同线，禁止净减少）；关键边（Fourier→FiLM、分支内 LN→…→LN、Cross-Gating、Inverse 入/出、轴箭头）缺一则 FAIL。
4. **清晰度。** 线宽/虚线样式对照 ORIG；箭头头尾可见；不得被色块盖住（z-order）；不得用三角 shape 拼线。
5. **与文字解耦。** 文字不重叠 ≠ 工作流完整。`ocr_font_overlap` PASS 不能代替本门禁。

## 自检
- Dual/Backbone 内模块间无连接线 → FAIL
- Cross-Gating / Inverse Head 悬空无入边 → FAIL
- 输入 Fourier 波形到算子/求和无边 → FAIL

## 反馈
主人裁切归档 `user_feedback_*/workflow_arrows_*` → 更新本技能与 botdraw Catalog。
