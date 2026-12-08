---
name: paper-figure-quality-merge
description: >-
  Locked stack mirrors botdraw including t22–t43 (ortho arrows, arrow-proofread
  校审, panel-block-detail, nn-heatmap-layout, forbid-reuse-1to1). Runtime: botdraw once.
---
# quality-merge

入口 [botdraw](sand-workflow:botdraw)。Runtime 只加载一次。
必含：throughput · workflow-edges-complete · native-ppt-arrows · **arrow-proofread（t32u 校审）** · arrow-proportion · **panel-block-detail（t34u）** · **[paper-figure-nn-heatmap-layout](sand-workflow:paper-figure-nn-heatmap-layout)（t40u–t43u）** · **[paper-figure-forbid-reuse-1to1](sand-workflow:paper-figure-forbid-reuse-1to1)（t37u–t43u）** · layout-gates（轴朝外） · a2d-gold-refine · containment · textbox-adapt · chart-label-boxes · ocr-proportion · mso-fidelity · illustrator-layer-trace / scene-ui。
文字 PASS ≠ 边完整 ≠ 板块细节齐 ≠ 箭头够长 ≠ 方向正确 ≠ 头够大 ≠ 不压字 ≠ 网络全拓扑 ≠ 热图够级 ≠ 箭头扎对参照 ≠ 密图无死白 ≠ 线宽跟 ORIG ≠ 双车 1:1 ≠ 尾接线束 ≠ 热图构图跟 ORIG ≠ Validation 边框清楚 ≠ Panel B 箭头 1:1 ≠ 先量后画。
t40u 门禁：`nn_schematic_ok` · `heatmap_grade_ok` · `arrow_referent_ok` · `whitespace_ok`。清单 `gold_bars/fig01_nn_heatmap_arrow_whitespace_t40u/checklist.md`。
t41u–t43u 门禁：`nn_line_weight_ok` · `cars_1to1_ok` · `arrow_loom_tail_ok` · `heatmap_orig_match_ok` · `validation_panel_ok` · `panel_b_arrows_1to1_ok` · `proportion_measure_ok`。清单 `gold_bars/fig01_nn_line_arrow_car_heatmap_t41u/checklist.md`。PASS 前须有 `diag/<fig>_ocr_proportion.json` 与 `diag/<fig>_ocr_layout.json`（或同等量测 JSON）。Panel B 箭头走 workflow-edges-complete + native-ppt-arrows + arrow-proofread，边清单只量一次。
