# transfermarkt/

Saved pages from https://www.transfermarkt.com (575 HTML files). These define who counts as an interim manager ("Caretaker Manager" on Transfermarkt) and confirm that control teams had no manager change.

## Naming

| Pattern | Count | Page |
|---|---|---|
| `staff_{CLUB_ID}_caretaker.html` | 220 | The club's staff history filtered to the "Caretaker Manager" role |
| `staff_{CLUB_ID}_all.html` | 220 | The club's full manager history (permanent and caretaker) |
| `league_{COMP}_{YEAR}.html` | 135 | The league's page for one season, used to list which clubs played in it |

- `CLUB_ID`: Transfermarkt's own club number (table below). It is the number in the club's Transfermarkt web address.
- `COMP`: `GB1` Premier League, `ES1` La Liga, `IT1` Serie A, `L1` Bundesliga, `FR1` Ligue 1.
- `YEAR`: the year the season starts (`league_GB1_2006.html` = Premier League 2006/07). Years run 2000 to 2026.

Examples: `staff_985_caretaker.html` = Manchester United's caretaker managers; `staff_985_all.html` = all Manchester United managers.

Some pages could not be downloaded automatically because of Transfermarkt's bot check; those rows were copied by hand into `../tm_browser_rows_2026-12-19.txt`.

## Club IDs (220 clubs)

| `CLUB_ID` | Club |
|---|---|
| `2036` | 1.FC Heidenheim 1846 |
| `2` | 1.FC Kaiserslautern |
| `3` | 1.FC Köln |
| `4` | 1.FC Nuremberg |
| `89` | 1.FC Union Berlin |
| `39` | 1.FSV Mainz 05 |
| `1147` | AC Ajaccio |
| `4102` | AC Carpi |
| `5` | AC Milan |
| `2919` | AC Monza |
| `839` | AC Perugia Calcio |
| `430` | ACF Fiorentina |
| `989` | AFC Bournemouth |
| `290` | AJ Auxerre |
| `162` | AS Monaco |
| `1159` | AS Nancy-Lorraine |
| `12` | AS Roma |
| `618` | AS Saint-Étienne |
| `1532` | Albacete Balompié |
| `1416` | Amiens SC |
| `1388` | Ancona Calcio |
| `1420` | Angers SCO |
| `10` | Arminia Bielefeld |
| `11` | Arsenal FC |
| `405` | Aston Villa |
| `800` | Atalanta BC |
| `621` | Athletic Bilbao |
| `13` | Atlético de Madrid |
| `15` | Bayer 04 Leverkusen |
| `4171` | Benevento Calcio |
| `337` | Birmingham City |
| `164` | Blackburn Rovers |
| `1181` | Blackpool FC |
| `1025` | Bologna FC 1909 |
| `16` | Borussia Dortmund |
| `18` | Borussia Mönchengladbach |
| `1148` | Brentford FC |
| `19` | Brescia Calcio (- 2025) |
| `1237` | Brighton &amp; Hove Albion |
| `1132` | Burnley FC |
| `331` | CA Osasuna |
| `1244` | CD Leganés |
| `648` | CD Tenerife |
| `1081` | CS Sedan-Ardennes |
| `1390` | Cagliari Calcio |
| `603` | Cardiff City |
| `1627` | Catania FC |
| `940` | Celta de Vigo |
| `1429` | Cesena FC |
| `358` | Charlton Athletic |
| `631` | Chelsea FC |
| `862` | Chievo Verona |
| `3524` | Clermont Foot 63 |
| `1047` | Como 1907 |
| `990` | Coventry City |
| `873` | Crystal Palace |
| `2687` | Cádiz CF |
| `993` | Córdoba CF |
| `2921` | Delfino Pescara 1936 |
| `897` | Deportivo A Coruña |
| `1108` | Deportivo Alavés |
| `22` | Derby County |
| `2969` | Dijon FCO |
| `855` | EA Guingamp |
| `1095` | ESTAC Troyes |
| `23` | Eintracht Braunschweig |
| `24` | Eintracht Frankfurt |
| `1531` | Elche CF |
| `29` | Everton FC |
| `167` | FC Augsburg |
| `131` | FC Barcelona |
| `27` | FC Bayern Munich |
| `4083` | FC Crotone |
| `749` | FC Empoli |
| `25` | FC Energie Cottbus |
| `40` | FC Girondins Bordeaux |
| `4795` | FC Ingolstadt 04 |
| `1158` | FC Lorient |
| `347` | FC Metz |
| `995` | FC Nantes |
| `33` | FC Schalke 04 |
| `750` | FC Sochaux-Montbéliard |
| `35` | FC St. Pauli |
| `415` | FC Toulouse |
| `38` | Fortuna Düsseldorf |
| `8970` | Frosinone Calcio |
| `931` | Fulham FC |
| `3558` | Gazélec Ajaccio |
| `252` | Genoa CFC |
| `3709` | Getafe CF |
| `5648` | Gimnàstic de Tarragona |
| `12321` | Girona FC |
| `16795` | Granada CF |
| `1290` | Grenoble Foot 38 |
| `41` | Hamburger SV |
| `42` | Hannover 96 |
| `276` | Hellas Verona |
| `44` | Hertha BSC |
| `269` | Holstein Kiel |
| `1110` | Huddersfield Town |
| `3008` | Hull City |
| `1027` | Human Verification |
| `1071` | Human Verification |
| `1104` | Human Verification |
| `11300` | Human Verification |
| `1423` | Human Verification |
| `2296` | Human Verification |
| `30` | Human Verification |
| `355` | Human Verification |
| `408` | Human Verification |
| `66` | Human Verification |
| `7042` | Human Verification |
| `8` | Human Verification |
| `7971` | Hércules CF |
| `46` | Inter Milan |
| `677` | Ipswich Town |
| `2580` | Istres Football Club |
| `506` | Juventus FC |
| `48` | Karlsruher SC |
| `1082` | LOSC Lille |
| `2655` | LR Vicenza |
| `738` | Le Havre AC |
| `1164` | Le Mans FC |
| `399` | Leeds United |
| `1003` | Leicester City |
| `3368` | Levante UD |
| `31` | Liverpool FC |
| `1031` | Luton Town |
| `52` | MSV Duisburg |
| `281` | Manchester City |
| `985` | Manchester United |
| `641` | Middlesbrough FC |
| `1385` | Modena FC |
| `969` | Montpellier HSC |
| `1084` | Málaga CF |
| `762` | Newcastle United |
| `1123` | Norwich City |
| `703` | Nottingham Forest |
| `6692` | Novara FC |
| `1160` | Nîmes Olympique |
| `417` | OGC Nice |
| `1041` | Olympique Lyon |
| `244` | Olympique Marseille |
| `458` | Palermo FC |
| `10004` | Paris FC |
| `583` | Paris Saint-Germain |
| `130` | Parma Calcio 1913 |
| `1408` | Piacenza Calcio 1919 |
| `4172` | Pisa Sporting Club |
| `1020` | Portsmouth FC |
| `1039` | Queens Park Rangers |
| `23826` | RB Leipzig |
| `826` | RC Lens |
| `667` | RC Strasbourg Alsace |
| `714` | RCD Espanyol Barcelona |
| `237` | RCD Mallorca |
| `630` | Racing Santander |
| `367` | Rayo Vallecano |
| `1032` | Reading FC |
| `150` | Real Betis Balompié |
| `418` | Real Madrid |
| `171` | Real Murcia CF |
| `2497` | Real Oviedo |
| `681` | Real Sociedad |
| `366` | Real Valladolid CF |
| `142` | Real Zaragoza |
| `2867` | Recreativo Huelva |
| `1386` | Reggina 1914 |
| `595` | SC Bastia |
| `60` | SC Freiburg |
| `127` | SC Paderborn 07 |
| `1533` | SD Eibar |
| `5358` | SD Huesca |
| `1162` | SM Caen |
| `2722` | SPAL |
| `398` | SS Lazio |
| `332` | SSC Bari |
| `6195` | SSC Napoli |
| `64` | SV 07 Elversberg |
| `105` | SV Darmstadt 98 |
| `86` | SV Werder Bremen |
| `368` | Sevilla FC |
| `350` | Sheffield United |
| `1387` | Siena FC |
| `180` | Southampton FC |
| `65` | SpVgg Greuther Fürth |
| `3522` | Spezia Calcio |
| `2448` | Sporting Gijón |
| `3911` | Stade Brestois 29 |
| `1421` | Stade Reims |
| `273` | Stade Rennais FC |
| `512` | Stoke City |
| `289` | Sunderland AFC |
| `2288` | Swansea City |
| `533` | TSG 1899 Hoffenheim |
| `72` | TSV 1860 Munich |
| `14171` | Thonon Évian Grand Genève FC |
| `416` | Torino FC |
| `148` | Tottenham Hotspur |
| `2251` | Treviso FBC 1993 |
| `1038` | UC Sampdoria |
| `3302` | UD Almería |
| `472` | UD Las Palmas |
| `2239` | US Cremonese |
| `1005` | US Lecce |
| `1210` | US Livorno 1915 |
| `380` | US Salernitana 1919 |
| `6574` | US Sassuolo |
| `410` | Udinese Calcio |
| `1049` | Valencia CF |
| `607` | Venezia FC |
| `79` | VfB Stuttgart |
| `80` | VfL Bochum |
| `82` | VfL Wolfsburg |
| `1050` | Villarreal CF |
| `1010` | Watford FC |
| `984` | West Bromwich Albion |
| `379` | West Ham United |
| `543` | Wolverhampton Wanderers |
| `134` | Xerez CD |
