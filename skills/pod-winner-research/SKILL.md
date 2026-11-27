---
name: pod-winner-research
description: End-to-end Print-on-Demand (POD) winning design and niche research workflow using Deviantly live ClickHouse + Qdrant datasets (t-shirts, hoodies, mugs, tumblers, ornaments, wall art, stickers).
---

# Print-on-Demand (POD) Winner Research Playbook

Follow this exact 4-step workflow when a user asks for POD product ideas, niche validation, design angles, or carrier winners.

## Step 1: Pull Live POD Ideas First
Query `GET /v1/pod-dropship/trending-ideas` with `mode: "pod"`.
- Filter by `carrier` (`t-shirt`, `hoodie`, `mug`, `tumbler`, `wall_art`, `ornament`, `sticker`, `hat`, `tote_bag`, `blanket`, `pillow`, `phone_case`) when specified.
- Filter by `state` (`emerging`, `rising`, `peaking`, `saturated`, `evergreen`) based on seller strategy:
  - Early-mover / low-competition hunt -> `state: "emerging"` or `section: "early"`.
  - Proven revenue / fast-follower -> `state: "rising"` or `section: "recommended"`.
- Keep `query` concise (1–3 concept words like `"christmas cowboy"` or `"funny cat"`). Omit `query` for broad browsing.
- **Do NOT** scan raw `/v1/videos/search` for POD product discovery unless explicitly asked for non-commerce clips.

## Step 2: Map the Niche Landscape
Query `GET /v1/pod-dropship/category-map` with `mode: "pod"` (and matching `state` or `query`).
- Identify top L1 niches and L2 sub-niches by `opportunity_score`, `saturation_pct`, and `state_breakdown`.
- Use the returned `mermaid_mindmap` when the user wants a visual niche hierarchy.

## Step 3: Stress-Test Competition & Trajectory
- Query `GET /v1/trends/saturation` (`mode: "pod"`, optional `category`/`state`/`carrier`) to compare sub-niche saturation vs opportunity score.
- Query `GET /v1/trends/{cluster_id}/trajectory` using a cluster ID (e.g. `pod:pets-animals:dogs`) to inspect 30-day momentum and acceleration.

## Step 4: Synthesize With Grounded Proof Signals
For every recommended design/product, report ONLY verified fields:
- **Title, Carrier & Niche/Sub-niche**
- **Lifecycle State & Saturation**: e.g. `emerging`, `saturation_pct: 16%` (from `creators_count: 10`, Low competition under `<35%` threshold)
- **Demand Proof**: `revenue_30d`, `sold_30d` / `sold_7d`, `views_7d`, `buy_intent_pct` (`itb_count / comments_fetched`), and `proof_signals`
- **Buyer Voice**: Quote actual `buyer_comments` when present
- **Direct Links**: `product_url`, `video_url`, and `product_image_url` (never invent Etsy/Amazon/eBay URLs)
