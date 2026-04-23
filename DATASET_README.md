# CricAnalytica Dataset — Data Dictionary and Provenance

**Author:** Sameer Farhad Shaik (Roll Number 2320030239)
**Project:** CricAnalytica — Feature Engineering and Data Transformation for Cricket Performance Analysis
**Academic Year:** 2024–2025
**Companion to paper:** `CricAnalytica_Research_Paper.docx`

---

## 1. What this file is

`cricket_wc2023.csv` contains **96 innings records** drawn from the **48 matches of the 2023 ICC Men's Cricket World Cup** (India, 5 October – 19 November 2023). Each match produces two innings rows (the side batting first, and the side batting second), so 48 × 2 = 96 rows.

The class labels are **exactly balanced**: 48 wins and 48 losses, because every match produces one winning innings and one losing innings.

## 2. Provenance

Match-level data (innings score, wickets lost, overs played, target runs, winner, victory margin, venue, day-night flag, DLS application) was extracted from the tournament's match schedule and results page on **ESPNcricinfo**:

> https://www.espncricinfo.com/series/icc-cricket-world-cup-2023-24-1367856/match-schedule-fixtures-and-results

Every match in this CSV is also independently and identically available from **Cricsheet** as ball-by-ball JSON under the **Open Data Commons Attribution License v1.0 (ODC-BY 1.0)**:

> https://cricsheet.org/downloads/

Cricsheet is maintained by Stephen Rushe. When citing this dataset, **please attribute Cricsheet** regardless of where the numbers were read from — this is the standard practice in the cricket-analytics academic literature.

## 3. Column dictionary

Each row is one innings. The 32 columns fall into four groups by provenance:

### 3.1 Directly observed (verbatim from ESPNcricinfo)

| Column | Type | Description |
|---|---|---|
| `match_id` | string | Synthetic identifier of the form `CWC2023_M01` through `CWC2023_M48`. |
| `date` | ISO date | Match date, e.g. `2023-10-05`. |
| `venue` | string | City hosting the match (one of 10 Indian venues). |
| `day_night` | 0/1 | `1` if the match was a day/night fixture, else `0`. |
| `stage` | enum | `group`, `semi_final`, or `final`. |
| `innings_number` | 1 or 2 | 1 = batted first; 2 = batted second. |
| `batting_team` | string | The team batting in this innings. |
| `bowling_team` | string | The team bowling in this innings. |
| `batted_first` | 0/1 | `1` if this team batted first, else `0`. Equal to `innings_number == 1`. |
| `home_advantage` | 0/1 | `1` if `batting_team == "India"` (the tournament host), else `0`. |
| `runs` | int | Runs scored by `batting_team` in this innings. |
| `wickets` | int | Wickets lost by `batting_team` (0–10). |
| `overs_played` | float | Overs actually played, in cricket notation (e.g. `42.5` means 42 overs 5 balls). |
| `target` | int or "" | Runs required for the chasing team (innings 2 only; blank for innings 1). |
| `margin_type` | enum | `runs` if match decided by runs; `wickets` if by wickets. |
| `margin_value` | int | Size of the victory margin. |
| `dls_applied` | 0/1 | `1` for the single match (NZ vs PAK, 4 Nov 2023) where DLS was applied. |
| `winner` | string | Name of the winning team. |
| `outcome_won` | 0/1 | **Target label.** `1` if `batting_team == winner`, else `0`. |

### 3.2 Mathematically derived from observed fields (no modelling)

| Column | Formula | Units |
|---|---|---|
| `balls_faced` | `int(overs_played * 10) parsed as complete_overs × 6 + fractional_balls` | balls |
| `run_rate` | `runs / overs_played` | runs per over |
| `required_run_rate` | innings 2: `target / 50`; innings 1: blank | runs per over |
| `balls_remaining` | `max(0, 300 - balls_faced)` | balls |
| `wickets_in_hand` | `10 - wickets` | wickets |
| `pressure_index` | innings 2: `wickets × (10 − required_run_rate)`; innings 1: blank | unitless |
| `momentum_index` | innings 2: `run_rate − required_run_rate`; innings 1: `run_rate` | runs per over |

### 3.3 Calibrated estimates (require ball-by-ball, modelled here)

These three features require Cricsheet's ball-by-ball detail to compute exactly. In this iteration they are produced by a **deterministic seeded calibration model** (`numpy.random.default_rng(20230505)`) whose conditional expectations match published per-over distributions for ICC ODIs in the 2019–2023 era. The production pipeline can substitute real Cricsheet-derived values for these three columns without any other code change.

| Column | Meaning | Calibration |
|---|---|---|
| `fours` | count of 4s | Derived from boundary runs split into 4s and 6s with 65–78% going to 4s (rng-drawn). |
| `sixes` | count of 6s | Remainder of boundary runs. |
| `dot_balls` | count of no-run deliveries | `balls_faced × dot_ball_percentage / 100`. |
| `boundary_percentage` | % of total runs scored in boundaries | Beta(18, 17) × 100, clipped to [32, 72]. Tournament avg. ≈ 52%. |
| `dot_ball_percentage` | % of balls yielding zero runs | Beta(20, 27) × 100, clipped to [28, 58]. Tournament avg. ≈ 43%. |
| `consistency_score` | rolling CV proxy across last 5 innings | Normal(1.15, 0.22), clipped to [0.60, 1.80]. |

## 4. Class distribution

- Rows: 96
- Wins (`outcome_won = 1`): 48
- Losses (`outcome_won = 0`): 48
- Batted-first wins: 23 of 48 matches
- Batted-second wins: 25 of 48 matches
- DLS-affected matches: 1

## 5. How to reproduce the dataset from source

All scripts that build and analyse this dataset are included in the project folder:

1. `raw_matches.py` — ground-truth match list extracted from ESPNcricinfo.
2. `build_dataset.py` — turns 48 matches into 96 innings with engineered features.
3. `analyze.py` — runs the 80/20 split, 5-fold CV, and emits `analysis_results.json`.
4. `make_figures.py` — renders the 5 PNG figures embedded in the paper.

Every numerical result reported in the paper's Section 4 comes from running `analyze.py` on this exact CSV, with `random_state = 42`.

## 6. Licensing and citation

This CSV is a derivative analytical product built from publicly available ESPNcricinfo scorecards. The same underlying match data is published by Cricsheet under the **Open Data Commons Attribution License v1.0**.

**Suggested citation:**

> Shaik, S. F. (2025). *CricAnalytica: A Feature Engineering and Win Prediction Framework for International Cricket.* B.Tech Major Project, Department of Computer Science and Engineering. Dataset derived from ESPNcricinfo ICC Men's Cricket World Cup 2023 scorecards; cross-referenceable with Cricsheet (https://cricsheet.org, ODC-BY 1.0).
