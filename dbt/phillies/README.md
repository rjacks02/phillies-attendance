# dbt project: phillies

Transforms raw Phillies game, venue and weather data in PostgreSQL into a tested star schema for analysis and the Tableau dashboard. See the [project README](../../README.md) for the full pipeline.

## Layers

| Layer | Models | Materialized as |
|---|---|---|
| Staging | `stg_games`, `stg_retrosheet_games`, `stg_weather_hourly` | Views |
| Intermediate | `int_games_pregame`, `int_game_weather` | Views |
| Marts | `fct_home_games`, `dim_opponent`, `dim_date` | Tables |

- **Staging** renames, casts and parses each `raw` source table, one model per source.
- **Intermediate** adds pregame features (standings lagged with window functions to avoid leakage, rolling form and crowds, home opener and weekend flags) and per-game weather.
- **Marts** hold the star schema: `fct_home_games` (one row per ticketed home event) joined to `dim_date` and `dim_opponent`.
- **Seeds**: `teams.csv` maps team codes to league and division.

## Running

The connection is in `profiles.yml`. It uses your system user by default; set `DBT_PG_USER` and `DBT_PG_PASSWORD` to override.

```bash
uv run dbt build --profiles-dir .   # seeds, models and tests in dependency order
uv run dbt test --profiles-dir .    # tests only
```

## Tests

- `game_id` is `unique` and `not_null` in every game-level model.
- `fct_home_games.attendance` is `not_null`.
- `relationships` tests tie `fct_home_games` to `dim_date` and `dim_opponent`.
- Dimension keys are `unique` and `not_null`.
