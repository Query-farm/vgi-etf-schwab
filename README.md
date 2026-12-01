<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-etf-schwab</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-etf-schwab/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-etf-schwab/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-etf-schwab/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-etf-schwab?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/etf-schwab/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-etf-schwab</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Schwab Asset Management US ETF data as DuckDB tables, over [VGI](https://query.farm/vgi/).
Two keyless base tables: **`products`**, the Schwab ETF catalog with one row per fund (ticker,
name, tracked index, Morningstar category, net assets, NAV, expense ratio, holdings count), and
**`holdings`**, each fund's current portfolio holdings, hive-partitioned by `fund_ticker`
(constituent, CUSIP, weight, quantity, market value). Schwab publishes current holdings only.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/etf-schwab/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'schwab' AS schwab (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-etf-schwab@v0.5.0 vgi-etf-schwab-worker'
);

-- The largest Schwab ETFs by net assets
SELECT ticker, fund_name, net_assets
FROM schwab.main.products
ORDER BY net_assets DESC
LIMIT 5;

-- The top holdings of the Schwab U.S. Dividend Equity ETF
SELECT name, ticker, weight_percent
FROM schwab.main.holdings
WHERE fund_ticker = 'SCHD'
ORDER BY weight_percent DESC
LIMIT 5;

-- Ten largest Schwab ETFs by net assets
SELECT ticker, fund_name, net_assets
FROM schwab.main.products
ORDER BY net_assets DESC
LIMIT 10;
```

## Documentation

- **[Orchard: vgi-etf-schwab](https://query.farm/products/orchard/connectors/etf-schwab/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/etf-schwab/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit   # unit tests (no network)
make test-sql    # haybarn SQL E2E over stdio, launch and http (offline)
make test-live   # also hits Schwab (VGI_SCHWAB_LIVE=1)
make check       # everything CI runs
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
