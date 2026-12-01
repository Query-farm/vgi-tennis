<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-tennis</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-tennis/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-tennis/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-tennis/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-tennis?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/tennis/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-tennis</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

ATP and WTA rankings, tournaments, Grand Slam finals and set-by-set match results as
ordinary DuckDB tables. WTA data comes from the WTA's own public API; ATP data and the
cross-tour scoreboards come from ESPN. The worker requires no credentials and does not
rehost or persist any dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/tennis/">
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

ATTACH 'tennis' AS tennis (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-tennis@v0.3.1 vgi-tennis'
);

-- Singles rankings are present for both the ATP and WTA.
SELECT count(DISTINCT tour) AS tours FROM tennis.main.current_rankings;

-- Each tour has exactly one player ranked first.
SELECT bool_and(n = 1) AS ok
FROM (
  SELECT tour,
  count(
    *
  ) AS n FROM tennis.main.current_rankings WHERE ranking = 1 GROUP BY tour
);

-- Every current match has an id and a known status.
SELECT coalesce(
  bool_and(
    match_id IS NOT NULL AND status IN (
      'scheduled',
      'in_progress',
      'completed',
      'retired',
      'walkover',
      'other'
    )
  ),
  true
) AS ok
FROM tennis.main.current_matches;
```

## Documentation

- **[Orchard: vgi-tennis](https://query.farm/products/orchard/connectors/tennis/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/tennis/#catalog): the full list of functions and tables with their arguments and columns.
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
