---
name: grant-pipeline
description: Maintain the grant prospect pipeline tracker in grants/pipeline.md — add funders or opportunities, update statuses, and review upcoming deadlines. Use when the user mentions their grant pipeline, prospect list, tracker, or asks what's coming up / what's the status of applications.
argument-hint: [add <funder> | status | review]
---

# Grant Pipeline

Own the `grants/pipeline.md` tracker that the other Grantx skills feed into.

## The file

Create `grants/pipeline.md` if it doesn't exist, with two tables:

```markdown
# Grant Pipeline

_Last reviewed: YYYY-MM-DD_

## Funder prospects

| Funder | EIN | Fit evidence | Status | Next step | Brief |
|---|---|---|---|---|---|

## Grant opportunities

| Opportunity | Funder | Deadline | Award range | Status | Next step |
|---|---|---|---|---|---|
```

Statuses: `prospect → researching → outreach → LOI/applying → submitted →
awarded / declined / dropped`. Keep dropped/declined rows (move to a
"Closed" section at the bottom) — history prevents re-prospecting dead ends.

## Operations

- **add** — append a row. If given only a name, resolve it with
  `mcp__Grantx__lookup_funder` to capture the EIN, and pull fit evidence
  from this session's search results if available. Link the brief file if
  one exists in `grants/briefs/`.
- **status** — update a row's status/next step as the user reports progress.
- **review** — the default when invoked bare. Read the file and report:
  opportunities sorted by deadline with days remaining (flag anything within
  30 days), prospects stalled at the same status since the last review, and
  suggested next actions. Update the _Last reviewed_ date. If the pipeline
  is thin (< 5 active rows), suggest running `/find-funders` or
  `/grant-scan` to refill it.

Always edit the file (don't just describe changes), and summarize what
changed inline.
