# Do Caretakers Really Take Care?

Raw data behind the paper *Do Caretakers Really Take Care? Evaluating the Interim Manager Effect in European Football*, written for the Dartmouth Sports Analytics (DSA) Sloan Research Paper Competition, December 2026.

The paper asks whether appointing an interim (caretaker) manager mid-season improves results. It compares 115 interim spells in Europe's top five men's football (soccer) leagues, 2000/01 to 2025/26, with matched teams that kept their manager, and measures results as points won relative to betting-market expectations.

## What is in this repository

Everything sits in `raw/`: the files exactly as they were downloaded or saved, before any cleaning. Every number in the paper can be rebuilt from these files.

| Folder / file | What it is | Source | Used in the paper for |
|---|---|---|---|
| `raw/footballdata_pre14/` | Match results, shots and betting odds, 2000/01 to 2013/14 (70 CSVs) | [Football-Data.co.uk](https://www.football-data.co.uk/data.php) | Expected points, POE, slump, matching, PDO |
| `raw/footballdata/` | The same, 2014/15 to 2026/27 so far (65 CSVs) | [Football-Data.co.uk](https://www.football-data.co.uk/data.php) | As above |
| `raw/transfermarkt/` | Saved club pages: manager histories and league tables (575 HTML files) | [Transfermarkt](https://www.transfermarkt.com) | Defining interim spells, checking controls had no manager change |
| `raw/tm_browser_rows_2026-12-19.txt` | Transfermarkt manager rows copied by hand where pages were blocked | Transfermarkt | Fills gaps in the spell list |
| `raw/elo_alt/` | Club Elo ratings from two public GitHub archives | [Club Elo](http://clubelo.com) via GitHub | Team strength (matching, strength groups) |
| `raw/clubelo_site/` | Club Elo website pages, twice a month, 2014 to 2026 | [clubelo.com](http://clubelo.com) | Elo for the most recent dates |
| `raw/understat_mirror/` | Match-level expected goals (xG), 2014/15 to 2024/25 | [Understat](https://understat.com) (archived pages) | Goals vs xG breakdown, United's 2018/19 and 2021/22 spells |
| `raw/xgstat/` | xG for Manchester United's 20 league games around the 2025/26 change | [xgstat.com](https://xgstat.com) | United's 2025/26 spell (Table 5) |
| `raw/tm_squad_values_2004_2025.txt` | Squad market values per club-season | Transfermarkt | Side check only, not reported |
| `raw/wikipedia/`, `raw/wikipedia_2000/`, `raw/wiki_people/` | Wikipedia season pages and manager biographies | [Wikipedia](https://en.wikipedia.org) | Cross-check only; not used in the final analysis |
| `raw/elofootball/`, `raw/vanours/` | Alternative Elo sources | elofootball.com; van Ours replication data | Explored, not used |

A full file-by-file guide, with naming conventions and column notes, is in [`FILES.md`](FILES.md). Each subfolder of `raw/` also has its own README explaining how its files are named, and `raw/transfermarkt/README.md` lists all 220 Transfermarkt club IDs.

## Key definitions

- **Interim manager:** someone Transfermarkt lists as "Caretaker Manager". Back-to-back caretakers (the next appointed within 3 days, no permanent manager in between) count as one run.
- **Valid run:** at least 3 league games under the interim and at least 5 league games earlier in the same season, with at least 3 matched controls.
- **Expected points:** 3 × P(win) + P(draw), with probabilities from normalised betting odds. **POE** = points won − expected points.
- **Slump:** average POE over the window (5 to 10 games before; 3 to 10 games during).

## Credits

Match data and odds: Football-Data.co.uk. Manager histories: Transfermarkt. Elo ratings: Club Elo (clubelo.com), with archives maintained by xgabora and Tony ElHabr. Expected goals: Understat and xgstat. All rights to the underlying data remain with these sources; this repository only collects them for research replication.

Data collected December 2026.
