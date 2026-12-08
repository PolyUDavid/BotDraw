---
name: paper-figure-nn-heatmap-layout
description: >-
  Use when a neural-net schematic, heatmap, callout arrow, or dense panel
  drifts from ORIG (Daniel t40u): full topology not empty shells, Cycles-grade
  heatmaps or equal, callout tips on the same physical referent, arrow
  scale/alignment, and no large dead whitespace. Gates nn_schematic_ok,
  heatmap_grade_ok, arrow_referent_ok, whitespace_ok. Locked into botdraw.
---
# paper-figure-nn-heatmap-layout（Daniel t40u）

**失败类：** 网络图画成空壳、热图达不到 Cycles 级、标注箭头没扎到 ORIG 同一物理对象、箭头比例或对齐漂移、密图面板里留大块死白。

金标清单：`gold_bars/fig01_nn_heatmap_arrow_whitespace_t40u/checklist.md`（只 checklist，不含主人私有截图）。

## 硬合同
1. **神经网络全拓扑（`nn_schematic_ok`）。** 画出 ORIG 上看得见的每一层、节点行、skip/残差和层间连线。先写 `diag/<fig>_nn_topology.json`（层名、节点数、边）。标了 "NN" 的圆角矩形、单色灰卡、没有节点的壳 = 空壳 = FAIL。拓扑跟 ORIG（谁连谁），禁止换成通用 MLP。
2. **热图 Cycles 级或同等（`heatmap_grade_ok`）。** 色图、动态范围、空间结构对齐 ORIG。达到 Blender Cycles 观感，或同等：平滑、可辨结构。糊截图、色阶海报块、一块平涂冒充热图 = FAIL。B 槽热图仍走 [paper-figure-b-blender](sand-workflow:paper-figure-b-blender) 的 Confirmation Cycles；2D 科学热图可以用同等观感的矢量单元或高分辨率栅格。
3. **标注箭头扎同一物理参照，并校比例与对齐（`arrow_referent_ok`）。** 每个 callout 尖落在 ORIG 的同一物理对象上（同一芯片、曲线峰、热图单元、神经元或 inset），尖心在该对象墨迹上。比例跟 ORIG：头肉眼可辨，既不巨也不发丝。杆的接近角跟 ORIG。扎到旁边空白或兄弟模块 = FAIL。长度与正交仍归 [arrow-proofread](sand-workflow:paper-figure-arrow-proofread) / [arrow-proportion](sand-workflow:paper-figure-arrow-proportion)。
4. **密图面板禁大块死白（`whitespace_ok`）。** 密图面板内部，ORIG 有模块、标签、热图或连线的区域不得留大块空白。内容包围盒对照 ORIG 占位。面板之间的外边距和 gutter 可以留；面板内部能再塞进一个模块的空洞 = FAIL。空壳细节同时过 [panel-block-detail](sand-workflow:paper-figure-panel-block-detail)。

## 门禁
`qa/<fig>_nn_heatmap_layout.json`：`nn_schematic_ok`, `heatmap_grade_ok`, `arrow_referent_ok`, `whitespace_ok`, `failing_ids[]`, `pass`。
任一项 false → 不得宣称 PASS，不得上传 Drive。散文「ORIG 级」不能代替这四个字段。

## 反馈
`user_feedback_*/t40u_nn_heatmap_arrow_whitespace/` → 本技能 + botdraw。
