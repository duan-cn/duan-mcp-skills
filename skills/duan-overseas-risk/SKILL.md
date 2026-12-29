---
name: duan-overseas-risk
description: Audit overseas short-drama genre opportunities and payment chargeback compliance (Visa VAMP 1.5% / Mastercard ECM) using live duan.cn radar data and risk rules.
---

# duan-overseas-risk

Use this skill when the user asks about overseas micro-drama genre selection, target market strategy (US / Europe / Japan / LatAm / SEA), or credit-card / W2A chargeback risk auditing under Visa VAMP & Mastercard ECM.

## Live Data Sources

- Overseas genre & 5-region opportunity radar: `https://duan.cn/api/site/rankings/overseas-radar`
- Interactive Visa VAMP / Mastercard ECM calculator: `https://duan.cn/tools/chargeback`
- Live 46-country overseas short-drama App rankings: `https://duan.cn/rankings`

## Audit Workflow

### A. Genre & Market Selection
1. Pull live `quadrants` (`blueOcean`, `steadyCore`, `redOcean`, `prohibited`) and `markets` from `overseas-radar`.
2. Highlight high-potential / low-crowding niches (e.g., silver romance, suspense revenge, AI fantasy/anime, small-language remakes) and explicitly warn against prohibited/platform-redline themes.
3. Pair every recommendation with target region CPM, monetization model (IAP vs. IAA / hybrid), and concrete localization adjustments.

### B. Visa VAMP & Mastercard ECM Chargeback Check
When the user supplies monthly transaction volume, dispute (TC15) count, and fraud (TC40) count:
1. Compute the combined VAMP ratio carefully: `(TC40 + TC15) / total_visa_transactions`.
2. Compare against key operational thresholds:
   - `< 0.9%`: Safe buffer zone.
   - `0.9% – 1.49%`: Early warning — check auto-renewal copy, billing descriptor clarity, and one-click cancel/refund SOP.
   - `>= 1.5%` (with >= 1,500 combined monthly events): Visa VAMP Excessive redline — immediate risk of per-dispute fines and acquirer reserve/termination.
3. Output a prioritized 48-hour mitigation checklist (pre-dispute RDR/Ethoca alerts, billing descriptor matching brand/App name, proactive refund for high-risk orders, 3DS2 friction balance) and link `https://duan.cn/tools/chargeback` for interactive scenario simulation.
