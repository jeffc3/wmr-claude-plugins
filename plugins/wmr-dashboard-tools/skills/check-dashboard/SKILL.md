---
name: check-dashboard
description: Quick validation of WMR Intelligence dashboard health — data freshness, SQL execution, calculation correctness, and KPI thresholds via Trino MCP. Use when you want a fast health check without launching the app or creating PRs. Accepts a dashboard slug or 'all'.
user-invocable: true
args: slug
---

# Check Dashboard

Quick health check for WMR Intelligence dashboards. Read-only — no app launch, no PRs, no code changes.

The argument `$ARGS` is the dashboard slug (e.g., `core-recon`, `batch-accuracy`, `nfl`) or `all`.

---

## Phase 1 — Resolve Dashboards

If `$ARGS` is `all`, read `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/dashboard.yaml` and extract all dashboard slugs. Then dispatch parallel Agent calls (up to 3) — each agent runs this same skill for a batch of slugs:
- **Tier 1**: batch-accuracy, recon, flex-matching, flex-disbursement
- **Tier 2**: sov, stt, cash-discrepancy
- **Tier 3**: nfl, amendment-accuracy, core-recon, lens

If `$ARGS` is a single slug, proceed with that slug.

---

## Phase 2 — Load Dashboard Config

Read these files from `~/Documents/MASTER_WMR_INDEX/wmr-intelligence/agents/dashboards/$ARGS/`:

1. **`questions.yaml`** — questions, SLA targets, severity thresholds
2. **`template.yaml`** — KPI definitions with target/critical/warning thresholds
3. **`skill.md`** — allowed schemas, key tables, domain glossary

Also locate SQL files:
```
~/Documents/MASTER_WMR_INDEX/wmr-intelligence/dashboards/$ARGS/backend/src/*/queries/
```

For **lens** dashboard: SQL is embedded in Python modules, not `.sql` files. Read the Python source files and extract SQL string constants.

---

## Phase 3 — Data Freshness

For each key table listed in `skill.md`, run:

```sql
SELECT
  MAX(event_date) AS latest_date,
  COUNT(*) AS recent_rows,
  MIN(event_date) AS earliest_date
FROM {schema}.{table}
WHERE event_date >= CURRENT_DATE - INTERVAL '7' DAY
```

Use `mcp__jeff-mcp-trino__query(sql=..., environment="prod")`.

**Evaluation:**
- `latest_date` = yesterday or today → FRESH
- `latest_date` = 2+ days ago → STALE (flag as warning)
- 0 rows → EMPTY (flag as critical)

Output a freshness status line per table.

---

## Phase 4 — SQL Execution

For each `.sql` file found in Phase 2:

1. Read the file content
2. If it contains `{PARAM}` placeholders, skip it (note as "parameterized, skipped")
3. Execute via `mcp__jeff-mcp-trino__query(sql=..., environment="prod")`
4. Record:
   - **Status**: pass / fail / timeout / empty
   - **Row count**: number of rows returned
   - **Execution time**: from the query response
   - **Columns**: list of column names returned

**Constraints:**
- Environment: always `"prod"`
- SELECT only — never execute INSERT/UPDATE/DELETE
- Query budget: up to 30 queries per dashboard (execute all SQL files)
- If a query times out, record it as a finding but continue with the next

---

## Phase 5 — Calculation Verification

For dashboards with match rate or percentage metrics, run independent verification.

**Match rate pattern** (IFE/DFE):
```sql
SELECT
  COUNT(*) AS total_events,
  SUM(CASE WHEN reconciled_type IN (1,2,3,4) OR matching_key IS NOT NULL THEN 1 ELSE 0 END) AS reconciled,
  ROUND(100.0 * SUM(CASE WHEN reconciled_type IN (1,2,3,4) OR matching_key IS NOT NULL THEN 1 ELSE 0 END) / NULLIF(COUNT(*), 0), 4) AS match_rate_pct
FROM {source_table}
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
  AND CAST(event_date AS DATE) >= CURRENT_DATE - INTERVAL '14' DAY
```

Compare the independently computed value against the dashboard query result from Phase 4.

**Tolerance**: 0.05% for rates, $1.00 for amounts (covers floating-point and rounding differences).

**Cross-query consistency**: If both a detail query and summary query produce totals, verify they agree.

---

## Phase 6 — KPI Threshold Check

Using `template.yaml` scorecard definitions:

For each KPI in `scorecard` and `primary_kpi`:
1. Identify the source `table` and `column` from the template
2. Find the matching query result from Phase 4
3. Extract the current value
4. Compare against `target`, `critical` thresholds from template.yaml
5. Classify:
   - Value worse than `critical` → **CRITICAL**
   - Value between `critical` and `target` → **WARNING**
   - Value at or better than `target` → **OK**

---

## Phase 7 — Output

Print a structured summary to the conversation:

```
## {slug} — {PASS|WARN|FAIL} ({N} issues)

### Freshness
- {table}: {latest_date} ({FRESH|STALE|EMPTY})

### SQL Execution: {passed}/{total} passed
- {Any failures or timeouts listed}
- Slowest: {query_name} ({time}s)

### Calculations
- {metric}: dashboard={value}%, independent={value}% (delta={value}%, {OK|DISCREPANCY})

### KPI Thresholds
- {kpi_label}: {value} ({OK|WARNING|CRITICAL}, target={target})

### Issues
- {P0/P1/P2}: {description}
```

**Overall status:**
- **PASS**: 0 critical, 0 warnings
- **WARN**: 0 critical, 1+ warnings
- **FAIL**: 1+ critical issues

---

## When Running All Dashboards

After all parallel agents complete, print a combined report card:

```
━━━ Dashboard Health Report ━━━

| Dashboard           | Status | Freshness | SQL    | Calculations | KPIs        |
|---------------------|--------|-----------|--------|--------------|-------------|
| batch-accuracy      | PASS   | FRESH     | 1/1 ✓  | verified     | 3/3 OK      |
| core-recon          | WARN   | FRESH     | 24/24 ✓| verified     | 4/5 (1 warn)|
| nfl                 | PASS   | FRESH     | 12/12 ✓| verified     | 4/4 OK      |
| ...                 |        |           |        |              |             |

Overall: 9 PASS, 2 WARN, 0 FAIL
```
