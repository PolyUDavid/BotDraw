---
name: paper-figure-quality-merge
description: >-
  Locked stack mirrors botdraw including t22–t40 (ortho arrows, arrow-proofread
  校审, panel-block-detail, nn-heatmap-layout). Runtime: botdraw once.
---
# quality-merge

入口 [botdraw](sand-workflow:botdraw)。Runtime 只加载一次。
必含：throughput · workflow-edges-complete · native-ppt-arrows · **arrow-proofread（t32u 校审）** · arrow-proportion · **panel-block-detail（t34u）** · **[paper-figure-nn-heatmap-layout](sand-workflow:paper-figure-nn-heatmap-layout)（t40u）** · layout-gates（轴朝外） · a2d-gold-refine · containment · textbox-adapt · chart-label-boxes · ocr-proportion · mso-fidelity · illustrator-layer-trace / scene-ui。
文字 PASS ≠ 边完整 ≠ 板块细节齐 ≠ 箭头够长 ≠ 方向正确 ≠ 头够大 ≠ 不压字 ≠ 网络全拓扑 ≠ 热图够级 ≠ 箭头扎对参照 ≠ 密图无死白。
t40u 门禁：`nn_schematic_ok` · `heatmap_grade_ok` · `arrow_referent_ok` · `whitespace_ok`。清单 `gold_bars/fig01_nn_heatmap_arrow_whitespace_t40u/checklist.md`。
