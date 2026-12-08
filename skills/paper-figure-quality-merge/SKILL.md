---
name: paper-figure-quality-merge
description: >-
  Locked stack mirrors botdraw including t22–t34 (ortho arrows, arrow-proofread
  校审, panel-block-detail, arrow length). Runtime: botdraw once.
---
# quality-merge

入口 [botdraw](sand-workflow:botdraw)。Runtime 只加载一次。
必含：throughput · workflow-edges-complete · native-ppt-arrows · **arrow-proofread（t32u 校审）** · arrow-proportion · **panel-block-detail（t34u）** · layout-gates（轴朝外） · a2d-gold-refine · containment · textbox-adapt · chart-label-boxes · ocr-proportion · mso-fidelity · illustrator-layer-trace / scene-ui。
文字 PASS ≠ 边完整 ≠ 板块细节齐 ≠ 箭头够长 ≠ 方向正确 ≠ 头够大 ≠ 不压字。
