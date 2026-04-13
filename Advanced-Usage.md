# Advanced Usage

## Batch tickers

Pass multiple tickers:

```bash
indicators AAPL MSFT NVDA
```

Or provide a text file with one ticker per line:

```bash
indicators tickers.txt
```

## Timeframe mapping

Use different timeframes per period:

```bash
indicators AAPL -t timeframe.json
```

See [[Configuration & Templates]] for the JSON shape.

## Multiple periods

You can provide multiple periods by passing a comma-separated list:

```bash
indicators AAPL -p 1y,2y,5y
```

## Output control

Set output directory:

```bash
indicators AAPL -d ./output
```

Set a specific output file:

```bash
indicators AAPL -o aapl.csv
```

## GPU engine

If your environment supports it, you can try GPU execution:

```bash
indicators AAPL -e gpu
```

Related pages:
- [[CLI Reference]]
- [[Output Formats]]
- [[Troubleshooting]]
