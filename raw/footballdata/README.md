# footballdata/

Match results, shots and betting odds for every league match in the top five leagues, **2014/15 to 2026/27** (13 seasons × 5 leagues = 65 files). The 2026/27 files (`*_2627.csv`) are partial, up to mid-December 2026.

Closing odds are available here: Pinnacle (`PSCH`/`PSCD`/`PSCA`) first, then market average (`AvgCH`…), then Bet365 (`B365CH`…), then opening odds as a last resort.

## Naming

```
{LEAGUE}_{SEASON}.csv
```

| `LEAGUE` | League |
|---|---|
| `E0` | Premier League (England) |
| `SP1` | La Liga (Spain) |
| `I1` | Serie A (Italy) |
| `D1` | Bundesliga (Germany) |
| `F1` | Ligue 1 (France) |

`SEASON` = the two years' last two digits joined together: `0001` = 2000/01, `1314` = 2013/14, `2526` = 2025/26.

Example: `SP1_0708.csv` = La Liga 2007/08.

## Source

Downloaded from `https://www.football-data.co.uk/mmz4281/{SEASON}/{LEAGUE}.csv`, which is the file Football-Data.co.uk links from its data page (https://www.football-data.co.uk/data.php). Column definitions: https://www.football-data.co.uk/notes.txt

One row per match. Main columns used: `Date`, `HomeTeam`, `AwayTeam`, `FTHG`/`FTAG` (full-time goals), `HST`/`AST` (shots on target), and the odds columns (see the main `FILES.md` for the order in which odds were used). Dates mix dd/mm/yy and dd/mm/yyyy; read them day first.
