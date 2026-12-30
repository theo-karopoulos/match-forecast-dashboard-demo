# Match Forecast Dashboard (synthetic demo)

**[Live demo](https://theo-karopoulos.github.io/match-forecast-dashboard-demo/)** · single self-contained HTML page · no server, no tracking, no external requests

![preview](docs/preview.png)

An interactive pre-match report for football fixtures: result probabilities, the bookmaker price next to the model,
the evidence behind each call, and a track record that grades past predictions against what actually happened.
It is the front end of a larger forecasting project; the modelling and validation code lives in
[match-forecast-lab](https://github.com/theo-karopoulos/match-forecast-lab).

> **Everything on the page is simulated.** The league, clubs, players, referees, coaches, results, injuries and prices are
> generated from a random seed. Any resemblance to real clubs or people is coincidental. No real-world data is included
> and nothing here is betting advice.

## What a match page contains
Ordered from decision to evidence:

| Block | What it answers |
|---|---|
| **Decision** | 1X2, score grid, over/under and both-teams-to-score probabilities; the model next to the margin-free market price; value and stake rules with a reliability grade |
| **Trust panel** | How much history is behind the ratings, and where model and market disagree |
| **Who dominates?** | Home-minus-away gaps in league standard deviations across league, team, squad and head-to-head pillars (descriptive, not an input to the probabilities) |
| **Team performance** | Standings, form and match stories (was a result deserved?), results vs chances (xG), first/second-half KPIs, strengths and weaknesses, advanced team metrics |
| **Squad** | Absences and their estimated impact, schedule load, squad value and years at the club (XI and whole squad), starting XIs (official vs expected), players vs the league |
| **Timelines** | Last-N matches per team with venue filter, referee and penalty rows, season-to-date squad table |
| **Context** | Team and coach head-to-head |
| **Analyst report** | One printable table across all matches with the verdict, lineups, pillars and pick |
| **Track record** | Every call logged before kick-off, then settled: hit rate, log loss of model / market / pooled, calibration buckets, profit of the best bets |

## Design choices worth reading
* **Honest by construction.** The track record freezes each prediction at kick-off and reports the log loss of the model, the
  market and the pooled forecast side by side. In the simulated run behind this page the pooled forecast is
  indistinguishable from the market, which is the realistic outcome (see the benchmark repo for the multi-world evidence).
* **Descriptive vs predictive is labelled.** Scoreboard pillars compare teams but are not fed into the probabilities;
  only components that survived out-of-sample testing are.
* **Fails soft.** Each section is built inside its own error boundary, so one missing field produces a small notice in that card, not a blank page.
* **One file.** Vanilla JavaScript and CSS, data embedded as JSON, 3D-depth styling toggle, expand/collapse all, filters by league, day, kick-off time and lineup status.

## Using it
Open `docs/index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from branch → `main` → `/docs`).
Pick a match in the selector at the top; use the header buttons for the analyst report and track record.

## Data
Everything in this repository is **simulated**: a random-seed league with fictional clubs, players, referees, results and prices. No real match data is included or redistributed. The modelling code accepts any match-level table (see the benchmark repo's data guide), so real results can only be used with data you have the right to use.

## What is and is not in this repository
| Included | Not included |
|---|---|
| The rendered demo page with simulated data | The data pipeline and the code that fills the page from real sources |
| This documentation | Any third-party data, caches, odds or scrapers |

The page is produced by a private pipeline (Python, pandas, SciPy) that renders a static HTML file from model output tables.
For the reproducible, tested modelling code see [match-forecast-lab](https://github.com/theo-karopoulos/match-forecast-lab).

## Limitations
* Simulated worlds validate the interface and the bookkeeping, not real-market performance.
* The bet log in the demo comes from a few dozen simulated bets; its profit or loss is noise, not evidence.
* Probabilities come from a goals model plus market pooling; injuries and lineups enter through simple adjustments.

## License
MIT (see `LICENSE`). The demo's names and numbers are fictional.
