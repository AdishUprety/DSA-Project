# footballdata_pre14/

Match results, shots and betting odds for every league match in the top five leagues, **2000/01 to 2013/14** (14 seasons × 5 leagues = 70 files).

Closing odds do not exist in these files, so seasons before 2012/13 use the pre-match market average (`BbAvH`/`BbAvD`/`BbAvA`, or the mean of the individual bookmaker columns when that is missing). Shots on target start in 2005/06.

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
