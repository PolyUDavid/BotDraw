---
name: paper-figure-throughput
description: >-
  Use when paper-figure redraw is too slow, thrashing skill loads, or
  micro-patching one figure for hours. Enforces measure-once → one-pass build →
  gate → SBS; target ~6–10 A-PPT/hour after template lock. Locked into botdraw
  (Daniel t22u).
---
# paper-figure-throughput（Daniel t22u · 又快又好）

**问题：** 技能目录变成「运行时逐条 Skill 加载」+ 同失败类微移循环 → 单图 900+ tool calls，吞吐从 ~10 图/时掉到几小时 1 图。

## 硬合同
1. **Runtime 只加载一次** [botdraw](sand-workflow:botdraw)（内含本技能要点）。禁止为同一图反复 `Skill` 拉 20+ 个兄弟技能；需要细则时 **Read 已缓存正文** 或跑 `tools/*_gate.py`，不要再走一遍加载表。
2. **Measure-once → Build-once → Gate → SBS。** 每图最多 **2** 次全量 rebuild。第 3 次同失败类 → `STOP_SAME_CLASS`，整 panel/整图按 gold_bar **干净重画**，禁止 nudge 循环。
3. **门禁脚本批跑，不人肉逐条。** 一次 shell：`ocr_font_overlap` + `layout_type_shape` + containment/arrows JSON；绿灯后立刻导 LO 预览 + SBS，交给 parent 目视。
4. **吞吐目标（A-PPT，模板已锁后）：** ≥6 图/时；理想 ~10 图/时。SI 简单图可并行 2–3 路 builder。B/Blender 另计，不堵 A 流水线。
5. **禁止：** 为过一个 gate 重 OCR 整图；为改一个 chip 重写整 slide 又再读全部 skills；把门禁绿当成终稿（仍要 parent SBS）。

## 与质量栈关系
质量 skills（t12–t19）是 **验收标准**，不是 **逐步仪式**。标准写进 builder/`diag/*.json`；运行时对照标准画，不「每标准一次 Skill」。

## 自检
- 单图 tool calls >150 且仍无 SBS → 已违规，停下来整图重画。
- 同一 Inside/Dual 失败 >2 次微修 → STOP_SAME_CLASS。
