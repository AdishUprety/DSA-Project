# understat_mirror/

**`team_match.csv`**: expected goals (xG) for every league match in the Premier League, La Liga and Serie A, **2014/15 to 2024/25**. One row per team per match (so two rows per match).

Understat (https://understat.com) was offline for maintenance when the data was collected, so the rows were rebuilt from archived copies of its pages.

| Column | Meaning |
|---|---|
| `source` | `archive` = rebuilt from an Internet Archive (Wayback Machine) snapshot of understat.com; `match dump` = from a match-level copy of the same data |
| `source_snapshot` | Wayback Machine snapshot timestamp (YYYYMMDDhhmmss) |
| `league` | `EPL`, `La_liga`, `Serie_A` (Understat's codes) |
| `season_start_year`, `season` | e.g. `2014`, `2014/15` |
| `team_id`, `team` | Understat's team number and name |
| `date`, `home_away` (`h`/`a`), `result` (`w`/`d`/`l`) | Match details |
| `goals_for`, `goals_against` | Goals |
| `xG`, `xGA` | Expected goals for and against |
| `npxG`, `npxGA` | Non-penalty xG for and against |
| `xpts`, `pts` | Understat's expected points and actual points |
| `deep`, `deep_allowed`, `ppda_*`, `oppda_*` | Other Understat fields (not used) |
