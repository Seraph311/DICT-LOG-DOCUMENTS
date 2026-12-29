# Forecast Algorithm

Source: `se/backend/src/forecast.js`; route: `GET /api/forecast`
(`se/backend/src/routes/forecast.js`). The API requires an administrator session.
The dashboard UI requests only `granularity=week`; the API supports `week` and
`month`.

## Input data

The route queries non-voided visitor logs:

```sql
SELECT visit_date::text AS day, count(*)::int AS count
FROM visitor_logs
WHERE voided = false
GROUP BY visit_date
ORDER BY visit_date
```

Only dates with at least one active visit appear. There is no date-range filter; the
full history is used.

`calculateForecast({ daily, granularity })` accepts `daily` as an array of
`{ day: 'YYYY-MM-DD', count }`.

## Period construction

- **Week:** each date is assigned to the Monday of its week (`YYYY-MM-DD`), and
  counts within that week are summed. Period keys are sorted lexically.
- **Month:** each date is assigned to `YYYY-MM`, and counts are summed.
- `nextPeriod` advances by 7 days for weeks or 1 calendar month for months.
- Because only observed dates are returned by SQL, weeks or months with zero visits
  are not represented as zero-count periods. This affects period counts and history
  thresholds and is recorded as a limitation in the issues document.

## Model parameters

| Granularity | Minimum observed periods | Holdout periods | Moving-average window |
| --- | ---: | ---: | ---: |
| `week` | 8 | 4 | 4 |
| `month` | 4 | 2 | 3 |

If `periods.length < minimumHistory`, the function returns the observed periods, an
empty `forecast`, empty `heldOut`, null metrics (`mae`/`mape` for model and naive),
and a note stating how many periods are needed.

## Prediction

### Moving-average base

For any target period, the base level is the mean of the last `window` values in
the supplied history. During holdout evaluation, each prediction is appended to the
history before predicting the next held-out period (recursive multi-step forecast).

### Monthly

The monthly forecast equals the moving-average base directly.

### Weekly

Weekly prediction applies a weekday seasonality factor:

1. Compute `seasonalIndexes(daily)` from a daily list:
   - For each day-of-week (0 = Sunday … 6 = Saturday), average the counts of all
     observed dates falling on that weekday.
   - Compute the overall average daily count across all observed dates.
   - Index = weekday average / overall daily average; weekdays with no observed
     dates or an all-zero history get index `1`.
2. For the target period's Monday, sum the seasonal indexes of the seven days
   starting at that Monday (wrapping modulo 7).
3. Forecast = `(base / 7) * seasonalTotal`.

For held-out predictions, `fitDaily` contains only dates strictly before the first
held-out period. For the future forecast, the function uses all observed periods and
all observed dates.

## Holdout evaluation and baseline

- The last `holdoutSize` periods are held out; the earlier periods form the fit
  set (`fitPeriods`). `fitDaily` contains dates before the first held-out period's
  start key.
- The model predicts held-out periods recursively, starting from the fit period
  history.
- The **naive baseline** repeats the last fit period's count for every held-out
  period.
- Metrics:
  - **MAE** = mean of `|actual - predicted|` over held-out periods.
  - **MAPE** = mean of `|actual - predicted| / actual` over held-out periods with
    non-zero actuals, multiplied by 100; `null` if every actual is zero.
- The future forecast is computed for the period after the last observed period
  using all observed counts and all daily data.

## JSON response

```json
{
  "observed": [{ "period": "YYYY-MM-DD or YYYY-MM", "count": 12 }],
  "forecast": [
    { "period": "…", "count": 10.5, "actual": 9, "type": "held-out" },
    { "period": "…", "count": 11.2, "actual": null, "type": "future" }
  ],
  "heldOut": [{ "period": "…", "count": 9 }],
  "metrics": {
    "model": { "mae": 1.23, "mape": 12.34 },
    "naive": { "mae": 2.34, "mape": 19.87 }
  },
  "note": "Accuracy depends on the amount of history available."
}
```

`forecast` contains one held-out entry per holdout period followed by one future
entry. `count` values may be fractional (the UI rounds only for display where
applicable; charts show the numeric values).

## Verification

- `se/tests/verification/verify-forecast.js` uses a hand-computed weekly example to
  verify recursive predictions, MAE/MAPE values, and the MAPE zero-actual rule.
  It passed on 2026-12-29 and historically on 2026-11-25.
- The 2026-11-25 historical test record lists seeded-data metrics (Week model MAE
  2.8936, MAPE 21.4486%, naive MAE 2.7500, MAPE 24.8529%; Month model MAE 10.8333,
  MAPE 33.7302%, naive MAE 14.0000, MAPE 42.8571%). These depend on the seeded
  dataset of that date and are not a claim about deployment accuracy.
