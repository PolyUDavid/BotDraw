---
name: paper-figure-arrow-proofread
description: >-
  Use before claiming paper-figure A-PPT arrow PASS (Daniel t32u/t34u 校审): audit
  EVERY connector vs ORIG for direction, axis outward tips, text clearance,
  native cxnSp+headEnd, head size, AND length not stub-short. Locked into botdraw.
---
# paper-figure-arrow-proofread（校审 · Daniel t32u · t34u）

交付前对**每一条**箭头/轴尖做校审。文字 PASS ≠ 箭头 PASS。

## 必查清单
1. **方向对齐 ORIG** — 对 `diag/<fig>_workflow_edges.json` 每条边核对 `from→to` 与 ORIG 流向；反了 = FAIL。RWKV 链、FiLM ×/+、Cross-Gating、Inverse、heads-bus 全部点名核对。
2. **坐标轴朝外（t53u）** — Y 顶尖朝上、X 右尖朝右；禁朝原点/朝里。优先 filled poly tip（`ax_y_head`/`ax_x_head`）；见 [layout-gates](sand-workflow:paper-figure-layout-gates) `axis_arrows_outward_pass`。
3. **不压文字** — 线/箭头头不得穿过标签、公式、chip 字；z-order 与改道（弯折绕开）优先于缩小字。
4. **真箭头元素** — 仅 `cxnSp`/`a:ln` + `headEnd`/`tailEnd`（或轴用 poly tip）。禁三角 shape+线；禁只有线没有 tip 的「假有向」。
5. **头够大看得清** — 相对线宽与 ORIG 比例放大；hairline 小三角、LO 预览几乎看不见 = FAIL。配合 [arrow-proportion](sand-workflow:paper-figure-arrow-proportion)。
6. **正交+接满** — 见 [native-ppt-arrows](sand-workflow:paper-figure-native-ppt-arrows)（t29u）。
7. **长度合理（t34u）** — 非无故超短；跨距贴 ORIG；跨面板 / 跨虚线框必须拉满。`arrow_length_ok`。配合 [arrow-proportion](sand-workflow:paper-figure-arrow-proportion)。

## 产物
`qa/<fig>_arrow_proofread.json`：`direction_match_orig`, `axis_arrows_outward_pass`, `no_arrow_text_overlap`, `native_elements`, `head_visible_pass`, `arrow_length_ok`, `n_audited`, `failing_ids[]`。
任一项 false → 整图箭头 FAIL，不得上传 Drive。

## 反馈归档
`user_feedback_*/t32u_arrow_direction_size_axes/` → 更新本技能与 botdraw。
`user_feedback_*/t34u_block_detail_arrow_len/` → 长度项更新本技能；板块细节更新 [panel-block-detail](sand-workflow:paper-figure-panel-block-detail)。
