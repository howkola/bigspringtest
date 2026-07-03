---
name: expand-prospects
description: Snowball one known-good funder into a shortlist of similar funders using the Grantx who-funds-whom grant graph. Use when the user has a funder that already funds them (or fits well) and wants more like it — "who else is like X", "expand from X", "funders similar to X".
argument-hint: <seed funder name or EIN>
---

# Expand Prospects

Turn one promising funder into a shortlist by finding funders that give to
the **same grantees** — real shared grant history, not name similarity.

## 1. Resolve the seed

- 9-digit EIN in `$ARGUMENTS`: use directly.
- Name: resolve via `mcp__Grantx__lookup_funder`. Prefer candidates where
  real grant history exists — the graph expansion is only as good as the
  seed's recorded grants. If ambiguous between distinct orgs, ask.

## 2. Expand

Call `mcp__Grantx__similar_funders` with the seed EIN. Note whether results
are graph-based (shared grantees) or the profile-similarity fallback — if the
tool says it fell back, tell the user the evidence is weaker and consider
resolving a different seed (e.g. another funder from `grants/pipeline.md`)
that has recorded grants.

## 3. Qualify the top candidates

For the 3–5 strongest results, call `mcp__Grantx__get_funder` (in parallel)
to check real giving history: typical grant sizes, geographic pattern of
recipients, and recency. Drop candidates whose actual giving doesn't match
the org's size or location, and say why.

## 4. Present

Ranked list with, for each funder: name, EIN, the shared grantees connecting
it to the seed (with amounts), what qualification showed, and any caveat
relayed verbatim. Close with the standard prospecting-leads disclaimer and
offer to add keepers to `grants/pipeline.md` or deep-dive one with
`/funder-brief`.
