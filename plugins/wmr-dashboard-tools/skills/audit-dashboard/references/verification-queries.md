# Verification Query Templates

Independent SQL patterns for verifying dashboard calculations. These queries compute metrics from raw source tables to cross-check against dashboard query results.

All queries use `environment: "prod"` via `mcp__jeff-mcp-trino__query`.

---

## Match Rate Verification

### IFE (Incoming Financial Events)
```sql
SELECT
  COUNT(*) AS total_events,
  SUM(CASE
    WHEN reconciled_type IN (1, 2, 3, 4) OR matching_key IS NOT NULL
    THEN 1 ELSE 0
  END) AS reconciled_events,
  ROUND(100.0 * SUM(CASE
    WHEN reconciled_type IN (1, 2, 3, 4) OR matching_key IS NOT NULL
    THEN 1 ELSE 0
  END) / NULLIF(COUNT(*), 0), 4) AS match_rate_pct
FROM reconciliation_incoming.incoming_financial_events
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
  AND CAST(event_date AS DATE) >= CURRENT_DATE - INTERVAL '14' DAY
```

### DFE (Disbursement Financial Events)
```sql
SELECT
  COUNT(*) AS total_events,
  SUM(CASE
    WHEN reconciled_type IN (1, 2, 3, 4) OR matching_key IS NOT NULL
    THEN 1 ELSE 0
  END) AS reconciled_events,
  ROUND(100.0 * SUM(CASE
    WHEN reconciled_type IN (1, 2, 3, 4) OR matching_key IS NOT NULL
    THEN 1 ELSE 0
  END) / NULLIF(COUNT(*), 0), 4) AS match_rate_pct
FROM reconciliation_disbursement.disbursement_financial_events
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
  AND CAST(event_date AS DATE) >= CURRENT_DATE - INTERVAL '14' DAY
```

---

## Loss Amount Verification

### QMS Loss Determination
```sql
SELECT
  SUM(CAST(loss_amount_usd AS DECIMAL(18,4))) AS total_loss_usd,
  COUNT(DISTINCT transaction_id) AS unique_transactions,
  COUNT(*) AS total_events
FROM reconciliation_queue_management.qms_loss_determination
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
```

### NFL BPS Calculation
```sql
SELECT
  SUM(nfl_amount_usd) AS total_nfl_usd,
  SUM(volume_usd) AS total_volume_usd,
  ROUND(10000.0 * SUM(nfl_amount_usd) / NULLIF(SUM(volume_usd), 0), 2) AS nfl_bps
FROM reconciliation_nfl_reporting_booked.nfl_reporting_data
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
```

---

## Aging Distribution Verification

```sql
SELECT
  CASE
    WHEN DATE_DIFF('day', CAST(event_date AS DATE), CURRENT_DATE) <= 3 THEN '0-3 days'
    WHEN DATE_DIFF('day', CAST(event_date AS DATE), CURRENT_DATE) <= 7 THEN '4-7 days'
    WHEN DATE_DIFF('day', CAST(event_date AS DATE), CURRENT_DATE) <= 14 THEN '8-14 days'
    WHEN DATE_DIFF('day', CAST(event_date AS DATE), CURRENT_DATE) <= 30 THEN '15-30 days'
    ELSE '30+ days'
  END AS age_bucket,
  COUNT(*) AS event_count,
  SUM(amount_usd) AS total_usd
FROM {unreconciled_events_table}
WHERE reconciled_type IS NULL
  AND report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
GROUP BY 1
ORDER BY 1
```

---

## SLA Compliance Verification

```sql
SELECT
  COUNT(*) AS total_events,
  SUM(CASE
    WHEN DATE_DIFF('day', CAST(event_date AS DATE), COALESCE(reconciled_date, CURRENT_DATE)) <= 3
    THEN 1 ELSE 0
  END) AS within_3d_sla,
  ROUND(100.0 * SUM(CASE
    WHEN DATE_DIFF('day', CAST(event_date AS DATE), COALESCE(reconciled_date, CURRENT_DATE)) <= 3
    THEN 1 ELSE 0
  END) / NULLIF(COUNT(*), 0), 2) AS pct_within_3d_sla
FROM {financial_events_table}
WHERE report_period >= date_format(date_trunc('month', current_date - INTERVAL '45' DAY), '%Y%m')
  AND CAST(event_date AS DATE) >= CURRENT_DATE - INTERVAL '14' DAY
```

---

## Cross-Query Consistency Checks

### Detail → Summary Reconciliation
Compare partner-level totals against executive summary:
```sql
-- Partner detail sum
SELECT SUM(total_events) AS detail_total
FROM {partner_health_query_result}

-- Executive summary total
SELECT total_events AS summary_total
FROM {executive_summary_query_result}

-- These should match
```

### IFE + DFE → Overall
If the dashboard shows an overall match rate combining IFE and DFE, verify:
```sql
SELECT
  (ife_reconciled + dfe_reconciled) AS combined_reconciled,
  (ife_total + dfe_total) AS combined_total,
  ROUND(100.0 * (ife_reconciled + dfe_reconciled) / NULLIF(ife_total + dfe_total, 0), 4) AS combined_rate
FROM (
  SELECT
    (SELECT COUNT(*) FROM ife WHERE reconciled) AS ife_reconciled,
    (SELECT COUNT(*) FROM ife) AS ife_total,
    (SELECT COUNT(*) FROM dfe WHERE reconciled) AS dfe_reconciled,
    (SELECT COUNT(*) FROM dfe) AS dfe_total
)
```

---

## Data Quality Checks

### Null Rate Analysis
```sql
SELECT
  '{column_name}' AS column_name,
  COUNT(*) AS total_rows,
  SUM(CASE WHEN {column_name} IS NULL THEN 1 ELSE 0 END) AS null_count,
  ROUND(100.0 * SUM(CASE WHEN {column_name} IS NULL THEN 1 ELSE 0 END) / COUNT(*), 2) AS null_pct
FROM {table}
WHERE event_date >= CURRENT_DATE - INTERVAL '14' DAY
```

### Outlier Detection (Z-Score)
```sql
WITH stats AS (
  SELECT
    AVG({numeric_column}) AS mean_val,
    STDDEV({numeric_column}) AS stddev_val
  FROM {table}
  WHERE event_date >= CURRENT_DATE - INTERVAL '30' DAY
)
SELECT
  t.event_date,
  t.{numeric_column},
  ABS(t.{numeric_column} - s.mean_val) / NULLIF(s.stddev_val, 0) AS z_score
FROM {table} t
CROSS JOIN stats s
WHERE event_date >= CURRENT_DATE - INTERVAL '7' DAY
  AND ABS(t.{numeric_column} - s.mean_val) / NULLIF(s.stddev_val, 0) > 3
ORDER BY z_score DESC
LIMIT 10
```

---

## Freshness Check
```sql
SELECT
  MAX(event_date) AS latest_date,
  COUNT(*) AS recent_rows,
  MIN(event_date) AS earliest_date
FROM {schema}.{table}
WHERE event_date >= CURRENT_DATE - INTERVAL '7' DAY
```

---

## Usage Notes

- Always use `environment: "prod"` for all queries
- GL amounts must be `DECIMAL(18,4)`, not `double`
- `report_period` format is `YYYYMM` (string)
- `event_type_base` is derived: strip last `_` suffix from `event_type`
- Trino doesn't support `ARRAY_AGG(DISTINCT) OVER()` — use separate GROUP BY CTE
- Tolerance: 0.05% for rates, $1.00 for amounts
