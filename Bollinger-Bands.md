# Bollinger Bands

## What it is

Bollinger Bands are an upper and lower band around a moving average, based on standard deviation.

## Output columns

- `bb_lower`
- `bb_upper`

## Formulas (typical)

For window \(N\):

- \(mid_t = SMA(close, N)\)
- \(std_t = STD(close, N)\)
- \(bb\_lower_t = mid_t - 2\cdot std_t\)
- \(bb\_upper_t = mid_t + 2\cdot std_t\)

## Configuration

- Config key: `bb_window`

## Notes

- The implementation uses a rolling mean and rolling std on `close` and a fixed multiplier of 2.

Related pages:
- [[Indicators (Overview)]]
- [[Configuration & Templates]]
