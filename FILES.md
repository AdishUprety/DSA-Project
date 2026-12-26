# File guide

Every file in `raw/`, how it is named and where it came from. All files were collected between 16 and 24 December 2026.

---

## 1. Match results and betting odds: Football-Data.co.uk

**Folders:** `raw/footballdata_pre14/` (2000/01 to 2013/14, 70 files) and `raw/footballdata/` (2014/15 to 2026/27, 65 files)

**Naming:** `{LEAGUE}_{SEASON}.csv`

| League code | League |
|---|---|
| `E0` | Premier League (England) |
| `SP1` | La Liga (Spain) |
| `I1` | Serie A (Italy) |
| `D1` | Bundesliga (Germany) |
| `F1` | Ligue 1 (France) |

`SEASON` is the two years squashed together: `0001` = 2000/01, `2526` = 2025/26, `2627` = 2026/27 (partial season, up to mid-December 2026).

Example: `E0_2526.csv` is the 2025/26 Premier League.

**Downloaded from:** `https://www.football-data.co.uk/mmz4281/{SEASON}/{LEAGUE}.csv` (for example `https://www.football-data.co.uk/mmz4281/2526/E0.csv`). Index page: https://www.football-data.co.uk/data.php

**Columns used:**

| Column | Meaning |
|---|---|
| `Date`, `HomeTeam`, `AwayTeam` | Match identifiers (dates mix dd/mm/yy and dd/mm/yyyy; read day first) |
| `FTHG`, `FTAG` | Full-time home and away goals |
| `HST`, `AST` | Home and away shots on target (from 2005/06; used for PDO only) |
| `PSCH`, `PSCD`, `PSCA` | Pinnacle closing odds (home, draw, away), first choice |
| `AvgCH`, `AvgCD`, `AvgCA` | Market-average closing odds, second choice |
| `B365CH`, `B365CD`, `B365CA` | Bet365 closing odds, third choice |
| `PSH`/`PSD`/`PSA`, `B365H`/`B365D`/`B365A` | Opening odds, used only if no closing odds exist |
| `BbAvH`, `BbAvD`, `BbAvA` and individual bookmaker columns | Pre-match average odds for seasons before 2012/13, when closing odds are not available |

Full column definitions: https://www.football-data.co.uk/notes.txt

---

## 2. Manager histories: Transfermarkt

**Folder:** `raw/transfermarkt/` (575 HTML files, saved pages)

| File pattern | Count | What it is |
|---|---|---|
| `staff_{CLUB_ID}_caretaker.html` | 220 | The club's list of caretaker managers ("Caretaker Manager" role) |
| `staff_{CLUB_ID}_all.html` | 220 | The club's full manager history (permanent and caretaker) |
| `league_{COMP}_{YEAR}.html` | 135 | League page for one season, used to find which clubs played in each league |

- `CLUB_ID` is Transfermarkt's own club number (for example `985` = Manchester United). It appears in the club's Transfermarkt web address.
- `COMP` is Transfermarkt's competition code: `GB1` Premier League, `ES1` La Liga, `IT1` Serie A, `L1` Bundesliga, `FR1` Ligue 1.
- `YEAR` is the year the season starts (`2006` = 2006/07).

**Pulled from:** the club "staff history" pages on https://www.transfermarkt.com.

**`raw/tm_browser_rows_2026-12-19.txt`:** manager rows copied from Transfermarkt in a browser on 19 Dec 2026, for pages the automatic download could not open (mostly rows from 1999 to 2015). Pipe-separated, no header:

`club | list (caretaker or all) | manager name | date of birth | appointed | left | matches (all competitions)`

**`raw/tm_squad_values_2004_2025.txt`:** squad market values (in € millions) by league and season from Transfermarkt. Format: blocks separated by `;`, each `COMP|YEAR:CLUB_ID=value,CLUB_ID=value,...`. Used for a side check only; not reported in the paper.

---

## 3. Team strength: Club Elo

Club Elo (http://clubelo.com) rates every European club from its results, adjusting for opponent strength, home advantage and margin of victory. Ratings came from three places, used in this order of priority by date:

**`raw/elo_alt/clubelo_snapshots_xgabora.csv`** (11 MB)
- Club Elo ratings on the 1st and 15th of each month, July 2000 onwards.
- Columns: `date`, `club`, `country`, `elo`.
- From the public GitHub dataset by xgabora ("Club Football Match Data 2000–2025").
- Main source for 2000 to 2023.

**`raw/elo_alt/clubelo_daily_tonyelhabr.csv`** (47 MB)
- Daily Club Elo rankings scraped from clubelo.com, March 2023 to January 2026.
- Columns: `Rank`, `Club`, `Country`, `Level`, `Elo`, `From`, `To`, `date`, `updated_at`.
- From the release files of https://github.com/tonyelhabr/club-rankings
- Used for 2023 to January 2026.

**`raw/clubelo_site/`**
- `pages/{YYYY-MM-DD}.html.gz` (300 files): Club Elo's ranking page for that date (`http://clubelo.com/{YYYY-MM-DD}`), saved on the 1st and 15th of each month from 1 July 2014 to 15 December 2026. Compressed HTML.
- `{YYYY-MM-DD}.html` (5 files): uncompressed copies of single dates saved during checks.
- Used for dates after the archives end (2025 to December 2026).

For each match, the analysis uses the latest rating dated before kick-off.

---

## 4. Expected goals (xG)

**`raw/understat_mirror/team_match.csv`**
- One row per team per match: `league` (EPL, La_liga, Serie_A), `season` (2014/15 to 2024/25), `team`, `date`, `home_away`, `goals_for`, `goals_against`, `xG`, `xGA`, `npxG`, `npxGA`, `xpts`, `pts` and other Understat fields.
- `source = archive` rows were rebuilt from Internet Archive (Wayback Machine) snapshots of https://understat.com; `source_snapshot` is the snapshot timestamp. `source = match dump` rows came from a match-level copy of the same data.
- Understat itself was offline for maintenance when the data was collected, which is why archived copies were used.
- Covers 3 of the 5 leagues; used for the goals-vs-xG breakdown and United's 2018/19 and 2021/22 spells.

**`raw/xgstat/man_united_2025_26_xg.csv`**
- Manchester United's 20 league matches around the January 2026 change: the 10 before (8 Nov 2025 to 4 Jan 2026) and the first 10 under the interims (from 7 Jan 2026).
- Columns: `window` (before or during), `date`, `opponent`, `venue`, `gf`, `ga`, `xg_for`, `xg_against`.
- Copied from the team match pages on https://xgstat.com (Understat data end in 2024/25).
- xgstat's xG model differs from Understat's, so compare changes, not levels, across the two.

---

## 5. Collected but not used in the final analysis

| Path | What it is | Why it is here |
|---|---|---|
| `raw/wikipedia/`, `raw/wikipedia_2000/` | Wikipedia season pages (`{YEAR}_{League}.html`, e.g. `2007_Serie_A.html`) with managerial-change tables, 2000 to 2026 | Cross-checked against Transfermarkt; the paper uses Transfermarkt's definition only |
| `raw/wiki_people/` | Wikipedia biographies of 74 managers (`{Name}.html`; `fr_` prefix = French Wikipedia) | Used to check disputed spells |
| `raw/elofootball/` | Pages from elofootball.com | Alternative Elo source, not used |
| `raw/vanours/ELO-ratings.dta` | Stata file of Elo ratings for seven Dutch clubs, 2001 onwards, from J. C. van Ours's published replication data | Explored early on, not used |

---

## Coverage at a glance

- 5 leagues × 27 seasons (2000/01 to 2026/27 so far)
- 47,414 league matches, 220 clubs, 2,626 team-seasons in the analysis (2000/01 to 2025/26)
- 351 caretaker runs → 119 with enough games → 115 with at least 3 matched controls
