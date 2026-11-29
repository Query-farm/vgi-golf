# Changelog

All notable changes to this project are documented here.

## 0.3.1 (2026-11-29)

- Docker image: the `vgi` user gets a writable home (`/home/vgi`, `HOME` set explicitly) instead of
  the root-owned `/app`. The worker writes state under `$HOME/.local`, so every query in the
  published image failed with `PermissionError: '/app/.local'` (Orchard hosted mode included).
  The image still runs as the non-root `vgi` user.

## 0.3.0 (2026-11-25)

- Speaks VGI protocol 3.4: require vgi-python `>=0.55.1,<0.56`; uv.lock re-locked. This release
  needs Haybarn 2.0.1 (or stock DuckDB 2.0 with `INSTALL vgi FROM query_farm`): Haybarn 2.0.0
  loads a 3.3 `vgi` extension that cannot attach it.
- SQL tests run on haybarn-unittest 2.0.1rc3 (CI and Makefile).
- `serve` extra includes `vgi-python[http,oauth]`; the Docker image installs it, so the image runs in
  Orchard hosted mode (`VGI_ORCHARD_HOSTED=1` with VGI_JWT_ISSUER, VGI_JWT_AUDIENCE,
  VGI_JWT_JWKS_URI and VGI_SIGNING_KEY). The Docker HEALTHCHECK uses `HEAD /health`, which
  stays anonymous in hosted mode.

## 0.2.2 (2026-11-16)

- Bump vgi-python to 0.52.2.
- Move to Python 3.14: `requires-python >=3.14`, CI, the Docker image and lint tooling target 3.14.
- CI runs the SQL tests through the starter's `ci/run-integration.sh` over stdio, launch and HTTP.

## [Unreleased]

## [0.2.1]

- Docs link to ESPN Golf, the Official World Golf Ranking and ESPN's terms: the
  catalog's documentation gains a Sources and references section (vgi-lint
  VGI183).
- The schema documentation gives an overview of the worker instead of listing its
  functions (vgi-lint VGI173); per-function guidance lives on each function's own docs.

## [0.2.0]

- Port to VGI protocol 3.3 (vgi-python 0.51). Requires the current VGI DuckDB
  extension; 3.2 extensions are incompatible. No SQL surface changes: the
  `all_*` scan functions stay public.

## [0.1.0]

- Initial release for VGI protocol 3.2 (vgi-python 0.50) and vgi-lint-check 2.2.0.
- Current tables: `tours`, `current_leaderboard`, `current_schedule`,
  `current_player_stats` and `current_world_rankings`.
- Functions: `leaderboard()`, `schedule()`, `player_scorecard()`, `course_holes()`,
  `season_player_stats()`, `player()` and `world_rankings()` across the PGA Tour,
  DP World Tour, LIV Golf, LPGA Tour, PGA Tour Champions and Korn Ferry Tour.
- Honest User-Agent, bounded retries with `Retry-After`, redirect following, a
  bounded in-process response cache with politeness floors, and overridable base
  URLs for hermetic tests.
- Playoff handling: `schedule()` reports the regulation winning score (ESPN's
  season scoreboard folds playoff holes into many winners' scores) plus a
  `playoff` flag, and leaderboards carry `in_playoff`.
- Season statistics emit `NULL`, not ESPN's placeholder zeros, for golfers
  without measured rounds; OWGR "not ranked" history ranks (0) become `NULL`.
- Hermetic Haybarn end-to-end test over recorded fixtures, opt-in live tests, and
  agent-simulation tasks graded by reference SQL or `check_sql`.
