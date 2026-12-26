# clubelo_site/

Club Elo's ranking page for a given date, saved straight from the website.

| Pattern | Count | What it is |
|---|---|---|
| `pages/{YYYY-MM-DD}.html.gz` | 300 | The full ranking page at `http://clubelo.com/{YYYY-MM-DD}`, gzip-compressed. Saved for the 1st and 15th of every month from 2014-07-01 to 2026-12-15 |
| `{YYYY-MM-DD}.html` | 5 | Uncompressed single-date pages saved while checking (2025-12-01, 2026-04-04, 2026-04-17, 2026-04-30, 2026-05-03) |

Example: `pages/2021-08-01.html.gz` = every club's Elo on 1 August 2021.

Open the `.gz` files with any unzip tool, or `zcat`. Used for dates after the GitHub archives in `../elo_alt/` end (2025 to December 2026).
