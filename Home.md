# Indicators CLI Wiki

Welcome to the knowledge graph for **`indicators-cli`** — a CLI that fetches historical market data and computes technical indicators using Polars, exporting enriched datasets to multiple formats.

---

## Quick Start

- [[Project Overview]] — what the tool does, what it returns, and common workflows
- [[Getting Started]] — install, verify, first run
- [[CLI Reference]] — options, flags, and examples
- [[Glossary]] — terms used across this wiki

---

## Data Source

| Page | Description |
| --- | --- |
| [[Data Source (Yahoo Finance)]] | What gets fetched, how tickers/periods/timeframes map to Yahoo Finance history |
| [[Source Data Deep Dive]] | `source_data()`: MultiIndex columns, per-ticker packages, failure modes |

---

## Pipeline

End-to-end flow from input arguments to written files.

```
Parse CLI → Fetch OHLCV → Normalize schema → Compute indicators → Write outputs
```

| Page | Description |
| --- | --- |
| [[Pipeline]] | Stage-by-stage breakdown (inputs, outputs, failure modes, performance notes) |

---

## Architecture deep dives

| Page | Description |
| --- | --- |
| [[Config Resolution]] | How defaults vs `-c` JSON merge; nested `[period][interval]` lookups |
| [[Data Shape Invariants]] | Column names, lazy vs eager, rolling nulls, case exceptions |
| [[Polars Engine]] | `collect(engine=cpu|gpu)` semantics and when GPU applies |
| [[Write Output Deep Dive]] | Path rules, `asyncio.to_thread` writers, filename quirks |

---

## Indicators

| Page | Description |
| --- | --- |
| [[Indicators (Overview)]] | Output columns, naming, and which indicators are computed |
| [[SMA]] | Simple moving average (`sma`) |
| [[EMA]] | Exponential moving average (`ema`) |
| [[MACD]] | MACD + signal + histogram (`macd`, `signal_line`, `macd_hist`) |
| [[RSI]] | Relative strength index (`rsi`) |
| [[Bollinger Bands]] | Bands (`bb_lower`, `bb_upper`) |
| [[ATR]] | Average true range (`ATR`) |
| [[OBV]] | On-balance volume (`obv`) |
| [[ROC]] | Rate of change (`roc`) |
| [[Stochastic]] | Stochastic oscillator (`K`, `D`) |

---

## Configuration & Output

| Page | Description |
| --- | --- |
| [[Configuration & Templates]] | Override indicator windows and map periods→timeframes via JSON |
| [[Config Resolution]] | Detailed rules for config keys and timeframe alignment |
| [[Output Formats]] | CSV/Parquet/JSON/XLSX/AVRO details and tradeoffs |
| [[Write Output Deep Dive]] | Exact path construction and edge cases |
| [[Advanced Usage]] | Batch tickers, multi-period runs, output naming patterns |
| [[Troubleshooting]] | Common runtime issues and fixes |

---

## Development & Internals

| Page | Description |
| --- | --- |
| [[Source Modules]] | Reference for key `src/` modules and responsibilities |
| [[Testing]] | Test suites, how they run, and how to interpret results |
| [[Profiling]] | Profiling modes, suites, artifacts |
| [[Performance]] | Practical performance guidance and bottlenecks |
| [[Developer Guide]] | Local dev setup + release flow |
| [[Docs Maintenance]] | How to keep the wiki accurate as code evolves |

---

## Canonical docs in the repo

This wiki is curated; the repo remains canonical for long or fast-changing docs:

- `README.md`
- `profiling/README.md`
