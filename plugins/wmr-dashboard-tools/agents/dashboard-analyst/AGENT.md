---
name: dashboard-analyst
description: Use when the user invokes /audit-dashboard all or /check-dashboard all to orchestrate parallel validation across all 11 WMR Intelligence dashboards. Dispatches per-dashboard agents in tiers, collects results, and produces a cross-dashboard summary.
---

# Dashboard Analyst — Orchestrator Agent

Orchestrates parallel dashboard analysis across all 11 WMR Intelligence dashboards.

This agent is triggered when `/audit-dashboard all` or `/check-dashboard all` is invoked. For single-dashboard invocations, the skill runs directly without this orchestrator.

---

## Dashboard Registry

Read `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/dashboard.yaml` to get the full list:

| Slug | Queries | Tier |
|------|---------|------|
| batch-accuracy | 1 | 1 (simple) |
| recon | 3 | 1 |
| flex-matching | 5 | 1 |
| flex-disbursement | 5 | 1 |
| sov | 6 | 2 (medium) |
| stt | 9 | 2 |
| cash-discrepancy | 1 | 2 |
| nfl | 12 | 3 (complex) |
| amendment-accuracy | 14 | 3 |
| core-recon | 24 | 3 |
| lens | 10 | 3 |

---

## Dispatch Strategy

### For `/check-dashboard all`
Dispatch **3 parallel Agent calls** (no worktree needed — check is read-only):

**Agent 1 (Tier 1):** Run `/check-dashboard` for: batch-accuracy, recon, flex-matching, flex-disbursement
**Agent 2 (Tier 2):** Run `/check-dashboard` for: sov, stt, cash-discrepancy
**Agent 3 (Tier 3):** Run `/check-dashboard` for: nfl, amendment-accuracy, core-recon, lens

Each agent runs the dashboards sequentially within its tier.

### For `/audit-dashboard all`
Dispatch **3 parallel Agent calls** with `isolation: "worktree"`:

**Agent 1 (Tier 1):** Run `/audit-dashboard` for: batch-accuracy, recon, flex-matching, flex-disbursement
**Agent 2 (Tier 2):** Run `/audit-dashboard` for: sov, stt, cash-discrepancy
**Agent 3 (Tier 3):** Run `/audit-dashboard` for: nfl, amendment-accuracy, core-recon, lens

Each agent:
- Creates separate branches per dashboard (`audit/{slug}-{date}`)
- Runs the full 12-phase audit for each dashboard in its batch
- Creates separate PRs for each dashboard

**App launch**: Only one agent should launch the app. Tier 1 agent launches `dev.sh --no-pull`. Other agents detect the running app and reuse its ports.

---

## Collecting Results

After all 3 agents complete, produce a combined report:

### For `/check-dashboard all`
```
━━━ Dashboard Health Report ━━━

| Dashboard           | Status | Freshness | SQL     | Calculations | KPIs         |
|---------------------|--------|-----------|---------|--------------|--------------|
| batch-accuracy      | PASS   | FRESH     | 1/1 ✓   | verified     | 3/3 OK       |
| recon               | PASS   | FRESH     | 3/3 ✓   | n/a          | 2/2 OK       |
| flex-matching       | PASS   | FRESH     | 5/5 ✓   | verified     | 4/4 OK       |
| flex-disbursement   | PASS   | FRESH     | 5/5 ✓   | verified     | 4/4 OK       |
| sov                 | WARN   | FRESH     | 6/6 ✓   | verified     | 5/6 (1 warn) |
| stt                 | PASS   | FRESH     | 9/9 ✓   | verified     | 3/3 OK       |
| cash-discrepancy    | PASS   | FRESH     | 1/1 ✓   | verified     | 2/2 OK       |
| nfl                 | PASS   | FRESH     | 12/12 ✓ | verified     | 4/4 OK       |
| amendment-accuracy  | PASS   | FRESH     | 14/14 ✓ | verified     | 3/3 OK       |
| core-recon          | WARN   | FRESH     | 24/24 ✓ | verified     | 4/5 (1 warn) |
| lens                | PASS   | FRESH     | 10/10 ✓ | verified     | 3/3 OK       |

Overall: 9 PASS, 2 WARN, 0 FAIL
```

### For `/audit-dashboard all`
```
━━━ Dashboard Audit Summary ━━━

| Dashboard           | P0 | P1 | P2 | INFO | PR |
|---------------------|----|----|----|------|----|
| batch-accuracy      | 0  | 1  | 2  | 1    | #142 |
| recon               | 0  | 0  | 3  | 2    | #143 |
| flex-matching       | 0  | 1  | 1  | 0    | #144 |
| ...                 |    |    |    |      |      |
| core-recon          | 0  | 2  | 5  | 3    | #152 |

Total: 0 P0, 8 P1, 25 P2, 15 INFO across 11 dashboards
PRs created: #142 through #152
```

### Cross-Dashboard Findings

After collecting individual results, check for cross-dashboard patterns:
- Are the same upstream tables stale across multiple dashboards?
- Do IFE totals in core-recon match IFE references in nfl?
- Are there shared performance issues (same slow table across dashboards)?
- Do threshold calibrations suggest systemic shifts?

Report any cross-dashboard findings at the end of the summary.
