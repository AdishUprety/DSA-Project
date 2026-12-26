# raw/

Every file here is exactly as downloaded or saved, before any cleaning. Each subfolder has its own README explaining how its files are named.

| Subfolder / file | Contents | Source |
|---|---|---|
| `footballdata_pre14/` | Match results and odds, 2000/01–2013/14 | Football-Data.co.uk |
| `footballdata/` | Match results and odds, 2014/15–2026/27 | Football-Data.co.uk |
| `transfermarkt/` | Manager histories and league pages | Transfermarkt |
| `elo_alt/` | Club Elo ratings from two GitHub archives | Club Elo (via xgabora, Tony ElHabr) |
| `clubelo_site/` | Club Elo ranking pages by date | clubelo.com |
| `understat_mirror/` | Match xG, 2014/15–2024/25 | Understat (archived pages) |
| `xgstat/` | Man United xG, 2025/26 | xgstat.com |
| `wikipedia/`, `wikipedia_2000/`, `wiki_people/` | Season pages and manager biographies (not used in final analysis) | Wikipedia |
| `elofootball/`, `vanours/` | Alternative Elo sources (not used) | elofootball.com, van Ours replication data |

## Loose files in this folder

**`tm_browser_rows_2026-12-19.txt`**: Transfermarkt manager rows copied by hand in a browser on 19 December 2026, for pages the automatic download could not open (mostly rows from 1999 to 2015). Pipe-separated, no header row:

```
club | list | manager | date of birth | appointed | left | matches (all competitions)
```

- `club` uses Football-Data's team name.
- `list` is `caretaker` (the club's caretaker list) or `all` (full manager history).
- Dates are dd/mm/yyyy.

**`tm_squad_values_2004_2025.txt`**: Transfermarkt squad market values (€ millions). One long line of blocks separated by `;`, each:

```
COMP|YEAR:CLUB_ID=value,CLUB_ID=value,...
```

`COMP` and `CLUB_ID` follow the codes in `transfermarkt/README.md`; `YEAR` is the season's start year. Used for a side check only.
