---
name: rentometer-atlas-facts
description: Get the full Rentometer Atlas data bundle for a bounded geographic area — rent breakdown (overall, per-bedroom, per-property-type) PLUS demographics (ACS), HUD Fair Market Rents, HUD CHAS housing affordability, BLS local unemployment, BLS QCEW industry/wages, Census building permits, and the FHFA house-price index (level + 1-/5-year appreciation). Costs 1 quickview credit. Use when the user asks about an area — metro, city, ZIP, neighborhood, school district — and wants the comprehensive view, not just rent stats. This is the killer skill for area-based investment analysis.
---

# Rentometer Atlas Facts

Returns everything Rentometer knows about a bounded geographic area in a single API call: rent stats, demographics, fair-market rents, unemployment, industry wages, and building permits. The same data backs the public `https://www.rentometer.com/average-rent-in/...` Atlas pages and is shared via a 12-hour cache, so the numbers match exactly.

**This skill is the single highest-leverage call for area-based analysis.** It replaces what most agentic real-estate tools cobble together by scraping GreatSchools, city-data, BLS, and HUD separately.

## Auth

```bash
RENTOMETER_API_KEY="${RENTOMETER_API_KEY:-$(cat ~/.config/rentometer/api_key 2>/dev/null || true)}"
```

If still empty, tell the user to run `/rentometer-login`.

## Prerequisite: identify the area (slug or geoid)

You need either an Atlas `slug` or a Census `geoid`:

- **`slug`** — if the user named an area in plain English ("Hyde Park Cincinnati"), call `/rentometer-atlas-search` first to resolve it. If multiple matches come back, ask the user which one — don't guess. (A `/rentometer-summary` `atlas` array also hands you slugs directly for the area around an address.)
- **`geoid`** — if you already have a Census FIPS/GEOID or 5-digit ZCTA (e.g. from a dataset, or from a summary's `atlas` array), pass it directly and skip the search.

## Make the call

```bash
curl -sS "https://www.rentometer.com/api/v1/atlas/facts" \
  --get \
  --data-urlencode "slug=$SLUG" \
  --data-urlencode "tool=claude-skills" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY"
```

Or by code instead of slug:

```bash
curl -sS "https://www.rentometer.com/api/v1/atlas/facts" \
  --get \
  --data-urlencode "geoid=39061" \
  --data-urlencode "area_type=county" \
  --data-urlencode "tool=claude-skills" \
  -H "Authorization: Bearer $RENTOMETER_API_KEY"
```

Pass exactly one of `slug` or `geoid`. With `geoid`, add `area_type` (`state`/`metro`/`cbsa`/`county`/`place`/`city`/`zcta`/`zip`/`neighborhood`/`school_district`) to disambiguate a bare code — a 5-digit code can match a county FIPS, a CBSA, and a ZCTA at once. `metro` and `cbsa` are interchangeable and cover the full CBSA universe: metropolitan **and** micropolitan statistical areas (gov fact families are often thinner for micros).

## Response shape (annotated)

```jsonc
{
  "area": {
    "slug": "hyde-park-cincinnati-oh",
    "name": "Hyde Park, Cincinnati, OH",
    "type": "neighborhood",
    "area_type": "neighborhood",
    "parent_slug": "cincinnati-oh"
  },
  "rent_breakdown": {
    "samples": 423,
    "mean": 1542.0,
    "median": 1450.0,
    "min": 650.0,
    "max": 4200.0,
    "percentile_25": 1175.0,
    "percentile_75": 1850.0,
    "bedroom_stats": {
      "0": { "min": 650,  "max": 1300, "mean": 925,  "count": 42  },
      "1": { "min": 750,  "max": 1900, "mean": 1180, "count": 168 },
      "2": { "min": 1100, "max": 2800, "mean": 1640, "count": 145 },
      "3": { "min": 1500, "max": 3600, "mean": 2200, "count": 52  }
    },
    "grouped_breakdown_stats": {
      "apartment": { "1": { "avg": 1140, "median": 1100, "min": 750, "max": 1700, "percentile_25": 950,  "percentile_75": 1300 } },
      "house":     { "3": { "avg": 2400, "median": 2350, "min": 1700,"max": 3600, "percentile_25": 2050, "percentile_75": 2750 } }
    },
    "derived": {                      // rent growth + investor ratios from the weekly rollup;
      "yoy_pct": 4.2,                 //   omitted entirely without the rent-metrics entitlement
      "yoy_basis": "snapshot",        // "snapshot" (own 52-week-old snapshot) or "live" (year-ago analysis)
      "gross_yield_pct": 6.96,        // median × 12 ÷ ACS median home value
      "rent_to_income_pct": 24.2,     // median × 12 ÷ ACS median household income (30%+ = cost-burdened)
      "vs_acs_gross_rent_pct": 20.8,  // asking rent premium (+) / discount (−) vs ACS median gross rent
      "acs_vintage": "2019-2023",     // ACS vintage behind the three ACS-denominated ratios
      "computed_at": "2026-09-05T08:00:00Z"
    }
  },
  "facts": {
    "acs": {
      "median_household_income": 54200, "median_age": 38.4, "bachelors_or_higher_pct": 32.1, "poverty_rate_pct": 14.7,
      "median_home_value": 185000, "median_gross_rent": 1420, "median_real_estate_taxes": 2400, "effective_property_tax_rate_pct": 1.29,
      "renter_share_pct": 58.0, "vacancy_rate_pct": 4.2, "cost_burdened_renter_pct": 41.5, "mean_commute_minutes": 23.1,
      "population": 12400, "households": 5100, "housing_units": 5500, "renter_households": 2900,
      "rental_vacancy_rate_pct": 5.2, "multifamily_5plus_share_pct": 18.6, "median_year_built": 1968,
      "gross_rent_yield_pct": 9.21, "price_to_rent_ratio": 10.9, "rent_to_income_pct": 31.4
      /* keys are omitted when the Census suppresses the estimate; race_*_pct shares also present */
    },
    "hud_fmr": { "studio": 850, "one_br": 1025, "two_br": 1280, "three_br": 1675, "four_br": 1925 },
    "hud_chas": { "cost_burdened_renter_pct": 47.3, "severely_cost_burdened_renter_pct": 24.1,
                  "low_income_cost_burdened_pct": 78.9, "renter_households_total": 81200,
                  "by_income_band": [ { "key": "le_30_ami", "label": "≤30% AMI", "burdened_pct": 81.2, "severely_burdened_pct": 65.4 } ],
                  "vintage": "2018-2022" },
    "bls_laus": { "current_rate": 3.4, "current_month": "2025-12", "rate_12mo_ago": 3.9, "rate_change_12mo_pts": -0.5 },
    "bls_qcew": { "current_quarter": "2025-Q4", "current_avg_weekly_wage": 1284, "current_avg_employment": 287430,
                  "prior_year_quarter": "2024-Q4", "wage_yoy_pct": 4.2, "employment_yoy_pct": 1.8,
                  "industry_mix_quarter": "2025-Q2", "industry_hhi": 1640, "top_industry_share_pct": 24.5,
                  "top_industry_name": "Education and health services", "government_share_pct": 15.6,
                  "industry_suppressed_share_pct": 2.1, "industry_shares": [ { "code": "1025", "name": "Education and health services", "employment": 70410, "share_pct": 24.5 } ] },
    "census_bps": { "vintage_year": 2025, "total_units": 1850, "single_family_units": 950, "multi_family_units": 900,
                    "five_plus_units": 720, "multi_family_share_pct": 48.6, "yoy_change_pct": 14.2 },
    "pep": { "population": 838418, "population_yoy_pct": 0.07, "population_since_2020_pct": 0.94, "domestic_migration": -4650, "net_migration_per_1k": -1.9, "vintage": "Census PEP Vintage 2025" },
    "fhfa_hpi": { "index": 318.4, "period": "2026Q2", "yoy_pct": 3.8, "five_year_pct": 41.2, "series": "all_transactions_nsa", "keying": "cbsa" },
    "osm": { "amenity_count": 240, "amenity_density": 20.0, "transit_stop_count": 18, "park_count": 6, "area_sqkm": 12.0, "vintage": "OpenStreetMap extract 2026-04-15" },
    "fema_nri": { "risk_score": 96.3, "risk_rating": "Relatively High", "eal_rate_building_pct": 0.0951, "inland_flooding_risk_score": 96.9, "hurricane_risk_score": 38.2, "vintage": "December 2025" },
    "irs_soi_migration": { "net_households": -1903, "net_households_per_1k": -5.4, "avg_agi_in_movers": 65971, "avg_agi_out_movers": 77881, "vintage": "IRS SOI 2022–2023 migration" /* … */ }
  },
  "calculated_at": "2026-05-14T08:00:00Z",
  "credits_remaining": 412,
  "token": "...",
  "credits_charged": 1
}
```

`credits_charged` is 1, or 0 with `no_charge_reason: "repeat_lookup"` when the same area was already looked up in the last 24 hours (that repeat is free).

## Missing sources — important

Which `facts.*` sources come back depends on the caller's plan. **A source the account can't use is silently absent from the response — there's no "access denied" marker.** A missing `facts.bls_qcew` could mean either "no data for this area" or "not included in this account's plan." Treat them the same: if a key is absent, the source isn't usable.

When presenting results, list only the sources that are present. Don't promise the user a section that didn't come back.

## Present to the user

A good default layout:

1. **Header**: area name, area type, sample size, `calculated_at` (note if older than a day)
2. **Rent stats table**: median, mean, 25th–75th percentile, min, max
3. **By bedroom** table: rows for each bedroom count present in `bedroom_stats`
4. **By property type & bedroom** if `grouped_breakdown_stats` has multiple types — useful for investors choosing between SFR and multifamily
4b. **Rent trend & yield** if `rent_breakdown.derived` came back: YoY rent growth, gross rent yield, rent-to-income, and the asking-rent premium vs. the Census gross-rent benchmark. Say which ACS vintage the ratios use (`acs_vintage`) and, for growth, whether the year-ago point was a stored snapshot or a live year-ago analysis (`yoy_basis`). These are the same numbers `/rentometer-rankings` and `/rentometer-screener` accept as `rent.yoy_pct`, `rent.gross_yield_pct`, `rent.rent_to_income_pct`, `rent.vs_acs_gross_rent_pct`.
4c. **Houses vs. apartments** if `rent_breakdown.building_types` came back: median rent for houses and apartments (and per bedroom, e.g. 3-bedroom houses), each with its year-over-year change. These use every listing in the trailing year, so they can differ slightly from the sampled medians above; a null median means too few listings to report. Same numbers as `rent.median_house`, `rent.median_3br_house`, `rent.yoy_pct_3br_house` etc.
5. **External data** (only sections that came back):
   - **Demographics** (`acs`): population, households, median income, median age, education, poverty
   - **Housing stock** (`acs`): housing units, renter households, renter share, median home value, median gross rent, property tax bill + effective rate, gross vacancy vs `rental_vacancy_rate_pct` (Census rental-market definition — quote this one for vacancy risk), `multifamily_5plus_share_pct`, `median_year_built`
   - **Investor ratios** (`acs`): `gross_rent_yield_pct` (rent × 12 ÷ home value), `price_to_rent_ratio`, `rent_to_income_pct`. All three are ratios of area-wide ACS medians — a market-level read on the typical unit, not an underwriting number for a specific property; pair with `/rentometer-summary` comps for a real deal
   - **Fair market rents** (`hud_fmr`): HUD's official rent ceilings
   - **Affordability** (`hud_chas`): cost-burdened (>30% of income) and severely burdened (>50%) renter shares, plus `low_income_cost_burdened_pct` — the burdened share among renters at or below 50% of area median income (tenant-stress proxy; absent until the area's CHAS row carries band counts)
   - **Unemployment** (`bls_laus`): current rate + month, and `rate_change_12mo_pts` (percentage-point change vs. the same month a year earlier — negative is improving)
   - **Jobs & wages** (`bls_qcew`): average weekly wage and average covered employment for the latest quarter, each with a same-quarter YoY change (`wage_yoy_pct`, `employment_yoy_pct` — the job-growth signal). All industries combined; no per-employer breakdown.
   - **Industry mix** (`bls_qcew`, may describe an earlier quarter — see `industry_mix_quarter`): `industry_hhi` (0–10,000 concentration of private jobs across 11 NAICS supersectors; lower = more diverse, ~909 = even split, most counties ~1,500–2,400), `top_industry_share_pct` + `top_industry_name` (dependence on the single largest industry), `government_share_pct` (public-payroll share of all jobs), and the `industry_shares` breakdown. BLS withholds small industry cells for confidentiality; `industry_suppressed_share_pct` says how much, and the HHI / top share are omitted above 10%. Absent fields mean "too suppressed to say", not "diverse".
   - **Building permits** (`census_bps`): units permitted in the vintage year, split single-family / multi-family (2+) / 5+ unit buildings, with `multi_family_share_pct` (how apartment-heavy the pipeline is) and total-units YoY (supply pressure signal)
   - **Population & migration** (`pep`): July 1 population, growth vs. prior year and since 2020, net domestic migration and net migration per 1,000 residents (demand-side signal; migration components are published for states/metros/counties only — cities show population + growth, neighborhoods inherit their city/county and carry `inherited_from`)
   - **Home prices** (`fhfa_hpi`): FHFA House Price Index with 1- and 5-year appreciation — the price-trend side of a yield / price-to-rent read. Compare areas on `yoy_pct` / `five_year_pct`, not `index` (each series has its own base period). ZIP values are matched to the ZCTA of the same code (`keying: zip5_as_zcta`), an approximation.
   - **Amenities** (`osm`): counts of everyday destinations, transit stops, and parks inside the boundary, plus amenities per km² (walkability proxy). City / ZIP / neighborhood only; OpenStreetMap coverage is volunteer-contributed and thin in rural areas.
   - **Natural hazard risk** (`fema_nri`): FEMA National Risk Index, on counties and (inherited from the county) neighborhoods. Every `*_score` is a 0–100 national percentile among counties, not a probability: 90 means riskier than 90% of counties. Higher is worse, except `community_resilience_score`. `eal_rate_building_pct` (expected yearly building loss as a % of building value) is the best single read on physical property exposure and insurance pressure. A missing hazard score means FEMA rates it Not Applicable (e.g. coastal flooding inland). These are county-wide figures: never present them as a flood-zone determination or an insurance quote for a property.
   - **Household migration** (`irs_soi_migration`): tax households moving in vs out, net per 1,000, and whether in-movers earn more than out-movers (demand signal; county/state figures — a neighborhood shows its county's)
6. **Link** to the public Atlas page: `https://www.rentometer.com/average-rent-in/...` — derive the URL from `area.area_type` and `area.name` if needed, or just say "see the public Atlas page for this area."

## Errors

- `400 slug or geoid is required` → you passed neither (or an unknown `area_type`).
- `401` → API key issue; run `/rentometer-login`.
- `402` → out of quickview credits; refill at https://www.rentometer.com/rentometer-api/settings.
- `404` → the `slug` (or `geoid`) doesn't match an Atlas area. Re-resolve via `/rentometer-atlas-search`.
- `422 Ambiguous geoid` → the code matches multiple area types. The response includes a `candidates` array of `{slug, area_type}` — pick one and retry with that `area_type` (or use its `slug`). (A 422 can also mean the analysis couldn't be computed — rare; area may have no listings.)

## When to use this vs other skills

| Want | Use |
|---|---|
| Rent stats for an *address* | `/rentometer-summary <address>` |
| Rent stats for a *bounded area* | `/rentometer-summary` with `slug=...`, OR (more useful) `/rentometer-atlas-facts` |
| Everything we know about an area (this skill's superpower) | `/rentometer-atlas-facts` |
| Individual comp listings backing a search | `/rentometer-comps` (after a summary) |
