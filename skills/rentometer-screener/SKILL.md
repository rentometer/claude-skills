---
name: rentometer-screener
description: Find US areas (metros / cities / counties / ZIPs) whose metrics ALL fall within target ranges — a multi-constraint screener over first-party rent stats AND government facts. Unlike /rentometer-rankings (sort by one metric), this filters by several at once, e.g. "cities with median rent $1,200–$1,800, median household income $75k–$125k, and effective property tax rate below 0.75%". Costs 1 quickview credit per call. Use when the user describes a *profile* of areas to find ("where should I look for X kind of market") rather than facts about one named place.
---

# Rentometer Area Screener

Returns the areas of one type that satisfy **every** metric constraint you give —
the "find me places that match this whole profile" query. One call replaces
enumerating candidate areas and checking each by hand.

This is the multi-filter complement to `/rentometer-rankings` (which sorts by a
single metric). Metrics cover **government facts** (ACS, HUD, BLS, Census),
**school-district facts** (NCES enrollment, student/teacher ratio, per-pupil
spending — at `area_type=school_district`), plus **first-party rent stats**
(`rent.median`, `rent.median_2br`, `rent.samples`, …) where the account has the
rent-metrics entitlement — so the full profile query
("rent $1,200–$1,800 AND income $75k+ AND tax rate < 0.75%") works in one call.
At `area_type=school_district`, school, ACS, and rent metrics cross-filter
together ("well-funded schools AND affordable rent").

## Auth

```bash
RENTOMETER_API_KEY="${RENTOMETER_API_KEY:-$(cat ~/.config/rentometer/api_key 2>/dev/null || true)}"
```

If still empty, tell the user to run `/rentometer-login`.

## Step 1 — pick metrics (and confirm entitlement)

Each constraint is a metric key + a `min` and/or `max`. If you don't already know
the keys, list the catalog (free): `/rentometer-metrics`. Only use metrics whose
`entitled` is `true` and that are published for your chosen `area_type` (check the
metric's `area_types`). Ranking/screening on an un-entitled metric returns `403`;
an unpublished area_type returns `422`.

## Step 2 — make the call

`filters` is a **JSON array**, each entry `{"metric": "<key>", "min": <num?>, "max": <num?>}`
(at least one of min/max per filter, max 6 filters):

POST the request with `filters` in a JSON body (preferred — a JSON array in a
GET query string is rejected by some proxies/WAFs):

```bash
curl -sS -X POST "https://www.rentometer.com/api/v1/atlas/screener?tool=claude-skills" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "area_type": "city",
    "filters": [
      {"metric":"acs.median_household_income","min":75000,"max":125000},
      {"metric":"acs.effective_property_tax_rate_pct","max":0.75},
      {"metric":"acs.median_home_value","max":300000}
    ],
    "sort": "acs.median_household_income",
    "limit": 25
  }'
```

Parameters:

- `area_type` (required) — `metro` (alias `cbsa`), `city` (alias `place`),
  `county`, `zcta` (alias `zip`), `neighborhood`, `school_district`, `state`.
  Must be in every filter metric's `area_types`. `metro`/`cbsa` cover the
  **full CBSA universe** — metropolitan *and* micropolitan statistical areas;
  government fact families are often thinner for micropolitan areas, which drop
  out of the results rather than erroring. The response echoes the canonical
  token, so `area_type=cbsa` comes back as `"area_type": "metro"`.
- `filters` (required) — JSON array of `{metric, min?, max?}` (1–6 entries).
- `within` (optional) — parent Atlas slug to scope to (containment); resolve a
  place name to a slug with `/rentometer-atlas-search` first. Omit for
  country-wide.
- `sort` (optional) — a metric key to order results by. Defaults to the first
  filter's metric.
- `order` (optional) — `asc`/`desc`. Defaults to the sort metric's natural
  direction.
- `limit` (1–100, default 25), `offset` (paging).

## Response shape (annotated)

```jsonc
{
  "area_type": "place",
  "within": null,
  "filters": [
    { "metric": "acs.median_household_income", "label": "Median household income", "unit": "usd", "min": 75000, "max": 125000 },
    { "metric": "acs.effective_property_tax_rate_pct", "label": "Effective property tax rate", "unit": "percent", "min": null, "max": 0.75 }
  ],
  "sort": { "metric": "acs.median_household_income", "order": "desc" },
  "total_matches": 38,                 // how many areas matched ALL constraints
  "results": [
    {
      "rank": 1,
      "slug": "...",
      "display_name": "...",
      "area_type": "place",
      "type": "City",
      "values": {                      // the matched value of each filter metric
        "acs.median_household_income": 118400.0,
        "acs.effective_property_tax_rate_pct": 0.61
      },
      "context": { "record_density": 12.0 }
    }
  ],
  "credits_remaining": 410,
  "credits_charged": 1,
  "generated_at": "2026-06-11T15:00:00Z"
}
```

- Each result's `values` shows **why it qualified** — format using each filter's
  `unit` (`usd` → `$118,400`, `percent` → `0.61%`, `count` → `1,234`).
- Each result's `slug` is the drill-down: pull the full bundle for any match with
  `/rentometer-atlas-facts`.

## Present to the user

Lead with what was screened and the count ("38 cities match all 3 criteria"). Show
a table: **area · the matched metric values** (formatted per unit). If `within` was
set, name the parent area. Offer to drill into any row via `/rentometer-atlas-facts`,
or to rank the matches by a different metric via `/rentometer-rankings`.

## Errors

- `400` → bad/empty `filters`, unknown `metric`, missing/unknown `area_type`, or a
  filter with neither min nor max.
- `401` → API key issue; run `/rentometer-login`.
- `402` → out of quickview credits; refill at https://www.rentometer.com/rentometer-api/settings.
- `403` → your account isn't entitled to a filter (or sort) metric. Don't retry.
- `404` → the `within` slug doesn't exist. Re-resolve via `/rentometer-atlas-search`.
- `422` → a metric isn't published for that `area_type` (e.g. building permits at
  ZIP level). Pick an `area_type` from the metric's `area_types`.

## When to use this vs other skills

| Want | Use |
|---|---|
| Areas matching a multi-metric *profile* ("find places where…") | `/rentometer-screener` (this skill) |
| A leaderboard by one metric ("top N by X") | `/rentometer-rankings` |
| The list of metric keys + your entitlements | `/rentometer-metrics` |
| Everything about one named area | `/rentometer-atlas-facts` |
| Turn a place name into a slug | `/rentometer-atlas-search` |
