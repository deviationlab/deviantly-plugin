---
name: dropship-trend-radar
description: End-to-end TikTok Shop Dropshipping winner discovery, saturation audit, viral video hook analysis, and creator intelligence playbook using Deviantly live datasets.
---

# Dropship & TikTok Shop Trend Radar Playbook

Use this workflow for TikTok Shop dropshipping product validation, breakout product detection, viral video hook analysis, and affiliate creator vetting.

## Step 1: Discover Winning Dropship Products
Query `GET /v1/pod-dropship/trending-ideas` with `mode: "dropship"`.
- Combine with `state` (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`), `category`, or concise `query`.
- Prioritize high `opportunity_score`, strong `demand_ratio` (`units_7d / creators_count`), low `saturation_pct` (`< 35%` Low, `35%–64%` Medium, `≥ 65%` High), and positive `growth_pct`.

## Step 2: Check Real-Time Breakout Spikes & Category Saturation
- Call `GET /v1/trends/spikes` (`window_hours`: 6–72) to catch sudden multi-creator product breakouts.
- Call `GET /v1/trends/saturation` (`mode: "dropship"`) and `GET /v1/pod-dropship/category-map` (`mode: "dropship"`) to verify whether a category is still `emerging`/`rising` or already `saturated`.
- Call `GET /v1/trends/dropship:{product_id}/trajectory` to inspect a product's 30-day sales/view curve.

## Step 3: Deep-Dive Viral Videos & Hooks
- Call `GET /v1/videos/trending` (`is_seller: "true"`, `location: "US"`) or `GET /v1/videos/search` (`query`) for creative hook research.
- Every video result includes `video_id` (UUID) and `url`. Pass either `video_id` or the TikTok post ID to:
  - `GET /v1/videos/{id}/insights` for detailed engagement metrics and audience demographics.
  - `GET /v1/videos/{id}/similar` for visually/semantically similar winning creatives.

## Step 4: Vet Affiliate Creators
- Call `GET /v1/authors/{author_id}/insights` (passing creator username without `@`) to verify follower base, average views, engagement rate, and top converting clips.

## Output Standard
- Lead with a clear **Go / Differentiate / Avoid** verdict backed by exact `units_7d`, `revenue_7d` / `revenue_30d`, `growth_pct`, `creators_count`, `saturation_pct`, and `state`.
- Never extrapolate or fabricate revenue/conversion rates when fields are `null`.
