# EuroLeague Team Performance Analytics

An end-to-end data engineering and business intelligence project analyzing
EuroLeague basketball team performance, home-court advantage, scoring
efficiency, and multi-season performance trends.

**Stack:** Python | pandas | PostgreSQL | SQL | Power BI | Tableau | DAX | Power Query

## Overview

This project collects five seasons of EuroLeague game data, transforms
raw API responses into a structured relational data model, and delivers
interactive performance analysis through Power BI and Tableau.

### Analytical Objectives

- Compare team performance across multiple seasons.
- Evaluate the relationship between scoring margins and win rates.
- Measure differences between home and away performance.
- Analyze rolling five-game performance trends.
- Identify performance patterns through interactive filtering.

## Dataset

Source: EuroLeague API, accessed through the
[euroleague-api](https://pypi.org/project/euroleague-api/) Python package.

| Metric | Value |
|---|---:|
| Seasons | 5 (2020-21 through 2024-25) |
| Unique Games | 1,616 |
| Team-Game Records | 3,232 |
| Distinct Teams | 23 |

Each game is represented by two records, one for each participating team.

## Data Pipeline

1. **Extract:** Retrieve game reports for five seasons through the API.
   Parallelize season-level requests using ThreadPoolExecutor with
   three workers.

2. **Transform:** Convert wide game reports into team-level records.
   Remove records with missing scores and calculate wins and point
   differentials.

3. **Standardize:** Resolve inconsistent historical team names by
   retaining one name per team code, prioritizing the latest season.

4. **Load:** Export the fact and dimension tables to CSV and optionally
   load them into PostgreSQL.

5. **Model:** Apply relational constraints and indexes using schema.sql.

6. **Analyze:** Use SQL queries, Power BI, and Tableau to evaluate
   team performance.

## Data Model

The project uses a star schema consisting of one fact table and two
dimension tables.

```mermaid
erDiagram
    DIM_TEAM ||--o{ FACT_TEAM_GAME : team_code
    DIM_SEASON ||--o{ FACT_TEAM_GAME : season

    DIM_TEAM {
        string team_code PK
        string team_name
    }

    DIM_SEASON {
        int season PK
        string season_label
    }

    FACT_TEAM_GAME {
        int season FK
        int gamecode
        int round
        string phase
        datetime game_date
        string team
        string team_code FK
        int pts
        string opp
        string opp_code
        int opp_pts
        string venue
        int win
        int margin
    }
```

The fact table grain is one record per team per game.

Team and season dimensions support consistent aggregation and
single-direction filtering in Power BI.

## Power BI Report

![Power BI Dashboard](powerbi-dashboard.png)

*Select a single team and season to display the rolling five-game win rate.*

The interactive Power BI report includes four KPI cards, four analytical
visualizations, and three dropdown slicers.

### Key Performance Indicators

- Total Games
- Win Rate
- Average Points Scored
- Average Point Differential

### Visualizations

- Team Win Rate Leaderboard
- Win Rate vs. Point Differential
- Home vs. Away Win Rate
- Rolling Five-Game Win Rate

### Interactive Filtering

Users can filter the report by:

- Season
- Team
- Competition Phase

All applicable measures and visualizations respond dynamically
to the selected filters.

### Power Query

Power Query was used to:

- Profile the entire imported dataset.
- Inspect column quality, distributions, and data types.
- Verify dimension key uniqueness.
- Create a composite game identifier from season and game code.
- Prepare tables for relational modeling.

### DAX Measures

| Measure | Purpose |
|---|---|
| Total Games | Count distinct games |
| Total Wins | Count winning team-game records |
| Total Losses | Count losing team-game records |
| Win Rate | Calculate the proportion of wins |
| Avg Points Scored | Calculate average points scored |
| Avg Points Allowed | Calculate average opponent points |
| Avg Point Differential | Calculate average scoring margin |
| Home Win Rate | Calculate win rate for home games |
| Away Win Rate | Calculate win rate for away games |
| Rolling Win Rate | Calculate recent five-game performance |

The rolling win rate uses the five most recent available games within
the selected filters. It requires a single team and season to avoid
combining unrelated performance histories.

## Tableau Dashboard

The original Tableau dashboard provides complementary team
performance analysis, including win rates, point differentials,
home/away splits, and historical performance trends.

![Tableau Dashboard](dashboard.png)

## SQL Analysis

Ten analysis queries in [`sql/`](sql/), progressing from aggregation to window
functions to CTEs:

1. **Win % by team and season** — `AVG(win)` over the 1/0 flag.
2. **Avg points scored & allowed** — aggregation joined to `dim_team` for names.
3. **Home vs. away splits** — conditional aggregation with `FILTER (WHERE ...)`.
4. **Season rankings** — `RANK() OVER (PARTITION BY season ORDER BY win% DESC)`.
5. **Rolling 5-game form** — `AVG(win) OVER (... ROWS BETWEEN 4 PRECEDING AND CURRENT ROW)`.
6. **Running wins & losses** — `SUM() OVER (...)` cumulative through the season.
7. **Margin swings & cumulative point differential** — `LAG(margin) OVER (...)` plus a running `SUM`.
8. **Season vs. a team's own multi-season baseline** — window `AVG` as a baseline, signed diff.
9. **Largest home-court edge** — CTE ranking teams by home-minus-away win %.
10. **Clutch performance** — win % in games decided by ≤5 points (`ABS(margin) <= 5`), filtered aggregation.

## Data Validation

The imported dataset was profiled using Power Query, including
checks for missing values, errors, data types, and distinct identifiers.

Selected Power BI calculations were independently verified using Python
against the source CSV records.

### Validation Example

Real Madrid, 2023-24 season, all competition phases:

| Metric | Python | Power BI |
|---|---:|---:|
| Total Games | 39 | 39 |
| Overall Win Rate | 79.49% | 79.5% |
| Final Rolling Win Rate | 80.0% | 80.0% |

The final five games consisted of four wins and one loss.

Interactive filtering was also tested across different teams,
seasons, and competition phases.

## Performance and Reliability Improvements

- Parallelized API requests using three worker threads.
- Standardized historical team names using stable team identifiers.
- Externalized PostgreSQL connection configuration through environment
  variables rather than hardcoded credentials.
- Added version-pinned Python dependencies.
- Created reusable DAX measures to support consistent reporting.

## Running the Project

Install dependencies:

```bash
pip install -r requirements.txt
```

Generate CSV datasets:

```bash
python ingest.py --csv-only
```

Alternatively, configure an existing PostgreSQL database and connection
URL before running the complete ingestion pipeline:

```bash
export EUROLEAGUE_PG_URL="your_postgresql_connection_url"
python ingest.py
psql -d euroleague -f schema.sql
```

## Limitations

- Analysis covers five historical seasons rather than live game data.
- Team names are standardized to the latest available season.
- Rolling performance requires a single selected team and season.
- Independent numerical validation covers selected calculations rather
  than every possible filter combination.
- Power BI source paths may require updating when refreshing the report
  on another computer.

## Disclaimer

Educational and portfolio project. Not affiliated with EuroLeague
Basketball. Source data remains subject to its respective usage terms.
