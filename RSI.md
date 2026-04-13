# RSI (Relative Strength Index)

## What it is

RSI is a momentum oscillator scaled from 0 to 100, derived from average gains and losses over a rolling window.

Intuition: it compares “how strong up moves have been” vs “how strong down moves have been” in the recent past.

## Formula (high level)

Let \( \Delta_t = close_t - close_{t-1} \).

- \(gain_t = max(\Delta_t, 0)\)
- \(loss_t = max(-\Delta_t, 0)\)
- \(avg\_gain = SMA(gain, N)\)
- \(avg\_loss = SMA(loss, N)\)
- \(RS = avg\_gain / avg\_loss\)
- \(RSI = 100 - 100 / (1 + RS)\)

## Output column

- `rsi`

## Configuration

- Config key: `rsi_window`
- Window is selected by **period** + **timeframe** (see [[Configuration & Templates]])

## Notes

- Common interpretation: RSI > 70 “overbought”, RSI < 30 “oversold” (heuristic, not a rule).
- Edge case: when average loss is 0, the implementation clips the denominator to avoid division-by-zero.

Related pages:
- [[Indicators (Overview)]]
- [[Configuration & Templates]]
