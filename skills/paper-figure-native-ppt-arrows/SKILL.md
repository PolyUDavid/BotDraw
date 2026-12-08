---
name: paper-figure-native-ppt-arrows
description: >-
  Use when paper-figure connectors must be real PowerPoint arrows (a:ln +
  headEnd/tailEnd, ban triangle+line). Pair with workflow-edges-complete (t23u):
  every ORIG edge drawn once after measure.
---
# paper-figure-native-ppt-arrows（t19u · 配合 t23u）

## 形态
只用 `cxnSp` / 连接线：`a:ln` + `headEnd`/`tailEnd` + 需要时 `prstDash`。**禁止** 三角形 shape + 线段假箭头。

## 与完整性
本技能管「怎么画箭头」。是否漏边见 [paper-figure-workflow-edges-complete](sand-workflow:paper-figure-workflow-edges-complete)：先 `workflow_edges.json`，再一次落盘全部 native 箭头。

## 门禁
`qa/<fig>_native_arrow_gate.json`：无 fake triangle；有向边均有 headEnd。另跑 workflow_edges_gate。
