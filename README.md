# fr2027-data

Published data of the FR2027 Electoral Climate project: national polls, a poll
average and a forecast for the 2027 French presidential election. The tables
are released here, one GitHub release per forecast date. The
[`fr2027`](https://github.com/malouche/fr2027) R package reads them.

> **Status.** The first release is out (tag `2026-12-05`, polls model only),
> and a new one follows every week. The
> [`fr2027` package](https://malouche.github.io/fr2027/) reads them; to try it
> without downloading anything it ships with synthetic demo data (`fr_demo()`).

## Getting the data

With the R package:

```r
# install.packages("remotes")
remotes::install_github("malouche/fr2027")

library(fr2027)
fr_update("https://github.com/malouche/fr2027-data/releases/latest/download")
fr_info()
```

If you don't use R, download the files of a release from the
[Releases](https://github.com/malouche/fr2027-data/releases) page, or one at a time:

```
https://github.com/malouche/fr2027-data/releases/latest/download/<file>
https://github.com/malouche/fr2027-data/releases/download/<tag>/<file>
```

`latest` always points to the most recent release. To reproduce an analysis,
cite a fixed tag instead: each tag is the forecast date (`YYYY-MM-DD`) and
never changes once it has been published.

## What a release contains

| File | Content |
|---|---|
| `candidates.csv` | Candidate identifiers, names, parties, blocs, line-ups |
| `polls_observed.csv` | National first-round voting-intention polls, one row per poll, hypothesis and candidate |
| `polls_average.csv` | Daily state-space poll average with 90% intervals |
| `forecast_latest.csv` | Latest forecast: expected share and the probabilities of finishing first, reaching the run-off and winning |
| `forecast_evolution.csv` | The same quantities day by day |
| `runoff_scenarios.csv`, `runoff_share.csv` | Run-off pairings, their probabilities and the run-off shares |
| `simulation_sample.csv`, `sample_meta.json` | A joint sample of simulated election-day first-round shares, the input of `fr2027::fr_scenario()` |
| `events.csv` | Dated campaign events, each with a source |
| `metadata.json` | Build information, upstream sources and their licences |
| `data_dictionary.csv` | Every column of every file, with units and the model that produced it |
| `MANIFEST.csv` | Size and SHA-256 checksum of every file |
| `README.md`, `LICENSE.md` | Notes for that release and its licence |

Releases are made weekly, after the project's Monday update. A week with no new
forecast gives no new release.

## What is not here

- Prices, quotes, candles or trades from prediction markets (Kalshi,
  Polymarket), and ACLED records. Their terms do not allow redistribution.
- Estimates derived from prediction-market prices, for now. The project
  publishes the polls model only.
- Anything during the legal poll-publication embargo before each round
  (loi n° 77-808 du 19 juillet 1977, art. 11). No release is made in that
  window.

The modelled quantities are research estimates. They are not betting advice
and not financial advice.

## Licence

The data are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
The poll-level data come from the Wikipedia poll tables for the 2027 election
(French and English pages), themselves licensed CC BY-SA 4.0, so the releases
keep that licence. If you republish the data, credit the FR2027 Electoral
Climate project (Dhafer Malouche) and the Wikipedia contributors, and share
your version under the same licence. The full legal text is in [LICENSE](LICENSE).

## About the project

The models and their assumptions are described in the paper
[*Prediction markets doubt Le Pen's run-off more than her first round*](https://doi.org/10.31235/osf.io/y9q5e_v1)
(SocArXiv preprint). Questions and corrections:
[open an issue](https://github.com/malouche/fr2027-data/issues) or write to
dhafer.malouche@qu.edu.qa.
