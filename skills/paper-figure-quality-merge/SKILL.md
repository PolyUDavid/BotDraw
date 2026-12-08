---
name: paper-figure-quality-merge
description: >-
  Use when redrawing paper/SI figures as editable A-PPT and B+Blender. Locked
  stack mirrors botdraw including t12–t19 plus throughput t22u. Load before
  drawing or claiming PASS — Runtime: botdraw once only.
---
# Paper figure quality merge

**入口：** [botdraw](sand-workflow:botdraw)（含 [paper-figure-throughput](sand-workflow:paper-figure-throughput)）。
**终栏：** [paper-figure-indistinguishable-gate](sand-workflow:paper-figure-indistinguishable-gate)。

## Runtime
只加载 botdraw 一次。t12–t19 是验收标准，不是逐条 Skill 仪式。

## 必含标准
mso-pptx-fidelity · ocr-proportion-layout · textbox-adapt · chart-label-boxes · box-containment · native-ppt-arrows · **throughput**

## 状态轴
measurement / source_review / visual_review / owner_acceptance / native_application_review / delivery_integrity。
未开 PPT → NOT_PERFORMED。arrow/containment 失败不得 Drive。
