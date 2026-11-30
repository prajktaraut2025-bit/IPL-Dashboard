# IPL Analytics Dashboard (2008–2026)

An interactive dashboard that explores every Indian Premier League match from the first season to the 2026 final.

**Live dashboard:** https://prajktaraut2025-bit.github.io/IPL-Dashboard/ipl_dashboard.html

## Questions it answers
- How have scores changed over the seasons?
- Is it easier to win by chasing or by defending?
- Does winning the toss matter?
- Which teams, batters, bowlers and venues stand out?

## Features
- Filter by season range and team; every chart updates together
- Click a bar to drill into a season or a team
- Top batters (runs, sixes, strike rate) and top bowlers (wickets, economy)
- Venue table with average first-innings score and chasing win rate

## Data
- Source: Cricsheet ball-by-ball data (cricsheet.org), 1,243 matches
- Cleaning: merged renamed franchises (e.g. Delhi Daredevils into Delhi Capitals), grouped seasons by calendar year, excluded no-result matches from win rates, excluded run outs from bowlers' wickets

## Findings
- Average first-innings scores rose from about 161 in 2008 to about 193 in 2026.
- Teams batting second won about 55% of decided matches, so chasing has a small edge.
- Toss winners won about 52% of matches, so the toss matters only slightly.
- Mumbai Indians (155), Chennai Super Kings (148) and Royal Challengers Bengaluru (143) have the most wins.

## Built with
Python and pandas for data preparation; HTML, JavaScript and Chart.js for the dashboard.
