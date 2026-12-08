---
name: paper-figure-native-ppt-arrows
description: >-
  Use when paper-figure connectors must be real PowerPoint arrows (a:ln +
  headEnd/tailEnd, ban triangle+line). Prefer ORIG-style orthogonal/elbow
  routes; ends must touch targets (t29u). Pair with workflow-edges-complete.
---
# paper-figure-native-ppt-arrows（t19u · t23u · t29u）

## 形态
只用 `cxnSp` / 连接线：`a:ln` + `headEnd`/`tailEnd` + 需要时 `prstDash`。**禁止** 三角形 shape + 线段假箭头。

## 走线（t29u · Daniel）
- **优先正交弯折**（L / Z / bus-merge）：水平+竖直段，圆角折，跟 ORIG 一样美观。
- **尽量少斜线**；仅当 ORIG 本身是短斜/放射且无法正交时才保留斜线，并记入 `workflow_edges.json`。
- **端点必须接到目标**：箭头头/尾贴到形状边；禁止悬空短箭、接不到块的 stub。
- 折线用 PPT 连接线折点 / 肘形（或等价多段 cxn），外观学金标小三角头，实现仍原生 headEnd。

## 与完整性
本技能管「怎么画箭头」。是否漏边见 [paper-figure-workflow-edges-complete](sand-workflow:paper-figure-workflow-edges-complete)：先 `workflow_edges.json`（含 route=ortho|diag + touch 检查），再一次落盘全部 native 箭头。

## 门禁
`qa/<fig>_native_arrow_gate.json`：无 fake triangle；有向边均有 headEnd；`orthogonal_preferred` / `no_floating_stubs`；另跑 workflow_edges_gate。视觉 SBS 不过不算 PASS。
