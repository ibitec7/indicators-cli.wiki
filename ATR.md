# ATR (Average True Range)

## What it is

ATR is a rolling average of the “true range”, a volatility measure based on high/low/previous close.

## Output column

- `ATR` (uppercase in current implementation)

## True range (TR)

Typical TR definition:

\[
TR_t = max(high_t - low_t,\ |high_t - close_{t-1}|,\ |low_t - close_{t-1}|)
\]

ATR is then a rolling mean of \(TR\) over window \(N\).

## Configuration

- Config key: `atr_window`

Related pages:
- [[Indicators (Overview)]]
- [[Configuration & Templates]]
