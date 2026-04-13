# Data Source (Yahoo Finance)

`indicators-cli` fetches historical market data from **Yahoo Finance** using the `yfinance` Python library.

## What is fetched

For each request, the tool retrieves a historical time series with (typical) columns:

- Date
- Open
- High
- Low
- Close
- Volume
- Dividends
- Stock Splits

Those columns are then normalized to lowercase for downstream computations.

## How period and timeframe map

- `--period` is passed as the history `period` (e.g. `1y`, `2y`, `5y`, `max`)
- `--timeframe` is passed as the history `interval` (e.g. `1d`, `1wk`, `1mo`, `3mo`)

If `--timeframe` points to a JSON file, the tool uses the mapping:

`interval = timeframe_json[period]`

See [[Configuration & Templates]].

## Ticker handling

- The tool requests data for all tickers and then validates per-ticker availability.
- If a ticker has no `Close` column in the returned history, it is skipped.

## Practical tips

- Coarser intervals (`1wk`, `1mo`, `3mo`) are faster and smaller for long periods.
- If you see intermittent failures, retry later—availability is upstream-dependent.

Related pages:
- [[Pipeline]]
- [[Troubleshooting]]
