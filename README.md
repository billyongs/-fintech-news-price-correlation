# Fintech News × Stock Price Correlation

A pipeline that scrapes real Japanese financial news headlines, stores them alongside US stock price data, and tests whether news volume correlates with price movement — built as a self-study project integrating Japanese language practice (JLPT N2 track) with Python, SQL, and data analysis.

## Why this project

This started as a way to avoid studying Japanese and Python/SQL as separate, disconnected tracks. Instead, both skills get exercised on the same real material: the news headlines this pipeline scrapes are also the source for daily Japanese fintech vocabulary practice (logged separately into Anki). The project doubles as JLPT N2 prep and a data engineering/analysis portfolio piece.

## Architecture

```mermaid
flowchart TD
    A[NHK News — business section] -->|requests + BeautifulSoup + regex| B[News Scraper]
    C[Yahoo Finance] -->|yfinance| D[Price Fetcher]
    B --> E[(SQLite: news table)]
    D --> F[(SQLite: stocks table)]
    E --> G[Pandas merge on date]
    F --> G
    G --> H[Correlation analysis + charts]
```

## Data sources

- **News:** scraped from NHK's business/economy news listing page. Headlines are general Japanese financial/economic news — not stock-specific reporting, since NHK doesn't cover PLTR or NVDA directly.
- **Prices:** daily OHLCV data for PLTR and NVDA via the `yfinance` library.

## Repo structure

```
fintech-news-price-correlation/
├── data/
│   ├── fintech.db              # SQLite database (news + stocks tables)
│   └── news_price_chart.png    # generated analysis chart
├── notebooks/
│   └── Week1_Analysis.ipynb    # scraping, storage, and analysis code
├── src/                         # (planned) reusable scripts
└── README.md
```

## Setup

This project was built entirely in **Anaconda Navigator + Jupyter Notebook**, no command line required.

1. Open Anaconda Navigator → launch Jupyter Notebook
2. Open `notebooks/Week1_Analysis.ipynb`
3. Required libraries: `pandas`, `requests`, `beautifulsoup4`, `yfinance`, `matplotlib`, `sqlite3` (built into Python)

If running outside Anaconda, install dependencies with:
```
pip install pandas requests beautifulsoup4 yfinance matplotlib
```

## Methodology

1. **Scrape** NHK's business news page for real headlines, using URL-pattern matching (`/na/na-k`) rather than fragile CSS selectors, and regex to separate each headline from its embedded publish date.
2. **Store** headlines and daily stock prices in a SQLite database with two tables (`news`, `stocks`), using parameterized inserts and duplicate-checking by URL/date.
3. **Filter for relevance** using a keyword list (半導体, AI, 株価, 銀行, 金融, etc.) to separate genuine finance/market news from unrelated headlines (weather, sports) that a general news scrape inevitably picks up.
4. **Merge and correlate** news volume against same-day stock price % change using pandas, testing both signed change (direction) and absolute change (volatility), per ticker, and with a 1-day lag to account for the Japan/US trading-hours gap.

## Findings (pilot analysis)

⚠️ **Sample size caveat first:** all numbers below come from a very early, small dataset (13–22 paired days depending on the test) collected over the first few days of daily scraping. None of these results should be read as confident conclusions — they're a working pilot, not a validated finding.

| Test | n | Corr. (price % change) | Corr. (price movement size) |
|---|---|---|---|
| All headlines vs. price | 22 | 0.052 | 0.116 |
| Relevant headlines only vs. price | 14 | -0.152 | 0.103 |
| Relevant headlines, PLTR only | 7 | -0.465 | -0.094 |
| Relevant headlines, NVDA only | 7 | 0.232 | 0.290 |
| Relevant headlines, 1-day lag | 8 | 0.029 | 0.000 |

**No strong or reliable correlation was found in this early sample.** Filtering out irrelevant headlines changed the numbers somewhat but didn't reveal a clear signal. NVDA and PLTR showed correlations in *different directions*, but at n=7 per ticker, this difference is not statistically meaningful on its own — it's a lead worth re-checking once more data accumulates, not a conclusion.

One open hypothesis: the current keyword list (半導体, AI, ナスダック) may lean toward semiconductor/AI-sector language, which more closely matches NVDA's industry than PLTR's government/enterprise-software business. If so, `relevant_count` may currently function more like an "NVDA-sector news" signal than a general fintech news signal — untested, but a clear next step.

![News volume vs price movement chart](../data/news_price_chart.png)

## Limitations

- **Small, unevenly-collected sample.** Daily scraping only began partway through the project; earlier data points are sparse one-off pulls, not a consistent daily series.
- **General news, not stock-specific.** NHK's business section doesn't name PLTR or NVDA directly — relevance is inferred via keywords, not confirmed topical match.
- **Correlation ≠ causation.** Even a strong correlation here would only show co-movement, not that headlines caused price changes.
- **Small per-ticker samples (n=7).** Not enough to treat the PLTR/NVDA directional difference as reliable yet.

## Future improvements

- Continue daily scraping to grow the overlap window (organically improves sample size with no extra effort)
- Test whether the semiconductor-leaning keyword list explains the PLTR/NVDA gap
- Expand to more tickers and a wider, curated keyword taxonomy
- Move notebook code into reusable scripts under `src/` for automation

## Personal notes

Every headline in the `news` table doubles as a source for daily Japanese vocabulary logged into Anki — this project's data collection and JLPT N2 prep are the same activity, not two separate to-do items.
