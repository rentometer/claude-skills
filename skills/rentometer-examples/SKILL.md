---
name: rentometer-examples
description: A guided tour of what the Rentometer skills can do — curated example queries from everyday rent checks to multi-metric market screens, each mapped to the right skill with its credit cost. Free — presenting the menu costs nothing; examples only charge when the user picks one and you run it. Use when the user asks "what can I do with Rentometer", "show me some examples", "give me ideas", "what's possible with this data", or right after /rentometer-login when they seem unsure what to try first.
---

# Rentometer Examples — what to try

Present a **menu**, don't run anything yet. Show a handful of examples (tailor
to what the user seems interested in — investor, landlord, agent, data-curious),
each with its cost, and ask which one to run. When they pick, invoke the listed
skill with the example's inputs.

If `$RENTOMETER_API_KEY` isn't configured (`~/.config/rentometer/api_key`
missing too), start with `/rentometer-login`. Remind the user: menu = free;
each example charges only when run, and the cost is listed next to it. Asking
the exact same thing again within 24 hours is free.

## Everyday workhorses

| Try asking | Skill | Cost |
|---|---|---|
| "What rent could **123 Oak St, Cincinnati OH** get as a 2-bed?" | `/rentometer-summary` | 1 quickview |
| "Quick read on **this address** — rent plus what the neighborhood's like" | `/rentometer-quick-analysis` | ~2 quickview |
| "Show me the **actual comps** behind that number" | `/rentometer-comps` (after a summary) | 1 premium |
| "Should I **buy** 123 Oak St at $240k? Run the full workup" | `/rentometer-deep-analysis` | ~2 quickview + 1 premium |
| "Run rents on **this CSV of 30 addresses**" | `/rentometer-batch` | 1 quickview each |
| "Make me a **PDF report** I can send my client" | `/rentometer-report` (after a summary) | 1 pro_report |

## Know an area like a local

| Try asking | Skill | Cost |
|---|---|---|
| "Tell me everything about **Hyde Park, Cincinnati**" — rent by bedroom + demographics, fair-market rents, unemployment, building permits | `/rentometer-atlas-facts` | 1 quickview |
| "**Top 10 metros** by median household income" (or lowest unemployment, most permits…) | `/rentometer-rankings` | 1 quickview |
| "What metrics can I rank or screen by?" | `/rentometer-metrics` | free |

## Profile searches — the screener

One call, several constraints at once (`/rentometer-screener`, 1 quickview each):

- **The investor profile:** "Find metros with median rent $1,200–$1,800,
  median household income over $75k, and an effective property tax rate
  under 0.75%."
- **Boomtown detector:** "Counties with unemployment under 3.5% **and** the
  most building permits — where supply is chasing jobs."
- **Renter-market hunt:** "Cities where renters are the majority
  (`acs.renter_share_pct` > 50) but median rent is still under $1,400."

> Rent-based filters (`rent.median`, `rent.median_2br`, …) require the
> rent-metrics entitlement — run `/rentometer-metrics` first and check
> `entitled`. Government-fact filters work for every Pro account.

## Show-off queries — stretch the data

These compose multiple skills; quote the combined cost before running.

- **The Section 8 gap.** "In the Boston metro, which ZIPs have a median 2BR
  rent *below* HUD's Fair Market Rent?" — rank ZIPs by `rent.median_2br` and
  by `hud_fmr.two_br` (2 quickview), then join the two lists and surface where
  market rent < FMR. That spread is where guaranteed-rent programs out-earn
  the open market.
- **Squeeze map.** "Where are renters most cost-burdened, and is relief
  coming?" — rank metros by `hud_chas.cost_burdened_renter_pct`, then pull
  `/rentometer-atlas-facts` on the worst one and read its building-permit
  pipeline (2 quickview).
- **Wage-growth arbitrage.** "Metros where average weekly wages are high but
  median rent hasn't caught up" — screen on `bls_qcew.avg_weekly_wage` min +
  `rent.median` max, sorted by wage (1 quickview).
- **The extremes tour.** "Most expensive ZIP in America for renters? Cheapest
  3-bedroom metro?" — `/rentometer-rankings` on `rent.median` /
  `rent.median_3br` with `order=asc|desc` (1 quickview each).

## After they run one

Offer one natural next step, not a sales pitch: a screener hit drills into
`/rentometer-atlas-facts`; an interesting area escalates to
`/rentometer-deep-analysis` on a specific address; a keeper becomes
`/rentometer-report`. If anything 401s, route to `/rentometer-login`; check
balances anytime with `/rentometer-quota` (free).
