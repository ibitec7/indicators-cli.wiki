# CLI Parsing

This page documents how `indicators` interprets inputs and selects its execution mode.

## Entry modes

The CLI has three mutually exclusive modes:

1. **Normal mode** (default): compute indicators and write outputs
2. **Test mode**: `--test` runs the test runner
3. **Profiling mode**: `--profile` runs profiling suites/scenarios

If neither `--test` nor `--profile` is set, at least one `TICKER` argument is required.

## Tickers input

Accepted forms:

- One or more ticker symbols: `indicators AAPL MSFT`
- A `.txt` file as the first ticker argument: `indicators tickers.txt`

The tool reads the file and splits on newlines.

## Period input

Accepted forms:

- Single value: `-p 5y`
- Comma-separated list: `-p 1y,2y,5y`
- A `.txt` file path: `-p periods.txt` (one per line)

The CLI runs the full fetch→compute→write loop for each period requested.

## Timeframe input

Accepted forms:

- Single interval string: `-t 1d`
- JSON file path: `-t timeframe.json` mapping each period to an interval

See [[Configuration & Templates]].

## Output naming input

Accepted forms:

- Single output name: `-o aapl.csv`
- Comma-separated list: `-o a.csv,b.csv,c.csv`
- A `.txt` file path: `-o outputs.txt` (one per line)

If there are fewer outputs than computed datasets, the remainder use auto-generated names.

Related pages:
- [[CLI Reference]]
- [[Pipeline]]
