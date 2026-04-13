# CLI Reference

Entry point:

```bash
indicators [TICKER ...] [OPTIONS]
```

## Arguments

- `TICKER`: one or more tickers, e.g. `AAPL MSFT NVDA`
  - You can also pass a `.txt` file containing one ticker per line.

## Options

- `-p, --period`: data period (default: `5y`)
  - Common values: `ytd`, `1y`, `2y`, `5y`, `10y`, `max`
- `-t, --timeframe`: data interval (default: `1d`)
  - Values: `1d`, `1wk`, `1mo`, `3mo` or a JSON file mapping periods to intervals
- `-f, --format`: output format (default: `csv`)
  - Values: `csv`, `parquet`, `json`, `xlsx`, `avro`
- `-o, --output`: output file name (optional)
  - May also be a `.txt` file with output names (one per line) when processing multiple results
- `-d, --dir`: output directory (optional)
- `-c, --config_json`: JSON config overriding indicator windows (optional)
- `-e, --engine`: computation engine (default: `cpu`)
  - Values: `cpu`, `gpu`
- `--test`: run test suite instead of normal calculation
- `--test-suite`: `all`, `correctness`, `integration`, `formats`, `batch`
- `--profile`: run profiling suite instead of normal calculation
- `--profile-suite`: `all`, `e2e`, `source`, `calculation`, `write`
- `--profile-mode`: `live` or `cached` (filter scenarios)
- `--profile-scenario`: run a single profiling scenario by name

## Modes

The CLI has three mutually exclusive “entry modes”:

- **Normal mode**: compute indicators (requires at least one `TICKER`)
- **Test mode**: `--test` runs the test suite
- **Profiling mode**: `--profile` runs profiling scenarios

## Common examples

Single ticker:

```bash
indicators AAPL
```

Multiple tickers:

```bash
indicators AAPL MSFT NVDA
```

Custom period/timeframe:

```bash
indicators AAPL -p 2y -t 1wk
```

Use a tickers file:

```bash
indicators tickers.txt
```

Use a custom indicators config:

```bash
indicators AAPL -c config.json
```

Run tests:

```bash
indicators --test --test-suite correctness
```

Run profiling:

```bash
indicators --profile --profile-suite e2e --profile-mode cached
```

Related pages:
- [[Configuration & Templates]]
- [[Advanced Usage]]
- [[Troubleshooting]]
- [[Profiling]]
