---
name: funder-brief
description: Build a one-page approach dossier on a specific funder using the Grantx connector. Use when the user names a foundation or funder and wants detail, background, a profile, a brief, or help preparing an approach or application to it.
argument-hint: <funder name or 9-digit EIN>
---

# Funder Brief

Produce a written dossier on one funder, saved to `grants/briefs/`.

## 1. Resolve the funder

- If `$ARGUMENTS` is a 9-digit EIN, use it directly.
- Otherwise call `mcp__Grantx__lookup_funder` with the name. If several
  plausible candidates come back, show them (name, location, type, whether
  grant history exists) and ask the user to pick — do not silently choose
  between distinct organizations. A single clear match needs no confirmation.

## 2. Gather detail

Call `mcp__Grantx__get_funder` with the EIN, then
`mcp__Grantx__similar_funders` with the same EIN (these can run in
parallel once the EIN is known).

## 3. Write the brief

Save to `grants/briefs/<slug>-<ein>.md` (create the directory if needed)
with these sections:

- **Snapshot** — name, EIN, location, classification/type, website
- **Mission & focus** — what they say they fund
- **Giving history** — top recipients with amounts and years, straight from
  the grant graph; note the typical grant size range this implies
- **People** — officers/trustees listed
- **Fit assessment** — 2–4 sentences on how the user's org maps onto this
  funder's demonstrated giving (use `grants/org-profile.md` if present;
  otherwise base it on what the user has said this session)
- **Suggested approach** — concrete next steps (LOI vs. application,
  relationship angles via officers, timing)
- **Adjacent funders** — the `similar_funders` results as a "who else funds
  the same grantees" list, with shared-grantee evidence
- **Caveats** — relay any tool-provided caveat verbatim, plus the standard
  note to verify eligibility on the funder's own materials

Show the user the brief's key findings inline (don't make them open the
file to learn the headline), and mention the saved path. Offer to add the
funder and any promising adjacent funders to `grants/pipeline.md`.
