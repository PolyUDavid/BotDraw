---
name: paper-figure-native-ppt-arrows
description: >-
  Use when paper-figure connectors must be real PowerPoint arrows (a:ln +
  headEnd/tailEnd on line/connector shapes) — ban triangle shape + separate line
  fakes; pick correct dash and arrow type; keep heads clear (Daniel t19u). Merge
  into botdraw; supersedes triangle+line composites for MSO delivery.
---
# Native PowerPoint arrows / connectors (Daniel t19u)

**Hard rule:** 有向边必须用 **PPT 原生线+箭头**，不要「一条线 + 一个三角形 shape」拼接。

Load with [botdraw](sand-workflow:botdraw), [paper-figure-arrow-proportion](sand-workflow:paper-figure-arrow-proportion), [paper-figure-mso-pptx-fidelity](sand-workflow:paper-figure-mso-pptx-fidelity).

## Allowed OOXML（完整元素）
1. **直线 / 肘形连接线：** `p:cxnSp`（优先，可粘附形状）或带 `a:ln` 的 `p:sp` line。
2. **线型：** `a:ln` 上设置 `w`（EMUs）；虚线用 `a:prstDash`（如 `solid` / `dash` / `sysDash` / `lgDash`）匹配 ORIG。
3. **箭头：** 同一 `a:ln` 上的 `a:headEnd` / `a:tailEnd`，`type` ∈ `triangle` | `stealth` | `diamond` | `oval` | `arrow`（按 ORIG 选；学术流图常用 `triangle` 或 `stealth`），`w`/`len` ∈ `sm`|`med`|`lg` 且与线宽成比例（目标清晰可见，禁 hairline + 巨头）。
4. **颜色：** `a:solidFill` 跟 ORIG 边色（黑/橙/蓝/紫）。

## 禁止
1. 独立三角/楔形 `p:sp` + 无 headEnd 的细线「拼箭头」
2. 只画线段无 `headEnd`/`tailEnd`（有向边）
3. 用文本 `→` 或 emoji 冒充箭头
4. 箭头方向与 ORIG 相反

## 清晰度
- 线宽导出后肉眼可见（约 ≥1.5–2.0 pt 量级，按 slide 比例换算 EMU）
- 箭头头部在 SBS 上可辨，不与框边糊在一起；落点 indents 到目标框边内侧
- 分解头汇聚线、Inside 芯片间、Cross-Gating 进出边全部原生箭头

## 与旧 poly shaft+head
[paper-figure-arrow-proportion](sand-workflow:paper-figure-arrow-proportion) 的 poly 小尾巴方案仅作 LO 预览兜底。**对主人交付的 A-PPT（MSO）以本技能原生 `headEnd` 为准。** 若必须双写，Choice 结构仍只保留一条逻辑边，禁止三角 shape 残留。

## Artifacts
`qa/<fig>_native_arrow_gate.json`：
- `all_directed_use_headEnd`: true
- `no_triangle_shape_arrows`: true
- `dash_matches_orig`
- `direction_match_orig`
- `clarity_pass`（目视）

缺省或 false → FAIL。

## Drawer checklist
每条有向边记录 `{id, shape: cxnSp|line, dash, headEnd.type, headEnd.len, w_emu, from, to}` → `diag/<fig>_ppt_arrows.json`。
