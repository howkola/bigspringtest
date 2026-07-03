# Grant Development Toolkit

Workflows built on the Grantx connector (756k U.S. funders, 95k grant
opportunities, and a 7.5M-edge who-funds-whom grant graph). Run these as
slash commands in Claude Code:

| Command | What it does |
|---|---|
| `/find-funders [program]` | Full prospecting pass: keyword search + peer-graph evidence, merged into one ranked shortlist |
| `/grant-scan [program]` | Open RFP/NOFO scan, triaged by deadline and award size |
| `/funder-brief <funder>` | One-page approach dossier on a funder, saved to `grants/briefs/` |
| `/expand-prospects <funder>` | Snowball one good funder into more via shared-grantee history |
| `/grant-pipeline [add\|status\|review]` | Maintain the prospect tracker in `grants/pipeline.md` |

Typical flow: fill in `org-profile.md` once → `/find-funders` and
`/grant-scan` to fill the pipeline → `/funder-brief` before each approach →
`/expand-prospects` from every win → `/grant-pipeline review` weekly.

All results are prospecting leads from a data snapshot, not guarantees —
always verify fit, eligibility, and deadlines on the funder's own materials.

## Files

- `org-profile.md` — the org facts every search needs; fill it in so the
  skills stop asking
- `pipeline.md` — the living prospect/opportunity tracker (created on first
  `/grant-pipeline` or `/find-funders` run)
- `briefs/` — saved funder dossiers
