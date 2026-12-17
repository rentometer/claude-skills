---
name: rentometer-property-rents
description: Look up the actual historical rents recorded for a specific address in Rentometer's database (not aggregate stats — the raw listings for that one property). Costs 1 premium credit when listings are found; an empty answer is free. Use when the user asks "what has this exact property rented for", "rent history for [address]", or wants to verify a single property's listing record.
---

# Rentometer Property Rents

Pulls historical rental listing records for a single address. Different from `/rentometer-summary` (aggregate neighborhood stats) and `/rentometer-comps` (nearby properties) — this returns records for the exact address.

## Auth

```bash
RENTOMETER_API_KEY="${RENTOMETER_API_KEY:-$(cat ~/.config/rentometer/api_key 2>/dev/null || true)}"
```

If still empty, tell the user to run `/rentometer-login`.

## Make the call

```bash
curl -sS "https://www.rentometer.com/api/v1/property_rents" \
  --get \
  --data-urlencode "address=$ADDRESS" \
  --data-urlencode "max_age=730" \
  --data-urlencode "tool=claude-skills" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY"
```

- `address` (required) — full address including city + state
- `max_age` (optional) — days. The API defaults to 30 when omitted; pass 730 (about two years) for a useful history, as above. A longer window costs the same

The address is geocoded server-side; matches are made on the formatted address. Inexact addresses may return no matches even for a property that exists, and an address Rentometer can only match to a street, an area or another town is refused (422, free). The response's `match_quality` (`exact`) and `matched_address` say what was matched.

## Response

JSON listing the matched records with rent, last-seen date, beds, baths and sqft. `premium_credits_remaining` reports premium credits left after this call, and `credits_charged` what this call cost: 1, or 0 with `no_charge_reason: "no_results"` when nothing was found (an empty answer is free).

## When there are no matches

This is common — most properties aren't in the database. Offer the user `/rentometer-summary` instead so they get neighborhood stats for the same address.

## Errors

- `402` → out of premium credits; refill page is https://www.rentometer.com/rentometer-api/settings
- `404` → address could not be geocoded
- `422` with `error_type: "POOR_ADDRESS_MATCH"` → Rentometer could only match the address to a street or area (`match_quality: imprecise`), to part of it (`partial`), or to a place the address doesn't name (`unconfirmed`). Nothing was charged. Tell the user the `matched_address` and ask for the full street address with street number, city and ZIP; don't retry with a guess
