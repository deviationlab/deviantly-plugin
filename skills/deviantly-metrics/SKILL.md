---
name: deviantly-metrics
description: Authoritative Deviantly metric formulas, calculation scales, and interpretation thresholds for saturation_pct, buy_intent_pct, opportunity_score, early_score, demand_ratio, growth_pct, engagement_rate_pct, and lifecycle states. Load before interpreting or explaining any Deviantly numbers.
---

# Deviantly Authoritative Metric Definitions & Grounding Rules

Never guess, invent, or confess ignorance about how a Deviantly metric is computed. Every metric returned by Deviantly tools follows these exact deterministic formulas from live ClickHouse & TikTok Shop datasets.

## 1. Creator Saturation (`saturation_pct`, 0–100%)
- **Formula:** Logarithmic scale over unique promoting creators:
  `saturation_pct = clamp(0, 100, round(25 * log10(1 + creators_count) - 10))`
- **Reference Anchors:**
  - `0–2 creators` -> `0%–2%`
  - `10 creators` -> `16%`
  - `22 creators` -> `24%`
  - `100 creators` -> `40%`
  - `1,000 creators` -> `65%`
  - `2,400+ creators` -> `75%+` (hard Saturated threshold)
  - `10,000 creators` -> `90%`
- **Interpretation Thresholds:**
  - `< 35%` (**Low Competition**): Few creators promoting this item/sub-niche; strong room for new sellers and fresh creative angles.
  - `35% – 64%` (**Medium Competition**): Active creator adoption; differentiation (hook, design angle, pricing, or bundle) matters.
  - `≥ 65%` (**High Competition / Crowded**): Heavy creator crowding; expect tighter margins and ad/content competition. At `≥ 75%`, products are classified as `saturated`.

## 2. Buyer Intent (`buy_intent_pct`, 0–100%)
- **Formula:** Share of fetched TikTok video comments exhibiting Intent-to-Buy (ITB) signals (e.g. "where to buy", "link?", "just ordered", "need this"):
  `buy_intent_pct = min(100, round(max(itb_ratio, itb_count / comments_fetched) * 100))`
- Returns `null` when `comments_fetched = 0`.
- **Interpretation:**
  - `≥ 15%` (with `comments_fetched ≥ 5`): High organic purchase intent.
  - `5% – 14%`: Moderate commercial interest.
  - `< 5%`: Mostly entertainment/passive engagement; verify sales proof (`sold_7d`, `sold_30d`, `revenue_30d`) before entering.

## 3. Opportunity Score (`opportunity_score`, 1–99) & Early Score (`early_score`, 1–99)
- **POD Recommended Score (1–99):** Weighted log-normalized composite of 7-day decayed view momentum (26 pts), 7-day growth velocity (18 pts), active 7d videos (11 pts), weighted sales proof `sold_7d*4 + sold_30d + sold_count*0.3` (11 pts), 7d engagement rate (8 pts), buyer-intent bonus (up to 22 pts), and multi-shop validation bonus (up to 4 pts).
- **POD Get-in-Early Score (`early_score`, 1–99):** Emphasizes 3-day momentum (26 pts), 3-day growth (21 pts), low creator/shop crowding `1 / (1 + 0.15*(creators-1) + 0.02*(shops-1))` (16 pts), launch freshness `exp(-age_days / 21)` (10 pts), 3d engagement (5 pts), and buyer-intent bonus (up to 22 pts).
- **Dropship Opportunity Score (5–99):** Log-scaled 7d unit volume (up to 35 pts) + growth velocity (up to 30 pts) + launch freshness (up to 20 pts) + low-creator bonus (up to 15 pts) minus crowding penalty (up to -22 pts).

## 4. Lifecycle States (`state`)
- **`emerging`**: Newly launched (`≤ 21d` POD / `≤ 30d` Dropship) with low creator count (`< 15`) and verified early traction (views, growth, or POD score). Best early-entry window.
- **`rising`**: Positive sales/view acceleration (`growth_pct ≥ 15%–20%`) or growing early cohort with room left before crowding.
- **`peaking`**: High current volume (`views ≥ 100K` or `units_7d ≥ 500` or `sold_count ≥ 500`) near peak demand; viable with strong creative differentiation.
- **`saturated`**: High creator crowding (`creators_count ≥ 35` or `saturation_pct ≥ 70%–75%`) or negative velocity (`growth_pct ≤ -15%`).
- **`evergreen`**: Mature (`≥ 120d` POD / `≥ 180d` Dropship) with steady ongoing demand and without sharp decay.

## 5. Supporting Metrics
- **`demand_ratio`**: `units_7d / creators_count` (units sold per promoting creator). Higher = stronger demand per competitor.
- **`growth_pct`**: Period-over-period change comparing recent 7d (or 3d) velocity against the prior window baseline.
- **`engagement_rate_pct`**: `((likes + comments + shares) / views) * 100` for raw videos, or `(likes + 3*comments) / views_7d * 100` for POD 7d weighted engagement. Always pair with view count so tiny-view clips (e.g. `< 500` views) are not misread as breakout hits.

## 6. Strict Grounding Rules
1. Only cite numbers, product titles, URLs, and image links returned directly by Deviantly tools.
2. When a field is `null` or missing, state clearly that data is unavailable rather than estimating or fabricating it.
3. Always state the metric's time window (`3d`, `7d`, `30d`, or lifetime) alongside the value.
