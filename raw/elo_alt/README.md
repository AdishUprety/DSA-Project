# elo_alt/

Club Elo ratings (http://clubelo.com) from two public GitHub archives. Club Elo rates clubs from match results, adjusting for opponent strength, home advantage and margin of victory.

| File | Contents | Dates | Source |
|---|---|---|---|
| `clubelo_snapshots_xgabora.csv` | Ratings on the 1st and 15th of every month. Columns: `date`, `club`, `country`, `elo` | July 2000 onwards | Public GitHub dataset by xgabora (Club Football Match Data 2000–2025) |
| `clubelo_daily_tonyelhabr.csv` | Daily rankings scraped from clubelo.com. Columns: `Rank`, `Club`, `Country`, `Level`, `Elo`, `From`, `To` (dates the rating was valid), `date` (scrape date), `updated_at` | March 2023 – January 2026 | Release files of https://github.com/tonyelhabr/club-rankings |

Naming: `clubelo_{type}_{archive author}.csv`. `club` / `Club` uses Club Elo's own club names (e.g. `Man United`); `country` is a three-letter code (`ENG`, `ESP`, `GER`, `ITA`, `FRA`).

The xgabora file is the main source for 2000–2023; the daily file fills 2023 to January 2026.
