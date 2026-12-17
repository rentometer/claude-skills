---
name: rentometer-summary
description: Get a Rentometer rent summary (mean/median/percentiles/sample size) for a rental address, a lat/lng point, or a bounded Atlas area (slug) using the official Rentometer API. Costs 1 quickview credit per call; an identical repeat within 24 hours is free. Use when the user asks for "rent comps", "what rent could this property get", "rent stats for [address]", "rent stats for [neighborhood/ZIP/city]", or wants market rent for a specific bed/bath/property type.
---

# Rentometer Rent Summary

Call the Rentometer `/api/v1/summary` endpoint to get rent statistics. Supports three input modes:

1. **Address** — geocoded street address
2. **Latitude + Longitude** — point search
3. **Slug** — bounded Atlas area (whole metro / city / ZIP / neighborhood / school district)

## What you need from the user

Pass **exactly one of**:

- `address` (full street, including city + state)
- `latitude` + `longitude`
- `slug` (Atlas slug — get from `/rentometer-atlas-search`)

Plus:

- `bedrooms` (integer 0–6) — **required for address / lat-lng searches.** For slug searches, omit it for whole-area, all-bedroom numbers; it's **required once you add any filter** to a slug search
- Optional filters — the same ones the rentometer.com search form has. Only send what the user asked for:
  - `baths` (`"1"` or `"1.5+"`), `building_type` (`apartment` or `house`), `look_back_days` (90–1460, default 365)
  - `min_price` / `max_price` — rent range in USD (min ≥ 250, max ≥ 500, ≤ 100000), e.g. "comps between $1,500 and $2,500"
  - `min_sqft` / `max_sqft` — square-footage range (min ≥ 250, max ≥ 500, ≤ 10000), e.g. "units around 900–1,200 sq ft"
  - `radius_miles` (0.1–10) — fixed radius instead of Smart Radius. **Address / lat-lng only**; rejected with `slug`. Only use it when the user asks for a specific radius — Smart Radius is better otherwise. If the radius holds too many comps the API falls back to Smart Radius, so report the `radius_miles` from the response, not the one you sent.

With a `slug` and no bedrooms/filters you get whole-area, all-bedroom numbers (same as the public Atlas page). Adding `bedrooms` (plus any filters) narrows to matching comps in the area; filters without `bedrooms` are a 422 — ask the user for a bed count. Filters on a **state or metro** slug return 422 — use a smaller area (county, city, ZIP, neighborhood) or drop the filters.

If the user gives a vague address ("123 Main"), ask them for city/state. Don't guess. If the user names an area ("Hyde Park", "45208", "Austin"), call `/rentometer-atlas-search` first to resolve a slug — then come back here with that slug. Or, if the user wants the comprehensive area view, prefer `/rentometer-atlas-facts` over this skill.

## Auth

Resolve the API key in this order:

```bash
RENTOMETER_API_KEY="${RENTOMETER_API_KEY:-$(cat ~/.config/rentometer/api_key 2>/dev/null || true)}"
```

If `$RENTOMETER_API_KEY` is still empty after that, tell the user to run `/rentometer-login` (don't try to walk them through it inline — that skill exists for a reason).

## Make the call

```bash
curl -sS "https://www.rentometer.com/api/v1/summary" \
  --get \
  --data-urlencode "address=$ADDRESS" \
  --data-urlencode "bedrooms=$BEDROOMS" \
  --data-urlencode "baths=$BATHS" \
  --data-urlencode "building_type=$BUILDING_TYPE" \
  --data-urlencode "look_back_days=$LOOK_BACK_DAYS" \
  --data-urlencode "min_price=$MIN_PRICE" \
  --data-urlencode "max_price=$MAX_PRICE" \
  --data-urlencode "min_sqft=$MIN_SQFT" \
  --data-urlencode "max_sqft=$MAX_SQFT" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY" \
  -H "Accept: application/json"
```

Drop any `--data-urlencode` flags for fields the user didn't supply. For lat/lng searches, swap `address` for `latitude` and `longitude`. For slug searches, swap `address` for `slug` (keep `bedrooms` and any filters the user asked for; drop `bedrooms` *and* filters for the all-bedrooms area number):

```bash
curl -sS "https://www.rentometer.com/api/v1/summary" \
  --get \
  --data-urlencode "slug=$SLUG" \
  --data-urlencode "tool=claude-skills" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY"
```

Always pass `tool=claude-skills` so Rentometer can attribute usage.

## Interpreting the response

Key fields in the JSON:
- `mean`, `median`, `min`, `max`, `std_dev` — rent in dollars
- Full percentile ladder: `percentile_5`, `percentile_10`, `percentile_20`, `percentile_25`, `percentile_50`, `percentile_75`, `percentile_80`, `percentile_90`, `percentile_95` — rent distribution
- `samples` — number of comparable listings (anything under ~10 is thin)
- `radius_miles` — search radius actually used (null on slug-bounded calls)
- `min_price`, `max_price`, `min_sqft`, `max_sqft` — the filters applied (null when not set). Mention active filters when you report the numbers — a filtered median isn't the market median
- `area` — present **only** on slug-bounded calls; an object with `slug`, `name`, `type`, `area_type` identifying which bounded geography these numbers reflect
- `atlas` — present on **point/address** searches when the account has the geo-linkage feature: an array of the bounded Atlas areas containing the searched point (broadest → narrowest), each `{slug, geoid, name, type, area_type}`. Use any returned `slug` directly with `/rentometer-atlas-facts` or `/rentometer-atlas-search` — **no separate geocode/search round-trip needed**. Absent (key omitted) when the feature is off.
- `facts` — present on **point/address** searches, free with the quickview credit: a curated bundle of Atlas facts for the property's location, each resolved from the **most local** containing area that publishes it. Keys: `effective_property_tax_rate_pct`, `median_real_estate_taxes`, `median_home_value` (ACS, limited to what makes the tax rate legible — full demographics stay behind `/rentometer-atlas-facts`), `fair_market_rent` (adds `bedrooms`), `unemployment_rate_pct` (adds `as_of`). Each entry is `{value, source_level, source_slug}` — `source_level` says which geography the number came from (ZCTA → Place → County → Metro → State), and `source_slug` feeds `/rentometer-atlas-facts` for the full catalog. Facts with no data anywhere are omitted (no nulls). Often enough context to skip a separate atlas-facts call for light investment questions (taxes, FMR spread).
- `quickview_url` — link to the full report on rentometer.com
- `match_quality`, `matched_address` — on address searches only: `exact` (Rentometer matched a building in the city/ZIP you gave) and the address Google matched. Confirm the matched address with the user when it differs from what they typed
- `credits_remaining` — quickview credits left in the user's wallet
- `credits_charged` — what this call cost: 1, or 0 with `no_charge_reason` (`repeat_lookup`: the same lookup — same location and options — already ran within the last 24 hours, so this one is free; `already_charged`: this search was paid for before). Mention a free repeat when it happens
- `links` — has `request pro report` and `nearby comps` URLs; the `token` field can be reused with `/rentometer-comps` to avoid re-geocoding

## Present results to the user

Format as a compact table. Always include:
- Median rent and sample size (the two numbers that matter most)
- A one-line read on confidence (e.g. "23 comps within 2 mi — solid sample")
- The `quickview_url` so they can see the visualization
- Credits remaining

## Errors

- `401 Invalid API Key` → key is wrong or expired; point user back to settings page
- `401 No Active Subscription` → user is not Pro; offer to explain pricing
- `402 Not enough credits` → tell user to refill at https://www.rentometer.com/rentometer-api/settings
- `404 Address not found` → ask user to provide a more specific address or lat/lng
- `422` with `error_type: "POOR_ADDRESS_MATCH"` → Rentometer could only match the address to a street or area (`match_quality: imprecise`), to part of it (`partial`), or to a place the address doesn't name (`unconfirmed`). Nothing was charged. Tell the user the `matched_address` and ask for the full street address with street number, city and ZIP; don't retry with a guess
- `422 Not enough properties for analysis in that area` → suggest widening look_back_days or loosening/removing filters (baths, building_type, price, sqft, radius)
- `422` mentioning state or metro areas → filters were sent with a state/metro slug; drop them or resolve a smaller area

## See also — surrounding-area context

The summary tells you what this *property* rents for. To see what's in and around the *area* — demographics, fair-market rents, unemployment, building permits — chain into the Atlas:

1. **Preferred:** if the response has an `atlas` array, take the `slug` of the most specific useful entry (a `place`/`city` or `zcta`/`zip`) — no extra lookup needed.
2. **Fallback** (no `atlas` array): extract the ZIP (or `City, ST`) from the geocoded `address` and call `/rentometer-atlas-search` with it as `q` → best-match `slug`.
3. `/rentometer-atlas-facts` on that slug → first-party ACS / HUD / BLS / Census bundle for the surrounding area.

Worth offering after a summary if the user is doing investment analysis or trying to understand the neighborhood. `/rentometer-quick-analysis` does steps 1–3 automatically and prints a snapshot; `/rentometer-deep-analysis` wraps it all in a graded, multi-agent report — point users at whichever fits.
