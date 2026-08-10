# Financial News Sentiment and Volatility Dynamics in Alternative Commodity Futures Markets

This repository holds the code, prompts and cached data behind the report of my applied project. It tests whether news sentiment forecasts next-day volatility in thinly covered commodity futures and whether that effect scales with how heavily a market is covered.

## Findings

Directional sentiment does not forecast next-day volatility in any of the six markets, does not reduce volatility persistence and most critically shows no cross-market gradient with coverage, so the gradual-diffusion prediction of Hong and Stein (1999) does not carry over to the sentiment channel. What does indeed show up is news **arrival**: the rate at which fundamental stories appear raises next-day volatility in cocoa and cotton, the two thinnest markets, which is the Kalev et al. (2004) result of arrival rather than tone, but one must keep in mind that this might be rather suggestive as this concerns only these two commodities. Overall and very clearly, this is validated null rather than a failed measurement, since the sentiment measure clears every pre-specified bar against 200 hand labels at 91.0% type accuracy, a Cohen's kappa of 0.78 and 92.6% sign agreement.

## Sample and design

Six markets over 2019 to 2025: cocoa, coffee, sugar and cotton as the alternative basket, with gold and Brent crude as liquid benchmarks. The basket is chosen by a pre-specified two-gate screen (at least 1,000 daily price observations and a median of at least 5 relevant stories per business day) rather than by inspection. Headlines come from RavenPack News Analytics through WRDS, prices from `yfinance`, and sentiment from Claude Haiku 4.5 at temperature 0, which classifies each headline as fundamental, price recap or boilerplate and scores the fundamental ones for price direction.

## Notebooks

Run everything in order. Each one opens with a summary of what it does and how it connects to the notebooks either side of it.

| Notebook | Contents |
|---|---|
| `01_data_availability_screen_wrds.ipynb` | Availability screen over ten candidates, basket selection, news-composition diagnostic |
| `02_garch_baseline.ipynb` | AR(1)-GARCH(1,1) baselines, persistence and volatility half-life per market |
| `03_crisis_window_taxonomy_check.ipynb` | Tests RavenPack's event taxonomy on the 2024 cocoa supply crisis |
| `04_sentiment_pilot_haiku.ipynb` | Validates the LLM sentiment measure against 200 hand-labelled headlines |
| `05_sentiment_scoring_full.ipynb` | Scores 244,857 headlines through the Claude Message Batches API, builds the daily series |
| `06_har_+_garch_x.ipynb` | HAR-X regressions, the cross-market gradient test and the GARCH-X persistence test |

## Layout

Each step writes into its own folder, and later steps read from the folder of the step that produced the file.

```
notebooks/    the six notebooks above
data/         01_availability_screen/  price caches, screen and composition tables
              02_garch_baseline/       close_all.csv, baseline_garch_params.csv
              04_sentiment_pilot/      sample, hand labels, pilot scores, raw responses
              05_sentiment_scoring/    headline pool, raw responses, daily_sentiment.csv
figures/      one folder per step, PDFs used in the report
```

Please note that the public repository, which is provided in addition to our main repository, does not contain all the data. In particular, it does not contain the downloaded RavenPack headlines, as these are copyright protected.

## Reproducing

Python 3.10 or later, then:

```bash
pip install wrds yfinance arch statsmodels scipy pandas matplotlib anthropic
export ANTHROPIC_API_KEY=...   # notebooks 4 and 5 only
```

Alternatively the requirements can be found in: `requirements.txt`. 

WRDS credentials are prompted for at run time by `wrds.Connection()` and are never stored in the notebooks. Notebooks 1, 3, 4 and 5 need a WRDS subscription covering `ravenpack_full`, but every expensive step is cached, so notebooks 4 and 5 load their existing scores instead of re-querying WRDS or re-billing the API, and notebook 6 runs from the committed CSVs alone. Deleting a cached file is what forces that step to run again.

Every prompt and raw model response is kept in `data/04_sentiment_pilot/` and `data/05_sentiment_scoring/`, and the model is pinned to a dated snapshot, so the sentiment measure stays auditable after the model is retired.
