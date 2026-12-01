<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-golf</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-golf/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-golf/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-golf/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-golf?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/golf/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-golf</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

`vgi-golf` fetches golf data on demand and reformats the responses as typed
Arrow data for SQL: leaderboards, schedules, scorecards, season statistics and
world rankings. It covers six tours: the PGA Tour (majors included), DP World Tour,
LIV Golf, LPGA Tour, PGA Tour Champions and Korn Ferry Tour, plus the men's
Official World Golf Ranking. It needs no credentials, and it does not rehost or
store any dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/golf/">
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

ATTACH 'golf' AS golf (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-golf@v0.3.1 vgi-golf'
);

-- The catalog covers six tours.
SELECT count(*) AS tours FROM golf.main.tours;

-- Rory McIlroy won the 2026 Masters at 12 under par.
SELECT player_name, score_to_par
FROM golf.main.leaderboard(event_id := 401811941)
WHERE sort_order = 1;

-- Scottie Scheffler's 2026 Masters hole scores sum to his round totals.
SELECT bool_and(total = round_strokes) AS consistent
FROM (
  SELECT round,
  sum(strokes) AS total,
  any_value(round_strokes) AS round_strokes FROM golf.main.player_scorecard(
    401811941,
    9478
  ) GROUP BY round
);
```

## Documentation

- **[Orchard: vgi-golf](https://query.farm/products/orchard/connectors/golf/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/golf/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
