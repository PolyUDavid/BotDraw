---
name: paper-figure-quality-merge
description: >-
  Locked stack mirrors botdraw including t22–t45 (ortho arrows, arrow-proofread
  校审, panel-block-detail, nn-heatmap-layout, forbid-reuse-1to1, bend match,
  visual-layout-harmony). Runtime: botdraw once.
---
# quality-merge

入口 [botdraw](sand-workflow:botdraw)。Runtime 只加载一次。
必含：throughput · workflow-edges-complete · native-ppt-arrows · **arrow-proofread（t32u 校审）** · arrow-proportion · **panel-block-detail（t34u）** · **[paper-figure-nn-heatmap-layout](sand-workflow:paper-figure-nn-heatmap-layout)（t40u–t44u）** · **[paper-figure-forbid-reuse-1to1](sand-workflow:paper-figure-forbid-reuse-1to1)（t37u–t45u）** · **[paper-figure-visual-layout-harmony](sand-workflow:paper-figure-visual-layout-harmony)（t45u）** · layout-gates（轴朝外） · a2d-gold-refine · containment · textbox-adapt · chart-label-boxes · ocr-proportion · mso-fidelity · illustrator-layer-trace / scene-ui。
文字 PASS ≠ 边完整 ≠ 板块细节齐 ≠ 箭头够长 ≠ 方向正确 ≠ 头够大 ≠ 不压字 ≠ 网络全拓扑 ≠ 热图够级 ≠ 箭头扎对参照 ≠ 密图无死白 ≠ 线宽跟 ORIG ≠ 双车 1:1 ≠ 尾接线束 ≠ 热图构图跟 ORIG ≠ Validation 边框清楚 ≠ Panel B 箭头 1:1 ≠ 先量后画 ≠ 弯折跟 ORIG ≠ 层不叠 ≠ 同角色字号 ≠ 比例和谐。
t40u 门禁：`nn_schematic_ok` · `heatmap_grade_ok` · `arrow_referent_ok` · `whitespace_ok`。清单 `gold_bars/fig01_nn_heatmap_arrow_whitespace_t40u/checklist.md`。
t41u–t43u 门禁：`nn_line_weight_ok` · `cars_1to1_ok` · `arrow_loom_tail_ok` · `heatmap_orig_match_ok` · `validation_panel_ok` · `panel_b_arrows_1to1_ok` · `proportion_measure_ok`。清单 `gold_bars/fig01_nn_line_arrow_car_heatmap_t41u/checklist.md`。PASS 前须有 `diag/<fig>_ocr_proportion.json` 与 `diag/<fig>_ocr_layout.json`（或同等量测 JSON）。Panel B 箭头走 workflow-edges-complete + native-ppt-arrows + arrow-proofread，边清单只量一次。
t44u 门禁：`arrow_bend_match_ok` · `layer_overlap_ok` · `font_role_ok`。弯折箭头的 waypoint 跟 ORIG；禁止叠层（Q-FLN/分支标题、ε 压进 Closure、Cross-Gating 头堆叠、字穿箭头）；同角色 Q/ε 同字号，拥挤标签调开。PASS 前自检这三类 SBS 裁切。清单 `gold_bars/fig01_arrow_bend_overlap_font_t44u/checklist.md`。
t45u 门禁：`text_marker_clearance_ok` · `module_gutter_ok` · `schematic_scale_ok` · `card_title_clearance_ok` · `visual_harmony_ok`。OCR 叠字通过不等于比例和谐。Fig01：摊平四尺度 Fourier；Sparse FBG 输入不压点；Guardian NN 缩回量到的框；Validation 卡片不吃标题。规则在 visual-layout-harmony，并由 forbid-reuse-1to1 锁住。清单 `gold_bars/fig01_visual_layout_harmony_t45u/checklist.md`。
