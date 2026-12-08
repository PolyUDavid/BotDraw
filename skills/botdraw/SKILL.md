---
name: botdraw
description: >-
  PRIMARY BotDraw entry. Quality-first (t27u); t12–t40 craft locks incl.
  arrow-proofread 校审, panel-block-detail, nn-heatmap-layout; Runtime botdraw once.
---
# botdraw — 主入口

仓库：[PolyUDavid/BotDraw](https://github.com/PolyUDavid/BotDraw)

**下一台 bot：只加载本技能一次。**

## 优先级（t27u）
质量好 + 高效准确；禁随便搞与技能仪式。见 [throughput](sand-workflow:paper-figure-throughput)。

## Runtime
Skill 一次 botdraw → 量测（边+方向+板块细节+箭头长度+NN 拓扑+热图+参照+死白）→ 一次 builder → 批 gates（含 **arrow-proofread 校审** + block_detail + nn_heatmap）→ SBS。

## 锁定要点
- 边完整 + 正交弯折、端点接满（t29u）：[workflow-edges-complete](sand-workflow:paper-figure-workflow-edges-complete) · [native-ppt-arrows](sand-workflow:paper-figure-native-ppt-arrows)
- **板块内部细节（t34u）**：[panel-block-detail](sand-workflow:paper-figure-panel-block-detail) — 每个 section/branch 按 ORIG 画内部模块，禁止空壳或只精画一支
- **箭头校审（t32u/t34u）**：[arrow-proofread](sand-workflow:paper-figure-arrow-proofread) — 方向、轴朝外、不压字、真元素、头够大、**长度跨空隙**（禁无故超短 stub）
- **NN / 热图 / 参照 / 死白（t40u）**：[paper-figure-nn-heatmap-layout](sand-workflow:paper-figure-nn-heatmap-layout) — 网络全拓扑禁空壳；热图 Cycles 级或同等；标注箭头尖扎 ORIG 同一物理参照且比例对齐；密图面板禁大块死白。门禁 `nn_schematic_ok` · `heatmap_grade_ok` · `arrow_referent_ok` · `whitespace_ok`
- 轴朝外：[layout-gates](sand-workflow:paper-figure-layout-gates)
- A2D：[a2d-gold-refine](sand-workflow:paper-figure-a2d-gold-refine) + `gold_bars/owner_a2d_t24u/`
- t12–t19：MSO / OCR / textbox / chart labels / containment

## Catalog
quality-merge · throughput · workflow-edges · native-ppt-arrows · arrow-proofread · arrow-proportion · panel-block-detail · nn-heatmap-layout · layout-gates · a2d-gold-refine · containment · textbox-adapt · chart-label-boxes · ocr-proportion · mso-fidelity · illustrator-layer-trace · scene-ui · …（Runtime 不逐条加载）
