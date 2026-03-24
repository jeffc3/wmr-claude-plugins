---
name: audit-dashboard
description: Deep production-readiness audit for WMR Intelligence dashboards. Launches the app, runs 4-persona review (Data Analyst, UX Designer, Staff Engineer, Data Quality), indexes upstream recon-bi changes, writes findings to markdown, and creates a PR with improvements. Use when you want to get a dashboard to production quality or discover analytics gaps.
user-invocable: true
args: slug
---

# Audit Dashboard

Deep production-readiness audit for WMR Intelligence dashboards. Launches the app, runs 4 specialized persona reviews in parallel, writes findings, and creates a PR with improvements.

The argument `$ARGS` is the dashboard slug (e.g., `core-recon`, `batch-accuracy`, `nfl`) or `all`.

---

## Phase 1 — Resolve Dashboards & Load Config

### If `$ARGS` is `all`
Read `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/dashboard.yaml` and extract all 11 slugs. Dispatch parallel Agent calls (up to 3, using `isolation: "worktree"`) — each agent runs this skill for a batch:
- **Tier 1**: batch-accuracy, recon, flex-matching, flex-disbursement
- **Tier 2**: sov, stt, cash-discrepancy
- **Tier 3**: nfl, amendment-accuracy, core-recon, lens

### Load Config
Read from `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/agents/dashboards/$ARGS/`:
1. **`questions.yaml`** — questions, SLA targets, severity thresholds, mode 1/2 classification
2. **`template.yaml`** — KPI definitions, scorecard thresholds, finding/action rules
3. **`skill.md`** — allowed schemas, key tables, glossary, pre-loaded queries table
4. **`narrative.md`** — severity rules, output format
5. **`personality.md`** — analyst voice and domain framing

Locate SQL files:
```
~/Documents/MASTER_WMR_INDEX/wmr-intelligence/dashboards/$ARGS/backend/src/*/queries/
```

For **lens**: SQL is in Python modules — extract SQL string constants from `.py` files.

Print progress:
```
[1/11] Loading config...
  ✓ questions.yaml ({N} questions: {M} mode-1, {K} mode-2)
  ✓ template.yaml ({N} scorecard KPIs)
  ✓ skill.md ({N} schemas, {M} key tables)
  ✓ {N} SQL files found
```

---

## Phase 2 — Launch App

Start the WMR Intelligence dev server:

```bash
cd ~/Documents/MASTER_WMR_INDEX/wmr-intelligence && ./scripts/dev.sh --no-pull &
```

- `--no-pull` avoids switching branches
- Capture backend and frontend ports from stdout or detect via `lsof`
- Wait for both servers to respond (poll health endpoints)
- If app is already running (check `.dev.pids`), detect and reuse existing ports

```
[2/11] Launching app...
  ✓ Backend ready on :{port} ({time}s)
  ✓ Frontend ready on :{port} ({time}s)
```

---

## Phase 3 — Data Refresh via API

Trigger real data refresh through the app's pipeline:

```bash
curl -s -X POST http://localhost:{backend_port}/api/pipeline/run \
  -H 'Content-Type: application/json' \
  -d '{"slugs": ["$ARGS"]}'
```

Monitor until complete (can take up to ~10 min). Record per-query status, timing, row counts.

**Also** run independent Trino freshness checks for each key table in skill.md:
```sql
SELECT MAX(event_date) AS latest_date, COUNT(*) AS recent_rows
FROM {schema}.{table}
WHERE event_date >= CURRENT_DATE - INTERVAL '7' DAY
```

Use `mcp__jeff-mcp-trino__query(environment="prod")`.

```
[3/11] Refreshing data via API...
  ▸ POST /api/pipeline/run {"slugs": ["$ARGS"]}
  ✓ All {N} queries complete (total: {time}, slowest: {query} {time}s)
```

---

## Phase 4 — Reconciliation-BI Change Index

Index recent upstream changes in reconciliation-bi that may affect this dashboard.

### 4a. Detect recent changes
```bash
git -C ~/Documents/reconciliation-bi log --oneline --since="30 days ago" --name-only -- src/main/resources/sql/
```

### 4b. Map changes to this dashboard
Using the schemas from `skill.md`, identify which changed SQL modules are relevant:
- `reconciliation_incoming/` → core-recon, flex-matching
- `reconciliation_disbursement/` → core-recon, flex-disbursement
- `reconciliation_nfl_reporting_booked/` → nfl
- `reconciliation_queue_management/` → nfl (downstream)
- `reconciliation_analytics/` → multiple dashboards

### 4c. Diff analysis
For each relevant changed file:
- Check for **new columns** the dashboard doesn't SELECT yet
- Check for **filter changes** that may affect results
- Check for **new views/tables** the dashboard could leverage

### 4d. BI library discovery
```
mcp__jeff-mcp-trino__list_sql_queries(schema="{each schema from skill.md}")
```

Compare available BI library queries against what the dashboard actually uses. Flag unused queries that could add analytics value.

```
[4/11] Indexing recon-bi changes (last 30 days)...
  ✓ {N} SQL files changed in {modules}
  ✓ {N} new columns found
  ! {any breaking changes}
```

---

## Phase 5 — Dispatch 4 Persona Reviews

Launch 4 parallel Agent calls, each with a specialized prompt:

### Data Analyst Agent
**Focus**: Analytics coverage, missing questions, threshold calibration

Prompt context: questions.yaml, template.yaml, skill.md, personality.md, BI library discoveries from Phase 4

Tasks:
- For each question in questions.yaml, evaluate: is the data_source appropriate? Are the analyzers complete?
- Are there dimensions in the key tables (discovered via `describe_table`) not currently used in any question?
- Based on BI library queries found in Phase 4c, suggest new questions the dashboard should answer
- For mode 1 questions, does the pre-computed data actually answer the question well?
- Check threshold calibration: query last 30 days of KPI values and compare against targets. Are targets realistic?
- Check cross-dashboard linkages: does this dashboard's data connect to others?
- Use `mcp__jeff-mcp-trino__describe_table` and `sample_table` to discover available columns

### UX Designer Agent
**Focus**: Layout, chart types, information hierarchy, accessibility

Prompt context: frontend component structure, Playwright access to running app

Tasks:
- `browser_navigate` to `http://localhost:{frontend_port}/dashboards/$ARGS`
- `browser_snapshot` — full accessibility tree
- For every chart, card, metric, table on the page:
  - Is the chart type appropriate for the data shape?
  - Are axes labeled? Units clear? Titles descriptive?
  - Is the most important KPI prominently placed (above the fold)?
  - Visual clutter assessment: too many charts? competing colors?
- `browser_resize` to mobile viewport — check responsive behavior
- Accessibility: ARIA labels, color contrast, keyboard navigation
- `browser_take_screenshot` at desktop and mobile viewports

### Staff Engineer Agent
**Focus**: Performance, latency, caching, error handling

Prompt context: backend router code, Playwright access, Trino EXPLAIN

Tasks:
- `browser_navigate` to the dashboard, then:
  - `browser_network_requests` — profile every API call (TTFB, payload size, waterfall vs parallel)
  - `browser_console_messages` — check for JS errors, warnings, deprecations
  - `browser_evaluate` — measure LCP, React re-render counts, memory usage
- Run `EXPLAIN ANALYZE` on the 3 slowest queries from Phase 3 via Trino MCP
  - Identify full table scans, missing partition pruning, expensive JOINs
- Check caching: hit the same API endpoint twice, compare response times
- Read the dashboard's router file to check error boundary coverage

### Data Quality Agent
**Focus**: Completeness, outliers, schema drift

Prompt context: skill.md tables, upstream recon-bi schema

Tasks:
- For each key table, run null rate analysis:
  ```sql
  SELECT
    '{column}' AS col,
    COUNT(*) AS total,
    SUM(CASE WHEN {column} IS NULL THEN 1 ELSE 0 END) AS null_count,
    ROUND(100.0 * SUM(CASE WHEN {column} IS NULL THEN 1 ELSE 0 END) / COUNT(*), 2) AS null_pct
  FROM {table}
  WHERE event_date >= CURRENT_DATE - INTERVAL '14' DAY
  ```
- Use `mcp__jeff-mcp-trino__summarize_results` for column statistics
- Run `describe_table` on upstream tables and compare schemas to what dashboard queries expect
- Check for outliers: z-score > 3 on key numeric columns
- Verify partition health: are all expected date partitions present?

```
[5/11] Dispatching 4 persona reviews...
  → Data Analyst: analyzing {N} queries, {M} questions, recon-bi changes...
  → UX Designer: analyzing dashboard layout, charts, accessibility...
  → Staff Engineer: profiling API latency, query plans, caching...
  → Data Quality: checking freshness, completeness, schema drift...
```

---

## Phase 6 — Calculation Verification

Run independent verification SQL for key metrics. See `references/verification-queries.md` for templates.

**Match rate verification**:
```sql
SELECT
  COUNT(*) AS total,
  SUM(CASE WHEN reconciled_type IN (1,2,3,4) OR matching_key IS NOT NULL THEN 1 ELSE 0 END) AS reconciled,
  ROUND(100.0 * SUM(...) / NULLIF(COUNT(*), 0), 4) AS match_rate_pct
FROM {source_table}
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
```

**Cross-query consistency**: detail totals should sum to executive summary.

Tolerance: 0.05% for rates, $1.00 for amounts.

```
[6/11] Calculation verification...
  ✓ {metric}: {value}% (independent: {value}%, delta: {delta}% {OK|DISCREPANCY})
```

---

## Phase 7 — KPI Threshold Check

Using `template.yaml` scorecard + primary_kpi definitions:

For each KPI, extract the current value from Phase 3 results and classify:
- Value worse than `critical` → **CRITICAL**
- Value between `critical` and `target` → **WARNING**
- Value at or better than `target` → **OK**

```
[7/11] KPI threshold check...
  ✓ {kpi_label}: {value} ({OK|WARNING|CRITICAL})
```

---

## Phase 8 — Collect Persona Results

Wait for all 4 persona agents to complete. Merge their findings into a unified report.

```
[8/11] Persona reviews complete
  ✓ Data Analyst: {N} findings
  ✓ UX Designer: {N} findings
  ✓ Staff Engineer: {N} findings
  ✓ Data Quality: {N} findings
```

---

## Phase 9 — Write Findings

Write to `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/audit/$ARGS-findings.md`:

```markdown
# {Dashboard Name} — Audit Report
**Date**: {today}  **Personas**: Data Analyst, UX Designer, Staff Engineer, Data Quality

---

## Data Analyst Findings
### Analytics Coverage
- {priority}: {finding}

### Suggested New Questions
- "{question text}" (data available in {table})

### Upstream Changes (recon-bi)
- {module} added {column} ({date}) → {recommendation}

### Threshold Recommendations
- {kpi} target={target} but 30d avg={actual} → {recommendation}

### Calculation Verification: {PASS|FAIL}

---

## UX Designer Findings
### Layout & Hierarchy
- {priority}: {finding}

### Chart Types
- {priority}: {finding}

### Accessibility
- {priority}: {finding}

---

## Staff Engineer Findings
### Query Performance
- {priority}: {query} — {time}s, EXPLAIN shows {issue} → {fix}

### API & Frontend Performance
- LCP: {time}s (target < 2.5s)
- {priority}: {finding}

### Caching
- {finding}

---

## Data Quality Findings
### Freshness
- {table}: {date} ({status})

### Completeness
- {priority}: {column} is NULL for {pct}% → {recommendation}

### Schema Drift
- {finding or "None detected ✓"}

---

## Improvements Applied
1. {description of each code change made}
```

---

## Phase 10 — Apply Improvements

For each P0 and P1 finding that has a concrete code fix:

1. **SQL performance**: Add partition pruning, optimize JOINs, fix full table scans
2. **Missing analytics**: Add new columns to SELECT, add new questions to questions.yaml
3. **Frontend fixes**: Parallelize sequential API calls, fix chart types
4. **Threshold updates**: Only if Data Analyst recommends and evidence supports it

Do NOT auto-fix:
- Threshold values without clear justification
- UX layout changes (note in findings only — these need design review)
- Schema changes to upstream tables

```
[9/11] Applying improvements...
  ✓ {N} code changes applied
```

---

## Phase 11 — Cleanup App

Kill the backend/frontend processes:
```bash
if [ -f ~/Documents/MASTER_WMR_INDEX/wmr-intelligence/.dev.pids ]; then
  while read -r pid; do kill "$pid" 2>/dev/null; done < .dev.pids
  rm .dev.pids
fi
```

```
[10/11] Cleanup — stopping dev server
```

---

## Phase 12 — Create PR

```bash
cd ~/Documents/MASTER_WMR_INDEX/wmr-intelligence
git checkout -b "audit/$ARGS-$(date +%Y-%m-%d)"
git add audit/$ARGS-findings.md
git add -A  # include any SQL/config improvements
git commit -m "audit($ARGS): production readiness review $(date +%Y-%m-%d)"
git push -u origin "audit/$ARGS-$(date +%Y-%m-%d)"
```

Create PR:
```bash
gh pr create --title "audit($ARGS): production readiness review" --body "$(cat <<'EOF'
## Summary
- 4-persona production readiness audit of the **$ARGS** dashboard
- See `audit/$ARGS-findings.md` for full report

## Findings
{summary of P0/P1/P2 counts}

## Improvements Applied
{list of code changes}

## Personas
- Data Analyst: analytics coverage, threshold calibration, upstream changes
- UX Designer: layout, chart types, accessibility
- Staff Engineer: query performance, API latency, caching
- Data Quality: freshness, completeness, schema drift

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

```
[11/11] Creating PR on branch audit/$ARGS-{date}
  PR: {url}

━━━ DONE ━━━
Summary: {P0} critical, {P1} high, {P2} medium, {INFO} info | {N} improvements applied
```
