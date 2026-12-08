# gold_bars — BotDraw visual calibration (Kevin t53u)

Prose like "精致 / ORIG-grade" is **not** a stable gate. Use this crop library.

Each archetype:
- `orig.png` — ORIG pixel crop (source of truth)
- `pass_example.png` — last passing replica crop (ORIG placeholder until freeze)
- `checklist.md` — min layers / strokes / bans

## Archetypes
| id | purpose |
|----|---------|
| `brain_layered` | Fig01/Fig03 brain fineness |
| `gear_layered` | Fig03 gear mass |
| `axis_arrows_outward` | Fig09 axis tips outward |
| `type_title_body_caption` | type ladder (with PPT ruler) |
| `asset_icons_row` | t126 Kevin ORIG asset cards (orig.png + checklist.md; pass_example not frozen) |
| `owner_a2d_t24u` | t24u owner A-scheme 2D gold (pptx + prev + fbg_ref_crops + meta). Skill `paper-figure-a2d-gold-refine`. |
| `fig01_nn_heatmap_arrow_whitespace_t40u` | Daniel t40u Fig01 PASS checklist only (NN topology, Cycles-grade heatmap, callout referent, dense-panel whitespace). No owner screenshots. Skill `paper-figure-nn-heatmap-layout`. |

See skill `paper-figure-gold-bar-calibration`.

## 跨 bot（t54u）
本目录是「精致度」的可执行标准。新 bot 最小包必须包含 `gold_bars/`；缺目录则 scene-ui / 大脑精致度不可宣称 PASS。
