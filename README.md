# NFL Analytics

Exploring NFL team and quarterback efficiency with play-by-play data from
[nflverse](https://github.com/nflverse), using Python, pandas and matplotlib.

## Team efficiency (2026 season, through week 14)

![2026 team efficiency](figures/team_efficiency_2026.png)

Each dot is a team: **offensive EPA per play** (x) vs. **defensive EPA per play allowed** (y,
inverted so up is good). Teams in the top-right are good on both sides of the ball.

- **SF** had the best combination of offense and defense by a wide margin, ahead of **KC** and **CHI**.
- **MIN** and **SEA** had the two best defenses, despite below-average offenses.
- **DAL** had the second-best offense undone by the league's third-worst defense; **LV** allowed the most EPA/play, just ahead of **TEN**.

## Passing vs. rushing (2026 season, through week 14)

![2026 pass vs. rush EPA](figures/team_pass_vs_rush_2026.png)

Offensive EPA/play split into dropbacks (x) and designed runs (y), with both axes on the same scale.

- **Passing is more efficient:** the league averaged **+0.072** EPA per dropback vs. **−0.041** per designed run.
  Five teams ran more efficiently than they passed: **ATL, TB, IND and PIT**, plus **ARI** by just 0.02.
- **Passing separates teams:** pass EPA varies more between teams than rush EPA
  (std. dev. 0.11 vs. 0.07). **SF** had by far the best passing offense, ahead of **CIN** and **DAL**, then **DET**
  and **BUF**.
- **Run-heavy ≠ run-efficient:** pass rate has only a moderate correlation with pass efficiency so far (r = 0.36).
  PIT ran better than it passed yet had the 5th-highest pass rate.
- **Good offenses aren't reliably good at both yet** (r = 0.22 between pass and rush EPA, far weaker than a full
  season typically shows). **SF, DAL, KC and DET** lead the teams that are above average at both.

## Run direction (2026 season, through week 14)

![2026 run direction](figures/run_direction_2026.png)

Designed runs split by lane, using nflverse's run location and gap with left and right combined:
**inside** (guard gaps and middle), **off tackle** and **outside** (around the end). The left panel shows
how each team divides its carries; the right panel shows EPA per carry in each lane, colored against the
league average for that lane. Most teams have only about 40–60 off-tackle or outside carries so far, so these
cells are noisy; the ★ marks the few differences that are statistically clear.

- **Outside runs work best, but are used least:** the league averaged **+0.03** EPA per carry outside vs.
  **−0.01** off tackle and **−0.04** inside, yet only 22% of designed runs went outside (55% inside).
- **Running outside more isn't a shortcut:** teams with a higher outside share were slightly *worse* overall
  (r = −0.18). **LAC** (38% outside) and **SEA** (35%) ran outside the most; SEA had the second-worst run game
  (−0.13 per carry) and LAC the fourth-worst.
- **LA** (+0.08 per carry), **DET**, **KC** and **CAR** (+0.07) had the best run games: LA outside (+0.15, but
  on only 36 carries), DET off tackle (+0.16 on 101 carries), KC around the edge (+0.22 outside on 52) and CAR
  off tackle (+0.15 on 57). **LA** (71%) and **NO** (66%) were the most inside-heavy, followed by **BUF** and
  **NE** (64%).

## Pass/run tendencies by down (2026 season, through week 14)

![2026 pass tendency by down](figures/pass_tendency_by_down_2026.png)

Each cell shows how often a team **passed** on that down, followed by its **pass rate over expected**
relative to the league average. Pass rate over expected subtracts nflverse's `xpass`, which accounts for
distance, field position, score and time, so it reflects play-calling rather than game script. It's then
re-centered so the league average is 0 on every down. The color uses the same measure: blue passes more
than a typical team would in the same situations, orange runs more.

- **The most run-leaning 1st-down offenses** were LAC (36% pass, −14.1 points vs. league average),
  TB (−9.9), SEA (−8.9) and MIA (−7.9). CIN (67% pass, +17.6) was by far the most pass-leaning, ahead of SF (+7.7),
  CLE (+7.5) and LV (+6.4).
- **Tendencies change by down.** A team's 1st-down tendency only loosely predicts its 2nd-down tendency (r = 0.27).
- **LV** (−12.4) was the most run-heavy on 2nd down, ahead of **NYJ** (−10.7), **TEN** and **ATL** (−8.9 and −8.7).
  **MIA** was the most run-heavy on 3rd down (−12.3), well ahead of **LV** (−7.3) and **JAX** (−6.3), while **KC**
  (+7.2) was the most pass-heavy, ahead of a tight group of **MIN** (+6.0), **CIN** (+5.9) and **DAL** (+5.7).
- **Why re-center?** `xpass` is fit on all plays, including garbage time, so in the competitive situations
  analyzed here it needn't match the league's actual pass rate. So far the gap is small (about 1 point fewer
  passes than predicted on 1st and 3rd down, near zero on 2nd), but comparing to the league average keeps
  the measure fair whichever way it drifts.

## Weekly matchup mismatches

![2026 week 15 matchups](figures/matchups_2026_wk15.png)

`scripts/matchups.py` rates every team's **pass offense, rush offense, pass defense and rush defense**
(EPA/play, using only games before the target week), then scores each offense-vs-defense matchup:

> **edge** = (offense rating − league avg) + (defense rating − league avg)

A positive edge favors the offense; a negative edge favors the defense. `edge_sd` puts it in standard
deviations, so pass and rush mismatches compare fairly.

**Opponent adjustment.** Ratings come from a ridge regression fit on every play, separately for passing
and rushing: *EPA = league average + offense rating + defense rating*. Solving for all teams at once
credits each unit only for what it did beyond what its opponents usually allow or produce. The ridge
penalty (`--shrinkage`, default 200) works like adding 200 league-average plays to each team, which
pulls small early-season samples toward average. The script also prints the units whose ratings moved
most because of their schedule, and saves every rating, raw and adjusted, to `output/unit_ratings_*.csv`.

```bash
python scripts/matchups.py                          # next week with unplayed games
python scripts/matchups.py --season 2026 --week 8
python scripts/matchups.py --no-adjust              # raw per-play averages
python scripts/matchups.py --prior-weight 0.25      # blend in last season's plays
```

**Does it work?** Backtested on 2025, rating teams on prior weeks only and comparing each edge to
the game's actual EPA/play:

| Ratings | Pass r (wk 3–8) | Pass r (wk 9–18) | Rush r (wk 9–18) | Early pass error |
|---|---:|---:|---:|---:|
| Raw averages | 0.205 | 0.368 | 0.165 | 0.148 |
| Shrinkage only | 0.186 | 0.376 | 0.161 | 0.116 |
| **Opponent-adjusted + shrinkage (default)** | 0.193 | 0.373 | 0.174 | **0.115** |

Most of the gain comes from **shrinkage**. Raw early-season edges overstated real results by about 3×,
and shrinking them cut prediction error by about 22%. Opponent adjustment adds a small improvement on
top, mainly for rushing, though one season is not enough to be confident about a gain that size.
Passing mismatches remain far more predictive than rushing ones.

## Quarterbacks (2026 season, through week 14)

![2026 QB accuracy vs. production](figures/qb_epa_vs_cpoe_2026.png)

| # | QB | Team | Dropbacks | EPA/db | CPOE | Success % |
|---|---|---|---:|---:|---:|---:|
| 1 | B.Purdy | SF | 304 | +0.381 | +7.1 | 57.9 |
| 2 | J.Burrow | CIN | 434 | +0.218 | +7.5 | 54.6 |
| 3 | D.Prescott | DAL | 355 | +0.200 | +1.0 | 50.1 |
| 4 | J.Allen | BUF | 371 | +0.188 | +0.8 | 50.1 |
| 5 | C.Williams | CHI | 316 | +0.184 | +1.2 | 48.4 |
| 6 | T.Lawrence | JAX | 334 | +0.181 | +2.4 | 50.0 |
| 7 | P.Mahomes | KC | 402 | +0.176 | +0.5 | 49.8 |
| 8 | D.Maye | NE | 254 | +0.168 | +5.9 | 50.4 |
| 9 | J.Goff | DET | 348 | +0.166 | +1.1 | 50.3 |
| 10 | J.Love | GB | 374 | +0.162 | +0.5 | 45.2 |

Minimum 210 dropbacks (15 per week played). Full table: [`output/qb_stats_2026.csv`](output/qb_stats_2026.csv).
Ranked bar chart: [`figures/qb_epa_ranking_2026.png`](figures/qb_epa_ranking_2026.png).

### 3rd down and the red zone

![2026 QB 3rd-down conversion over expected](figures/qb_third_down_2026.png)

- **3rd down:** Burrow converts 50% of his 3rd-down dropbacks, **+12.2 points** above what the league
  converts at the same distances, ahead of Purdy (+10.0) and Cousins (+9.8), then Shough (+6.8).
  Rodgers (−10.7), Brissett (−8.9), Smith (−6.2) and Nix (−5.9) are at the bottom.
- **Mostly noise so far:** with 62–124 third-down dropbacks per QB, the standard error is 4.2 to 6.0 points.
  Only Burrow and Cousins are more than two standard errors above average, and only Rodgers and Brissett are
  that far below it.

![2026 QBs: red zone vs. the rest of the field](figures/qb_red_zone_2026.png)

- **Red zone vs. the rest of the field:** dropbacks inside the 20 average +0.103 EPA, about two-thirds more
  than the +0.062 elsewhere, so each QB is measured against the league average for the zone. Nine QBs are
  above average in both, Purdy (+0.59 in the red zone) and Williams (+0.35) by the most.
- **Daniels stalls inside the 20:** he's about average between the 20s but −0.39 EPA/dropback below average
  in the red zone, with 7 touchdowns on 42 red-zone dropbacks: the biggest drop-off of any QB (−0.39
  relative to his field play). Brissett (−0.32), who is below average everywhere, is next, then Allen
  (−0.30), who is +0.17 above average between the 20s but −0.14 inside them, and Maye (−0.26).
- **The other way:** Darnold, Watson and Shough are clearly below average between the 20s but above it in
  the red zone, Darnold by the most (+0.37 relative to his field play), though on only 27–49 red-zone
  dropbacks each.
- **Small samples:** red-zone dropbacks range from 27 to 66 per QB, so red-zone EPA varies between QBs
  twice as much as EPA elsewhere (std. dev. 0.22 vs. 0.11), and the two correlate only moderately
  (r = 0.43). Situational splits like these are much less stable from season to season than overall
  efficiency, so read them as what has happened, not as a skill.

Tables: [`output/qb_third_down_2026.csv`](output/qb_third_down_2026.csv),
[`output/qb_red_zone_2026.csv`](output/qb_red_zone_2026.csv).

## Using the data (Power BI, Excel, etc.)

Every table is also written to `output/latest/<name>.csv` under a name that never changes, so a dashboard
can point at the raw GitHub URL and pick up each week's update on refresh. Each file starts with `season`,
`week` and `data_through_week` columns, and `team` is a regular column. For the season tables, `week` is
the latest completed week; for `matchups` and `unit_ratings` it is the previewed week, and
`data_through_week` is the last week the ratings use.

| Table | URL |
|---|---|
| team_epa | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/team_epa.csv |
| team_pass_rush_epa | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/team_pass_rush_epa.csv |
| run_direction | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/run_direction.csv |
| pass_tendency_by_down | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/pass_tendency_by_down.csv |
| qb_stats | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/qb_stats.csv |
| qb_third_down | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/qb_third_down.csv |
| qb_red_zone | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/qb_red_zone.csv |
| matchups | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/matchups.csv |
| unit_ratings | https://raw.githubusercontent.com/girsc007/nfl-analytics/main/output/latest/unit_ratings.csv |

In Power BI: **Get Data → Web**, paste a URL, choose **Anonymous**. `run_direction` and
`pass_tendency_by_down` are long tables (one row per team and lane or down) and include league-average rows with
`team` = `NFL`; filter them out before aggregating. The dated files in `output/` (for example `team_epa_2026.csv`) are the
same data without the extra columns.

## Methodology

- **Data:** nflverse play-by-play, loaded with [`nflreadpy`](https://github.com/nflverse/nflreadpy).
- **Plays:** regular-season pass and run plays with an EPA value.
- **Garbage time removed:** only plays where the offense's win probability was 10–90%.
- **EPA (expected points added):** how much a play changed the offense's expected points.
- **QB stats** use dropbacks (passes, sacks, scrambles) and `qb_epa`, which doesn't penalize
  the QB for a receiver's fumble after the catch.
- **CPOE:** completion percentage over expected, based on throw difficulty.
- **Composite:** average of EPA/dropback and CPOE z-scores among qualified QBs.
- **3rd-down conversion:** a 3rd-down dropback where the QB's own pass or scramble gains the first
  down (touchdowns included; first downs by defensive penalty don't count). Expected conversion is the
  league rate on all 3rd-down dropbacks at the same distance (1, 2, 3, 4–5, 6–7, 8–10, 11–15, 16+ yards).
- **Red zone:** dropbacks starting at the opponent's 20 or closer, compared with the league average
  for red-zone dropbacks; everything else is compared with the league average outside the red zone.

## Project structure

```
src/nfl_analytics/
  data.py             load and filter play-by-play
  team_efficiency.py  team EPA, pass vs. rush split, and charts
  qb_stats.py         QB stats table and charts
  matchups.py         pass/rush unit ratings and matchup edges
  export.py           fixed-name copies of every table in output/latest/
  logos.py            team logos as chart markers (downloaded once, cached)
  style.py            shared chart styling
scripts/make_charts.py  regenerate every season chart and table
scripts/matchups.py     weekly matchup mismatches
notebooks/
  01_team_efficiency.ipynb
  02_qb_stats.ipynb
figures/   saved charts
output/    CSV tables (output/latest/: fixed names for dashboards)
```

## Getting started

```bash
git clone https://github.com/girsc007/nfl-analytics.git
cd nfl-analytics
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python scripts/make_charts.py                  # 2026 season to date
python scripts/make_charts.py --season 2025    # final 2025 regular season
python scripts/make_charts.py --all-plays      # keep garbage time
jupyter notebook notebooks/
```

## Ideas for next analyses

- Pass vs. rush EPA by down and field position (does running pay off near the goal line?)
- Year-over-year stability of EPA vs. CPOE for QBs
- 4th-down decision-making vs. win-probability recommendations
- Does net EPA/play predict win totals better than point differential?

Data courtesy of the nflverse project (CC-BY 4.0). Team logos are downloaded from ESPN's CDN when charts
are generated and cached in `.cache/logos/` (not committed). They're trademarks of their respective teams.
