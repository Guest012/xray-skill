---
name: xray
description: Run Google X-ray LinkedIn searches to source candidates for a role. Use when the user asks to source candidates, find profiles, run an X-ray search, or search LinkedIn for people matching a role/industry/location. Handles query construction, iterative refinement when results are empty, and result formatting for TheHireHub sourcing workflow.
---

# X-ray Candidate Search

Source candidates via Google X-ray searches against `site:linkedin.com/in` when a recruiter-style request comes in ("find me 10 CFOs in Milan", "source R&D Directors at tier-2 Italian manufacturers", etc.).

## Inputs to collect

Before running searches, make sure you have:

1. **Role / title** (e.g., "R&D Director", "CFO", "VP Engineering")
2. **Seniority** (IC / Manager / Director / VP / C-level)
3. **Location** (country, region, or city)
4. **Industry or company profile** (tier, sector, size — e.g., "tier-2 Italian fashion manufacturers")
5. **How many candidates** the user wants (default to 10 if unspecified)
6. **Delivery target** — just list in chat, or post to the HireHub backend via `POST /api/sourcing/candidates`

If any of the first four are missing and materially change the query, ask before searching. Don't ask for everything at once — only what's actually ambiguous.

## Query construction rules

These rules come from repeated failures on this workflow — follow them strictly.

- **Base pattern:** `site:linkedin.com/in/ "<title>" "<location>" (<industry synonyms>)`
- **Use OR-grouped synonyms, never long AND chains.** `("R&D Director" OR "Head of R&D" OR "Research Director")` works. `"R&D Director" "Innovation" "Sustainability" "Manufacturing"` will return zero results.
- **Quote multi-word titles** so Google treats them as a phrase.
- **Put industry signals in an OR group** rather than stacking them as required terms.
- **Localize titles** — for Italy include Italian variants (`"Direttore R&D"`, `"Direttore Ricerca e Sviluppo"`); for France include French; etc.
- **Never use Apollo enrichment for this workflow.** Google X-ray only. This is an explicit rule from the user's CLAUDE.md.

## Iterative refinement

Run 3–5 query variations in parallel, not sequentially. Good variation axes:

1. **Title synonyms** — swap the OR group of titles
2. **Industry tier / adjacent industries** — broaden from "luxury fashion" to "premium apparel OR leather goods"
3. **Geographic widening** — city → region → country
4. **Language variants** — add native-language titles
5. **Seniority variants** — "Director OR Head OR Lead"

If a query returns zero results, **do not re-run the same shape**. Drop the most restrictive term (usually an industry keyword or a narrow city) and try again. Empty-result loops waste the user's time.

## Result format

For each candidate return:

- Name
- Current title and company
- Location
- LinkedIn URL
- One-line "why they fit" tied to the brief
- Source query that found them (helps debug weak queries later)

Deduplicate by LinkedIn URL across all query variations before presenting.

## Delivering to HireHub backend

If the user wants candidates stored in the CRM, POST to `https://stage-api.thehirehub.ai/api/sourcing/candidates` with the sourcing job ID. Endpoint reference lives in the user's CLAUDE.md under "Automated Candidate Sourcing". Drill-down view: `/admin/sourced-candidates`.

## What not to do

- Don't use Apollo `apollo_mixed_people_api_search` for this — the user has explicitly ruled it out. Google X-ray only.
- Don't stack 4+ required keywords in a single query. It will return zero results and you'll burn a round-trip rediscovering that.
- Don't run one query, see zero results, and give up. Run variations in parallel from the start.
- Don't deliver candidates without the LinkedIn URL — it's the dedupe key for the CRM.
