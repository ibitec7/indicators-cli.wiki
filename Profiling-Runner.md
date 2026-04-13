# Profiling Runner (`profiling/run_profiles.py`)

This page documents how profiling is orchestrated and where artifacts go.

## Entry point

The CLI calls the profiling runner when `--profile` is passed.

You can also run it directly:

```bash
python profiling/run_profiles.py --suite all --mode cached
```

## Suites

Profiling suites are:

- `e2e`: end-to-end timing (source + calc + write)
- `source`: data fetch/convert only
- `calculation`: indicator computation only
- `write`: output writers only

## Scenarios

Scenarios are defined in `profiling/scenarios.json` (or fall back to hardcoded defaults).

Each scenario defines:

- tickers, period, timeframe
- engine (cpu/gpu)
- mode (live/cached)
- output format (for write/e2e)
- repeat count

## Outputs

All artifacts live under `profiling/results/`:

- `latest.json` / `latest.csv`: aggregate latest run results
- `<suite>_<run_id>.json` / `.csv`: suite-level summaries
- `raw/*.prof`: cProfile dumps
- `raw/<run_id>/<scenario>/<iteration>/`: computed output files (e2e/write)

Related pages:
- [[Profiling]]
- [[Profiling Artifacts]]
