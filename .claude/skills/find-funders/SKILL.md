---
name: find-funders
description: Prospect for foundations and grantmakers likely to fund the organization, using the Grantx connector. Use when the user asks to find funders, foundations, grantmakers, or donors, or asks "who might fund us/this program". Runs both keyword search and peer-graph prospecting, then merges results into one ranked, evidenced shortlist.
argument-hint: [program or cause description]
---

# Find Funders

Run a full funder-prospecting pass with the Grantx connector and deliver one
merged, ranked shortlist.

## 1. Establish the org profile

Before calling any Grantx tool you need, at minimum:

- **Mission / cause / program** to be funded (plain language)
- **Location** (state code or "City, ST")
- **Typical grant size sought** (a dollar figure)
- **Who is served**

Take what you can from `$ARGUMENTS` and from `grants/org-profile.md` if it
exists. Ask the user for anything still missing — do not guess a location or
grant size. If you learn new profile facts, offer to save them to
`grants/org-profile.md` so future runs skip the questions.

## 2. Run both prospecting strategies

Call these in parallel:

1. `mcp__Grantx__find_funders` with `need`, `location`, and `grant_size`.
   Leave `grantmakers_only` at its default of `true`.
2. `mcp__Grantx__funders_who_fund_orgs_like_mine` with `org_description`
   (and `location`). If the user named peer or aspirational organizations,
   pass them as `peer_orgs` too — peer evidence is the strongest signal.

If either call returns fewer than 5 usable results, rerun it with a broader
`need`/`org_description` phrasing or without `location` before concluding
results are thin.

## 3. Merge, rank, and present

- Dedupe by EIN. A funder that appears in **both** result sets goes to the
  top of the list.
- Prefer results backed by real grant-graph evidence (named grantees with
  dollar amounts) over profile-only matches.
- Relay any per-result `caveat` **verbatim** — some high-volume givers are
  pass-through vehicles you cannot apply to.
- For each funder show: name, EIN, location, type, why it matched (cite the
  actual funded grantees and amounts when available), and the caveat if any.
- Close with the standard disclaimer: these are prospecting leads, not
  guarantees — verify fit and eligibility on the funder's own materials.

## 4. Feed the pipeline

Offer to add the top picks to `grants/pipeline.md` (create it from the
format described in the `grant-pipeline` skill if it doesn't exist), and
suggest `/funder-brief <name>` for the strongest candidate.
