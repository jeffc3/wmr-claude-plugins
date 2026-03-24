# wmr-claude-plugins

Claude Code plugin for WMR Intelligence dashboard audit and validation.

One plugin — **`wmr-dashboard-tools`** — provides 2 skills and 1 orchestrator agent for comprehensive dashboard analysis using Trino MCP, Playwright MCP, and 4 specialized review personas.

## Install

```bash
# Register the marketplace (one-time)
/plugin marketplace add jeffc3/wmr-claude-plugins

# Install the plugin
/plugin install wmr-dashboard-tools@wmr-claude-plugins

# Verify
/reload-plugins
```

## Usage

### Quick Validation (`/check-dashboard`)

Fast health check — no app launch, no PRs, ~30s per dashboard.

```bash
# Single dashboard
/check-dashboard core-recon

# All 11 dashboards (parallel)
/check-dashboard all
```

Output:
```
## core-recon — PASS (1 warning)
- Freshness: OK (all tables current)
- SQL: 24/24 passed (slowest: 4.2s)
- Calculations: verified (0 discrepancies)
- KPIs: SLA 3-Day at 94.8% (WARNING, below 95.0% target)
```

### Full Audit (`/audit-dashboard`)

Deep production-readiness review — launches the app, runs 4 persona reviews, writes findings, creates PRs.

```bash
# Single dashboard
/audit-dashboard core-recon

# All 11 dashboards (parallel agents, one PR per dashboard)
/audit-dashboard all
```

What happens:
1. Launches `dev.sh` and waits for backend + frontend
2. Triggers data refresh via API (~5-10 min)
3. Indexes recent reconciliation-bi changes
4. Dispatches 4 parallel persona reviews:
   - **Data Analyst**: analytics coverage, missing questions, threshold calibration
   - **UX Designer**: layout, chart types, accessibility (via Playwright)
   - **Staff Engineer**: query latency, API performance, caching (via Playwright + EXPLAIN ANALYZE)
   - **Data Quality**: freshness, null rates, outliers, schema drift
5. Writes findings to `audit/{slug}-findings.md`
6. Creates PR on branch `audit/{slug}-{date}`

### Example Session

```
$ claude

> /audit-dashboard core-recon

━━━ /audit-dashboard core-recon ━━━

[1/11] Loading config...
  ✓ questions.yaml (20 questions: 11 mode-1, 9 mode-2)
  ✓ template.yaml (5 scorecard KPIs)
  ✓ 24 SQL files found across ife/, dfe/, advanced/

[2/11] Launching app...
  ✓ Backend ready on :52341 (3.2s)
  ✓ Frontend ready on :53892 (2.1s)

[3/11] Refreshing data via API...
  ✓ All 24 queries complete (total: 4m 12s)

[4/11] Indexing recon-bi changes (last 30 days)...
  ✓ 8 SQL files changed in reconciliation_incoming/
  ✓ 2 new columns found: settlement_method, processing_tier

[5-8/11] 4 persona reviews running in parallel...
  ✓ Data Analyst: 3 missing breakdowns, 2 new questions suggested
  ✓ UX Designer: chart type issue, column density issue
  ✓ Staff Engineer: LCP 3.8s, 3 sequential API calls parallelizable
  ✓ Data Quality: all tables fresh, 0.3% null in partner_name

[9/11] Writing findings → audit/core-recon-findings.md
[10/11] Cleanup — stopping dev server
[11/11] Creating PR

━━━ DONE ━━━
PR: https://github.com/Remitly/wmr-intelligence/pull/142
Summary: 2 P1, 5 P2, 3 INFO | 4 improvements applied
```

## What's Included

### Skills (2)

| Skill | Purpose |
|-------|---------|
| `check-dashboard` | Quick health check via Trino MCP — freshness, SQL execution, calculations, KPI thresholds |
| `audit-dashboard` | Full production-readiness audit — 4 personas, upstream change detection, findings + PR creation |

### Agents (1)

| Agent | Purpose |
|-------|---------|
| `dashboard-analyst` | Orchestrator for `all` mode — dispatches parallel agents across 11 dashboards in 3 tiers |

### Review Personas (4)

| Persona | Focus | Tools |
|---------|-------|-------|
| Data Analyst | Analytics coverage, missing questions, threshold calibration, upstream changes | Trino MCP |
| UX Designer | Layout, chart types, accessibility, mobile responsiveness | Playwright MCP |
| Staff Engineer | Query latency, API performance, caching, EXPLAIN ANALYZE | Playwright + Trino |
| Data Quality | Freshness, null rates, outliers, schema drift | Trino MCP |

## Dashboards Covered

All 11 WMR Intelligence dashboards:

| Dashboard | Slug | Queries |
|-----------|------|---------|
| Batch Prediction Accuracy | `batch-accuracy` | 1 |
| Recon Platform Health | `recon` | 3 |
| FLEX Matching | `flex-matching` | 5 |
| FLEX Disbursement | `flex-disbursement` | 5 |
| SOV Reconciliation | `sov` | 6 |
| STT Duplicate Detection | `stt` | 9 |
| Cash Discrepancy | `cash-discrepancy` | 1 |
| LENS Agent | `lens` | 10 |
| NFL Reporting | `nfl` | 12 |
| Amendment Accuracy | `amendment-accuracy` | 14 |
| Core Reconciliation | `core-recon` | 24 |

## Requirements

- Claude Code >= 1.0.33
- MCP servers: `jeff-mcp-trino`, `playwright` (org-managed)
- WMR Intelligence repo at `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/`
- Reconciliation-BI repo at `~/Documents/reconciliation-bi/` (for upstream change detection)
- `gh` CLI authenticated
