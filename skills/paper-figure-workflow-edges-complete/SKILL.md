---
name: paper-figure-workflow-edges-complete
description: >-
  Use when paper-figure redraw is missing arrows/edges (t23u) or uses ugly
  diagonals / floating stubs (t29u). Measure ORIG edges+routes once; native PPT
  ortho connectors in one pass. Locked into botdraw.
---
# paper-figure-workflow-edges-complete（Daniel t23u · t29u）

**失败类：** 文字不叠了，但 **箭头/连线/分叉不完整**；或箭头在但 **乱斜、过短、接不到块**（相对 ORIG 不美观）。

## 硬合同
1. **边清单先于绘制。** `diag/<fig>_workflow_edges.json`：每条边 `id, from, to, kind, head|tail, panel, route (ortho|diag)`。禁止凭印象少画。
2. **量完就画。** Runtime 只加载 [botdraw](sand-workflow:botdraw) 一次；边清单 → 一次 builder 用 [native-ppt-arrows](sand-workflow:paper-figure-native-ppt-arrows) 全部落成。
3. **走线（t29u）。** 对照 ORIG：**优先 L/Z/bus 正交弯折**；尽量少斜线；端点必须贴到目标边（禁悬空短箭）。
4. **完整性门禁。** `qa/<fig>_workflow_edges_gate.json`：关键边缺一 FAIL；另查 floating stubs。
5. **清晰度。** 线宽/虚线对照 ORIG；原生 `headEnd`；禁三角拼线。
6. **与文字解耦。** 文字 PASS ≠ 边完整 ≠ 走线美观。

## 自检
- Dual 内无连接 / Cross-Gating·Inverse 悬空 → FAIL
- Inverse / Cross-Gating 用斜线而 ORIG 是弯折 → FAIL（t29u）
- 箭头头尾碰不到色块边 → FAIL

## 反馈
`user_feedback_*/t29u_ortho_arrows_text/` → 本技能 + native-ppt-arrows + botdraw。
