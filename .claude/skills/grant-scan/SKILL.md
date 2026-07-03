---
name: grant-scan
description: Scan for open grant opportunities (RFPs, NOFOs, scholarships) with the Grantx connector and triage them by deadline and award size. Use when the user asks what grants are open, what they can apply for, upcoming grant deadlines, or wants a grant opportunity scan.
argument-hint: [program or cause description]
---

# Grant Scan

Find live grant opportunities and triage them the way a development office
does: deadline first, then award size, then eligibility.

## 1. Scope the scan

Determine the cause/program (`need`) from `$ARGUMENTS`, `grants/org-profile.md`,
or by asking. Also useful when offered: a minimum useful award (`min_award`)
and a latest-workable deadline (`deadline_before`, YYYY-MM-DD — an application
due next week may not be actionable).

## 2. Search

Call `mcp__Grantx__find_grants` with `need` and any scoping parameters,
`open_only=true`. Run 2–3 phrasings of the need in parallel if the program
spans distinct fundable angles (e.g. "youth literacy" and "after-school
programs"), then dedupe.

**Thin results fallback:** dated deadlines age out of the snapshot. If open
results are sparse, rerun with `open_only=false` and present recently-closed
programs as a separate "likely recurring — watch for next cycle" section.

## 3. Present the triage

Lead every result with **deadline and award range** — that's what nonprofits
triage on. Group as:

1. **Act now** — closes within ~45 days
2. **Plan for** — later deadlines
3. **Likely recurring** — recently closed programs worth watching (fallback
   section only)

For each: name, funder, deadline, award range, one-line summary, and the
eligibility notes. Eligibility is AI-extracted — surface it but state that it
must be confirmed at the source before applying. Grants are not geo-indexed,
so explicitly check the eligibility text for geographic restrictions and flag
any that likely exclude the org's location.

## 4. Follow-through

Offer to add chosen opportunities to `grants/pipeline.md` with their
deadlines, and to run `/funder-brief` on any opportunity's funder.
