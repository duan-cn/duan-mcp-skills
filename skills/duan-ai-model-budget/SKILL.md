---
name: duan-ai-model-budget
description: Recommend AI video generation models, hybrid multi-model cost-saving splits, and director-grade storyboard prompts for 60-100 episode AI short dramas using live duan.cn benchmark data.
---

# duan-ai-model-budget

Use this skill when the user wants to choose AI video models (Kling / Wan / Vidu / Seedance / Veo / Hailuo / PixVerse / Sora), estimate a full-season AI short-drama budget, or generate vertical 9:16 storyboard prompts.

## Live Data Source

Fetch current model benchmarks, effective CNY/min (with reroll factors), and recommended hybrid combos from:

- `https://duan.cn/api/site/rankings/models?scene=overall`
- Supported `scene` values: `overall` (全能性价比), `budget` (极致省钱跑量), `anime` (漫剧二次元), `overseas` (出海写实真人), `audio` (原生音画口型).

Interactive calculator & live prompt builder for the user to tweak further:
- Calculator: `https://duan.cn/rankings/models`
- Storyboard prompt tool: `https://duan.cn/tools/ai-prompt`

## Workflow

1. **Clarify 3 parameters** (or state reasonable defaults if omitted):
   - Total episodes & duration per episode (default: 60 episodes × 90 seconds = 90 minutes).
   - Visual style & target market (国内漫剧 / 国内真人写实 / 欧美出海写实).
   - Target budget ceiling (CNY or USD).
2. **Recommend a Hybrid Split (never burn flagship budget on filler shots)**:
   - Tier S shots (20%–40%): First-3-second hooks, emotional close-ups, complex physics/dialogue → flagship model (`Kling 4.5` / `Seedance 2.6` / `Wan 3.0`).
   - Tier B shots (50%–70%): Routine dialogue, medium shots, transitions → cost-efficient model (`Vidu Q4` / `Veo 3.1 Fast` / `Hailuo 2.5`).
   - Tier C shots (5%–10%): High-res keyframe + Ken Burns pan/zoom for establishing atmosphere shots.
3. **Output a clear budget table**:
   - Effective CNY/min per model (explicitly including reroll factor, e.g. 1.7x–2.0x).
   - Video generation compute cost + script/keyframe image cost + TTS/SFX cost + total & per-episode cost.
   - Savings percentage vs. single flagship model.
4. **Provide 1–2 ready-to-paste bilingual 9:16 storyboard prompts** (Camera + Lighting + Subject Lock + Motion + Audio cue) tailored to the chosen model.
