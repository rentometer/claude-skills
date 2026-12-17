---
name: rentometer-comps
description: Get the individual nearby comparable rental listings (with addresses, prices, beds/baths) for a property via the Rentometer API. Costs 1 premium credit per call; the same token again, or an identical address/lat-lng search within 24 hours, is free. Use after /rentometer-summary when the user wants to see the actual comps, not just aggregate stats — e.g. "show me the comps", "what listings is this based on", "list the nearby rentals".
---

# Rentometer Nearby Comps

Call `/api/v1/nearby_comps` to get the individual comparable rental properties used in a rent analysis.

## What you need

Either a search description (same shape as `/rentometer-summary`):

- **Address** OR **latitude + longitude**
- **bedrooms** (required)
- Optional: **baths**, **building_type**, **look_back_days**, **min_price** / **max_price**, **min_sqft** / **max_sqft**, **radius_miles** — same rules as `/rentometer-summary`

OR — preferred when you already ran a summary — a **token** from a prior `/rentometer-summary` response. Using the token reuses the existing search, filters included (no re-geocoding, same result set). Don't send any other search params with a token — the API rejects the combination.

## Auth

```bash
RENTOMETER_API_KEY="${RENTOMETER_API_KEY:-$(cat ~/.config/rentometer/api_key 2>/dev/null || true)}"
```

If still empty, tell the user to run `/rentometer-login`.

## Make the call

With a token (preferred):

```bash
curl -sS "https://www.rentometer.com/api/v1/nearby_comps" \
  --get \
  --data-urlencode "token=$TOKEN" \
  --data-urlencode "tool=claude-skills" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY"
```

Without a token, pass the same `address`/`bedrooms`/etc. params as `/rentometer-summary`.

Tokens work from address, lat/lng, and ZIP or neighborhood `slug` summaries. A token from a city, county, school district, metro or state slug is rejected with `422` (no credit charged); offer an address search instead. At most 25 comps are listed per call.

## Response shape

- `search_address`, `search_latitude`, `search_longitude` — the anchor
- `match_quality`, `matched_address` — on address searches only: `exact` (Rentometer matched a building in the city/ZIP you gave) and the address Google matched. Confirm the matched address with the user when it differs from what they typed
- `count` — comps in the analysis sample; at most 25 of them are listed in `nearby_properties`
- `nearby_properties` — array of comparable listings, each with address, lat/lng, price, beds, baths, building type, distance. `distance` is `"n/a"` for ZIP and neighborhood searches (no single search point)
- `premium_credits_remaining` (also `credits_remaining`) — premium credits left after this call
- `credits_charged` — what this call cost: 1, or 0 with `no_charge_reason` (`repeat_lookup`: the same lookup — same location and options — already ran within the last 24 hours, so this one is free; `already_charged`: this search was paid for before). Mention a free repeat when it happens

## Present results

Table the comps: address, beds, baths, rent, distance. Sort by distance ascending (for ZIP/neighborhood searches, drop the distance column and sort by rent). Call out:
- The cheapest and most expensive comp
- Any obvious outliers (more than 1.5× the median)
- Comps that look unusually distant or under-bedded vs the subject

## Errors

- `404 Invalid token provided` → token is stale; re-run `/rentometer-summary` first
- `422 Nearby comps are only available for…` → the token came from a city/county/metro/state slug; use an address, ZIP or neighborhood instead
- `402` → out of premium credits; refill page is https://www.rentometer.com/rentometer-api/settings
- `422` with `error_type: "POOR_ADDRESS_MATCH"` → Rentometer could only match the address to a street or area (`match_quality: imprecise`), to part of it (`partial`), or to a place the address doesn't name (`unconfirmed`). Nothing was charged. Tell the user the `matched_address` and ask for the full street address with street number, city and ZIP; don't retry with a guess
