# Cryptocurrency Risk Assessment Engine

A Python desktop application with a rule-based cryptocurrency risk assessment engine. It gathers market and project indicators, scores them across multiple dimensions, and combines them into an explainable assessment shown alongside cryptocurrency listings, score details, and charts. It supports CoinMarketCap and CoinGecko data, plus a bundled demo dataset.

In this project, a risk engine means software that turns available indicators into a structured, risk-oriented assessment. The engine is implemented in `app/score_handler.py`; it uses a weighted rubric rather than a trained predictive model. This repository is the original academic project, and the score is **not a forecast, probability, validated measure of investment risk, or investment recommendation**.

## Risk engine at a glance

The assessment pipeline evaluates each cryptocurrency using nine indicators spanning market behavior, liquidity, exchange presence, transaction anomalies, and selected project and community signals. It assigns indicator scores, combines them using configured weights, and provides an overall score with category-level details in the desktop interface.

The result is an exploratory screening view of the inputs and scoring rules implemented here. Its weights and mappings have no documented empirical validation in this repository, some unavailable data can produce fallback scores, and source data may be incomplete or delayed. Treat the output as an experimental rubric-based assessment, not a definitive measure of asset safety or future performance.

## What the application does

- Presents cryptocurrency listing data in a desktop interface built with FreeSimpleGUI/Tk.
- Offers a demo mode using `app/assets/data/data.csv`, so the listing view can be explored without a live market-data request.
- Supports live listing/search requests through CoinMarketCap or CoinGecko when a usable API key is provided.
- Calculates a rubric-based assessment from market and project-related indicators and displays an overall score, per-category indicators, descriptions, and charts.
- Writes live results to CSV files under `app/assets/data/`; the active live file is removed on the main screen's close path.

The repository also contains a Scrapy news spider, GitHub feedback reporting, and currency conversion code. The news-coverage crawler is not called by the active `evaluate_cryptos` assessment path. Headline sentiment is fetched separately and assigned to the binary “Community and Social Media Presence” score; headlines are not an equivalent measure of community presence.

## How the assessment is calculated

The implementation is in `app/score_handler.py`. It uses nine weighted values:

| Indicator | Input range | Weight |
|---|---:|---:|
| Realized volatility | 0–10 | 0.25 |
| Liquidity and order book depth | 0–10 | 0.25 |
| Exchange listings and reputation | 0–10 | 0.125 |
| Transaction patterns and anomalies | 0–10 | 0.125 |
| Developer and team transparency | 0 or 1 | 0.05 |
| Smart contract audit and security measures | 0 or 1 | 0.05 |
| Whitepaper and roadmap assessment | 0 or 1 | 0.04 |
| Regulatory compliance and legal standing | 0 or 1 | 0.04 |
| Community and social media presence | 0 or 1 | 0.03 |

The five binary inputs are converted to 0 or 10. The weighted sum is multiplied by 10, truncated to an integer, and capped at 100. The UI maps higher scores to lower-risk labels. The weights, indicator mappings, thresholds, and source rationale are not documented with study citations or empirical validation in this repository.

The code uses scikit-learn's `IsolationForest` in anomaly detection and a pretrained DistilBERT sentiment pipeline for headline sentiment. These are components of metric generation; neither makes the aggregate rubric a Random Forest model. No Random Forest training/prediction pipeline, labeled training dataset, model artifact, or evaluation metrics were found in the repository.

## Data sources and persistence

- CoinMarketCap and CoinGecko provide live listing/market data through `app/request_api.py`.
- `app/score_handler.py` makes additional requests for indicator inputs, including CoinGecko, GitHub, and NewsAPI paths.
- The DistilBERT model is loaded through Hugging Face Transformers on first sentiment use and may require a model download.
- `app/news_spider.py` contains CoinDesk/Cointelegraph scraping logic, but its score helper is not wired into the active assessment path.
- `app/assets/data/data.csv` is the bundled demo data. Live data is serialized to generated CSV files under `app/assets/data/`.
- API keys are read/written by `app/keystore.py` in `app/assets/keys/settings.cfg`. This is plaintext file storage.

Provider availability, API quotas, endpoint behavior, data freshness, model downloads, and scraping behavior depend on external services and can change. See the source for the actual fields and transformations; the CSV is an implementation detail and its column order is relied on by UI code.

## Architecture

`main.py` imports `app` and calls `app.run_app()`. `app/__init__.py` wildcard-imports most modules. The login screen chooses demo or live mode; live loading runs provider requests, scoring, and CSV persistence. The main screen reads those rows and coordinates table rendering, search, sorting, refresh, and assessment/chart windows.

This is a desktop monolith with direct module-to-module calls. See [the technical reconnaissance](docs/technical-reconnaissance.md) for the repository map, execution/data flow, dependency notes, and baseline results. See [the technical audit and roadmap](docs/technical-audit-and-roadmap.md) for confirmed issues and modernization priorities. [The modernization handoff](docs/modernization-handoff.md) collects product ideas and constraints to revisit in the separate project.

## Limitations and known concerns

- **Not a predictive model:** The aggregate is a custom weighted rubric; no predictive target, model training, calibration, or evaluation results are included here.
- **Not a validated measure of investment risk:** The repository does not include the academic report, supporting citations, validation data, or the rationale for weights and thresholds. Historical market indicators do not establish future performance.
- **Unavailable data can become a score:** Several metric functions use fallback values on errors. A fallback may look like an ordinary mid-range score rather than “unknown,” and source timestamps/provenance are not retained alongside each result.
- **Indicator semantics are questionable:** News headline sentiment is used as a proxy for community/social presence. The separate article-count score is not in the active scoring path.
- **External service and runtime dependency:** Live functionality depends on provider APIs and keys. Sentiment model loading requires Transformers/PyTorch and potentially network access. Request count and delays can make live assessment slow.
- **Credential exposure:** Credential-like values are present in tracked files, including settings and source/test files. Do not distribute or deploy this repository until credential owners have revoked/rotated live keys and Git history has been reviewed. Key values are intentionally not repeated here.
- **Privacy/reporting behavior:** Feedback and automated error reporting can write logs and send information to GitHub. Review `app/feedback.py` and the data-handling implications before using it with real user information.
- **Platform and packaging:** The interface depends on Tk. There is no packaging configuration, dependency lockfile, Docker setup, or documented supported Python/OS matrix. Installing the listed versions is not proof the GUI or ML stack works on a given device.

Use the displayed score as an exploratory output of this specific project only. It is not financial advice and should not be treated as a probability or buy/sell signal.

## Running the original project

The repository has a `requirements.txt` but no tested installation workflow or declared supported Python version. The following is a starting point, not a verified cross-platform setup:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python main.py
```

Demo mode reads the bundled CSV. Live mode requires a valid provider key and network access. API keys should not be committed to source control. Installation and launch have not been verified in a clean environment; consult the audit document for baseline checks performed during reconnaissance.

## Tests and repository status

The regular pytest suite is `tests/test_all.py` and currently tests number formatting and search-term extraction. `audit_test.py` is an ad hoc network/API check, not a hermetic test suite. In the reconnaissance environment, `python -m compileall -q app tests` passed, but `python -m pytest -q` could not run because pytest was not installed. A working GUI/API launch was not established.

## Main source files

- `main.py` — entry point.
- `app/login_screen.py`, `app/main_screen.py` — desktop flow and main event loop.
- `app/request_api.py` — provider requests, search, refresh and monitoring.
- `app/score_handler.py` — metric computation and weighted aggregate.
- `app/risk_assessment.py`, `app/score_dict.py`, `app/plot_graphs.py` — score presentation, descriptions, and charts.
- `app/csv_handler.py` — CSV persistence and currency conversion.
- `app/keystore.py`, `app/feedback.py` — local key storage and feedback/reporting.
- `app/assets/data/data.csv`, `app/assets/images/` — demo data and UI assets.
