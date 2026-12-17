# Rentometer Skills for Claude Code

A set of [Claude Code](https://claude.com/claude-code) skills that turn any agent
session into a Rentometer-powered rental analyst. Drop in an address, get back
real rent comps, market stats, and full investment analysis — backed by
Rentometer's first-party data instead of scraped listings.

## Skills

| Skill | What it does | Cost (Rentometer credits) | Auth |
|---|---|---|---|
| `/rentometer-login` | One-time setup: validate + store your Rentometer API key | free | — |
| `/rentometer-examples` | Guided tour: curated example queries across all the skills, with costs | free (menu) | — |
| `/rentometer-summary` | Rent stats for an address, lat/lng point, or Atlas slug | 1 quickview | Pro API key |
| `/rentometer-comps` | The individual comparable listings backing a search | 1 premium | Pro API key |
| `/rentometer-batch` | Run summary on N properties at once | N quickview | Pro API key |
| `/rentometer-property-rents` | Historical rents for one exact address | 1 premium (free when nothing is found) | Pro API key |
| `/rentometer-report` | Generate + download a Pro PDF report | 1 pro_report | Pro API key |
| `/rentometer-atlas-search` | Resolve a place name to an Atlas slug | free | Pro API key |
| `/rentometer-atlas-facts` | Live area bundle: rent + ACS + HUD + BLS + Census | 1 quickview | Pro API key |
| `/rentometer-metrics` | List the metrics `/rentometer-rankings` can rank by, with your entitlements | free | Pro API key |
| `/rentometer-rankings` | Rank areas by a metric ("top N cities/metros/… by X"), optionally within a parent area | 1 quickview | Pro API key |
| `/rentometer-screener` | Find areas matching a multi-metric profile (income + tax + home value + … ranges at once) | 1 quickview | Pro API key |
| `/rentometer-quota` | Check API rate-limit usage | free | Pro API key |
| `/rentometer-quick-analysis` | Fast snapshot: rent summary + Atlas facts for the surrounding area (no sub-agents) | ~2 quickview (address) / 1 quickview (area) | Pro API key |
| `/rentometer-deep-analysis` | Flagship: multi-agent graded investment analysis (address OR area input) | ~2 quickview + 1 premium (address path) / ~1 quickview (area path) | Pro API key |
| `/rentometer-update` | Check if installed skills are current; re-install if not | free | — |

## Install

Skills live in `~/.claude/skills/` (user-level) or `.claude/skills/` (per-project). Pick whichever you prefer.

### One-liner

```bash
curl -fsSL https://raw.githubusercontent.com/rentometer/claude-skills/main/install.sh | bash
```

### From source

```bash
git clone https://github.com/rentometer/claude-skills.git
mkdir -p ~/.claude/skills
cp -R claude-skills/skills/* ~/.claude/skills/
```

### Verify

Start `claude` and type `/rentometer` — autocomplete should list every skill above.

### Updating

Installed skills are static copies in `~/.claude/skills/` and don't auto-update. Inside Claude Code:

```text
/rentometer-update
```

That skill compares the version in `~/.config/rentometer/skills-version` against the published `VERSION` file in this repo's main branch and offers to re-run the installer if they differ. The installer is the same one-liner above — re-running it overwrites the SKILL.md files in place. Credentials and your API key are untouched.

## Authentication

Most skills require a Rentometer Pro API key. The easiest path:

```text
/rentometer-login
```

That skill walks you through the OAuth 2.0 device-authorization flow
(no key copy-paste required):

1. Mints a short human-readable code (e.g. `BCDF-GHJK`) and a verification URL
2. Opens the URL in your browser (with your permission)
3. You sign in to rentometer.com, confirm the code, click **Authorize**
4. The skill receives the new key and stores it at
   `~/.config/rentometer/api_key` with `0600` perms

For CI environments or if you'd rather paste a key directly, the skill also
supports the legacy manual flow.

### How skills find the key

Every Pro-gated skill resolves credentials in this order:

```bash
RENTOMETER_API_KEY="${RENTOMETER_API_KEY:-$(cat ~/.config/rentometer/api_key 2>/dev/null || true)}"
```

So either approach works:

- **Recommended**: run `/rentometer-login` once; skills read the saved file
- **CI / shared shells**: set `$RENTOMETER_API_KEY` as an environment variable

The key is sent only as `Authorization: Bearer …` to `rentometer.com`. It is
never passed on the command line (no shell-history leakage) and never written
to logs.

Credit balance, plan tier, and rate limits are enforced server-side by your
existing Rentometer Pro subscription — no extra configuration needed.

### Logging out

```text
/rentometer-login
```

Tell the skill you want to log out, or just run:

```bash
rm -f ~/.config/rentometer/api_key
unset RENTOMETER_API_KEY
```

## Why these are different from "AI real estate" skills you've seen elsewhere

Most agent-based real-estate analyzers scrape Zillow / Redfin / Realtor.com at
runtime. That approach is slow, expensive in tokens, blocked by anti-bot rules
half the time, and prone to hallucinating "comps" from cached snippets.

Rentometer maintains a curated rental-listing dataset spanning millions of
properties. These skills hit that dataset directly via the same authenticated
API that powers `rentometer.com`. The result:

- **Lower cost**: one API call instead of dozens of scraped pages
- **Faster**: subsecond response vs minutes of agent crawling
- **Less hallucination**: comp counts, addresses, prices are ground-truth
- **Cleaner attribution**: every comp links back to a real listing source

The `/rentometer-deep-analysis` skill still uses Claude sub-agents for the things
agents are actually good at — neighborhood/school/crime research, cash-flow
math, strategy comparison — but anchors the *rental* numbers on real data.
(`/rentometer-quick-analysis` is the lightweight version: rent summary plus the
surrounding area's Atlas facts, with no sub-agent fan-out.)

## Getting a Pro subscription

The credit-charging skills need a Rentometer Pro plan with API access enabled.
See pricing: https://www.rentometer.com/pricing

## Issues / contributions

File issues against this repo. PRs welcome — each skill is a single
`SKILL.md` file under `claude-skills/skills/<name>/`.
