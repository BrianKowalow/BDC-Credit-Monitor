# BDC Credit Monitor

A plain-English dashboard for people who own business development companies (BDCs): what a non-traded fund is worth three ways, how long it takes to get out at today's redemption pace, report cards for the 12 largest listed BDCs, and loan-level cross-marks.

- `index.html` — the page. It renders everything from the data files below.
- `data.json` — fund data and the "Latest" notes. Updated daily by a scheduled Claude task that reads SEC filings, company releases and trade press, and commits here when something new appears.
- `data/crossmarks.json` — optional output of the cross-marks engine.

Served by GitHub Pages from the `main` branch. For research and education; not investment advice.
