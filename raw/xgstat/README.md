# xgstat/

**`man_united_2025_26_xg.csv`**: Manchester United's 20 Premier League matches around the January 2026 manager change, copied from the team's match pages on https://xgstat.com. Needed because Understat data end in 2024/25.

| Column | Meaning |
|---|---|
| `window` | `before` = last 10 games before the change (8 Nov 2025 – 4 Jan 2026); `during` = first 10 under the interims Fletcher and Carrick (from 7 Jan 2026) |
| `date` | Match date (YYYY-MM-DD) |
| `opponent`, `venue` | Opponent; `H` home or `A` away |
| `gf`, `ga` | Goals for and against |
| `xg_for`, `xg_against` | xgstat's expected goals for and against |

xgstat's xG model differs from Understat's, so compare changes across spells rather than levels.
