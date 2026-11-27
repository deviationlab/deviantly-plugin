---
name: deviantly-code-mode
description: How to use Deviantly MCP in Cloudflare-style Code Mode (search + execute + docs + whoami) to discover endpoints and chain multi-step POD, Dropship, and TikTok research in a single round-trip.
---

# Deviantly Code Mode Playbook

Deviantly MCP follows the **Cloudflare Code Mode** pattern: instead of burning thousands of context tokens on dozens of rigid tools, you have 5 lean tools:

1. **`search({ code })`** — Run a JavaScript async arrow function against the full OpenAPI `spec` (`spec.paths`) to inspect endpoints, parameters, credit costs, and response shapes.
2. **`execute({ code })`** — Run a JavaScript async arrow function with the built-in `deviantly.request({ method, path, query, body })` client to chain multiple API calls, filter/sort/join in memory, and return only the compact result you need.
3. **`docs({ query })`** — Search Deviantly metric formulas (`saturation_pct`, `buy_intent_pct`, `opportunity_score`, `state`) and playbooks.
4. **`whoami({})`** — Inspect authentication status, credit balance, active MCP mode, and rate-limit headroom.
5. **`submit_feedback({ type, impact, message, ... })`** — Report a broken endpoint, unexpected metric, or friction.

## Step 1: Discover Endpoints via `search`
```js
async () => {
  const out = [];
  for (const [path, methods] of Object.entries(spec.paths)) {
    for (const [method, op] of Object.entries(methods)) {
      out.push({
        method: method.toUpperCase(),
        path,
        operationId: op.operationId,
        summary: op.summary,
        creditCost: op['x-credit-cost'],
        params: (op.parameters || []).map(p => p.name),
      });
    }
  }
  return out;
}
```

## Step 2: Chain Multi-Step Queries via `execute`
Keep sub-calls targeted (max 8 `deviantly.request()` calls per `execute` run) and return only the fields you need:

```js
async () => {
  const [ideas, map] = await Promise.all([
    deviantly.request({
      method: 'GET',
      path: '/v1/pod-dropship/trending-ideas',
      query: { mode: 'pod', state: 'emerging', carrier: 't-shirt', limit: 10 },
    }),
    deviantly.request({
      method: 'GET',
      path: '/v1/pod-dropship/category-map',
      query: { mode: 'pod', state: 'emerging', limit: 6 },
    }),
  ]);

  return {
    top_categories: map.categories.map(c => ({
      name: c.name,
      opportunity_score: c.opportunity_score,
      saturation_pct: c.saturation_pct,
      emerging_count: c.state_breakdown.emerging,
    })),
    winners: (ideas.ideas || []).slice(0, 5).map(i => ({
      id: i.id,
      title: i.title,
      carrier: i.carrier,
      state: i.state,
      saturation_pct: i.saturation_pct,
      creators_count: i.creators_count,
      buy_intent_pct: i.buy_intent_pct,
      revenue_30d: i.revenue_30d,
      sold_30d: i.sold_30d,
      opportunity_score: i.opportunity_score,
      product_url: i.product_url,
    })),
  };
}
```

## Guardrails
- Always use `deviantly.request(...)` (no external network calls exist in the sandbox).
- Never return giant raw payloads; project/slice arrays in JS inside `execute` to stay well under the ~6,000-token truncation limit.
- Load `skill://deviantly-metrics/SKILL.md` (or call `docs({ query: "saturation" })`) before explaining how any metric is computed.
