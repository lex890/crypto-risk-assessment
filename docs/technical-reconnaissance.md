# Technical reconnaissance

## Scope and evidence

This assessment is based on the checked-in Python source, configuration, sample CSV, tests, requirements, and README in this repository. No application source or configuration was changed. Findings below distinguish observed behavior from questions that require runtime or study context.

## Executive summary

This is a Python desktop application for browsing cryptocurrency listings and displaying a multi-factor risk assessment. The UI is built with FreeSimpleGUI/Tk, market data is fetched from CoinMarketCap or CoinGecko, scores are computed in Python, and data is written to CSV files. It also contains charts, search, currency conversion, background price refresh, a news spider, sentiment analysis, GitHub feedback reporting, and a preloaded demo dataset.

The code does **not** implement the Random Forest assessment described in the repository README. The wired assessment in `app/score_handler.py` is a hand-weighted score built from four numeric 0–10 measures and five binary measures. It also calls scikit-learn's `IsolationForest` for transaction anomaly detection and lazily loads a Hugging Face DistilBERT sentiment pipeline. No `RandomForest*` implementation or model training/evaluation pipeline was found. The news crawler exists, but `score_news_coverage` is not called by the active `evaluate_cryptos` path. The sentiment result is wired as the binary “Community and Social Media Presence” measure.

The current environment is Python 3.14.0. `compileall` succeeds, which confirms syntax compilation only. Pytest cannot start because `pytest` is not installed in this interpreter. A working GUI/API run was therefore not established. The runtime dependency set is large and includes native/ML packages, while there is no lockfile, project metadata, installation guide, container setup, or automated environment check.

A significant security issue is confirmed: credential-like values are present in tracked configuration/test/source files, including keys embedded in `app/score_handler.py`. Their values are intentionally omitted from this document. Revoke/rotate any live credentials before distributing the repository; removing them from the current tree alone would not remove them from Git history.

## Repository map

| Path | Role |
|---|---|
| `main.py` | Script entry point; imports `app` and calls `app.run_app()`. |
| `app/__init__.py` | Re-exports symbols from nearly every module with wildcard imports. Importing `app` eagerly imports UI, API, scoring, scraping, and plotting modules. |
| `app/login_screen.py` | Login/provider selection, API key entry/save, demo mode, and transition into the main window. |
| `app/main_screen.py` | Main desktop layout/event loop, paging/sorting/search, selection, refresh and assessment popups. |
| `app/request_api.py` | CoinMarketCap/CoinGecko HTTP calls, conversion to common row data, pagination/search, price monitoring, refresh timer. |
| `app/score_handler.py` | Validation, risk metric calculations, sentiment analysis, outlier detection, and total score. Largest domain/integration module. |
| `app/risk_assessment.py` | Assessment detail windows, category descriptions, score presentation and chart display. |
| `app/score_dict.py` | Human-readable descriptions for numeric and binary categories. |
| `app/table.py`, `app/list.py` | Main listing table, sorting/ranking helpers, top lists. |
| `app/plot_graphs.py` | Matplotlib chart creation and Tk canvas integration; keeps chart state in module globals. |
| `app/search_screen.py` | Search against current CSV data, then provider API fallback; renders results. |
| `app/loading.py` | Loading windows/overlays and worker threads for API, pagination, and search. |
| `app/csv_handler.py` | CSV read/write/append, conversion and currency conversion. Despite its name, `app/table.py` is a UI table module. |
| `app/keystore.py` | INI-style key persistence in `app/assets/keys/settings.cfg`. It is a plaintext config store, not an OS keychain. |
| `app/news_spider.py`, `app/cryptonewsscrape/` | Scrapy spider/project configuration and scaffolding. |
| `app/feedback.py` | Feedback log writing and optional GitHub issue/Gist submission, including automated exception reporting. |
| `app/assets/data/data.csv` | Bundled demo listing and precomputed assessment data. |
| `app/assets/images/` | UI and score-state image assets. |
| `tests/test_all.py` | Small pytest suite for number formatting and search term extraction. |
| `audit_test.py`, `test.py` | Additional ad hoc scripts; `audit_test.py` includes API/network checks and `test.py` constructs a login window. |
| `requirements.txt` | Pinned direct dependencies; no hashes, platform markers, or separate development/runtime sets. |
| `README.md` | Overview and presentation guidance; many implementation details are generic/inaccurate relative to source. |
| `app/assets/keys/settings.cfg`, `setting.cfg` | Tracked config files containing credential-like fields; values not reproduced here. |
| `audit.log`, `app/assets/logs/feedback.log` | Checked-in logs. Treat as potentially sensitive user/environment data and review retention/sharing policy. |

The repository also tracks `__pycache__`/`.pyc` artifacts, including a compiled test file. This is generated interpreter-specific output rather than source and makes repository state noisier and less portable.

## Architecture and execution flow

```text
main.py
  -> import app (app/__init__.py wildcard imports)
  -> app.run_app() [login_screen.py]
       -> login window: provider/API key or demo mode
       -> live mode: loading.login_loading() starts worker
            -> request_api.api_request()
                 -> provider listings and metadata HTTP requests
                 -> score_handler.evaluate_cryptos()
                      -> per-coin metric/API calls
                      -> weighted total score
                 -> csv_handler.export_to_csv()/read_csv()
       -> demo mode: csv_handler.read_csv(data.csv)
       -> main_screen.main_window_handler() event loop
            -> table, sorting, search, refresh, assessment/chart popups
            -> background timer and price-monitor threads
```

This is a module-oriented desktop monolith rather than a layered/service architecture. UI modules call API, file, and scoring modules directly. Several modules import one another (`login_screen`/`main_screen`/`loading`/`request_api`), while `app/__init__.py` obscures those dependencies with broad wildcard exports. There is no explicit domain model, repository boundary, dependency injection, or service interface separating provider data, assessment logic, persistence, and presentation.

### Data flow and persistence

- Provider selection is represented as string codes (`'1'` for CoinMarketCap, `'2'` for CoinGecko) and is passed through UI and request helpers.
- Provider payloads are mapped into dictionaries with listing, price, description, website and source-code fields. `score_handler.crypto_schema` validates a subset and rejects unknown keys.
- Each accepted live coin gets remote-derived measures. `evaluate_cryptos` combines those with the provider listing fields and adds a total score; output is serialized to a timestamped CSV under `app/assets/data/`.
- The main UI and search code then consume positional CSV rows. This means data contracts depend on column ordering and matching hard-coded indexes in multiple modules.
- Demo mode reads the checked-in `data.csv`. Live mode writes to the application tree, and the main-window close path deletes the active live CSV. Temporary files also use fixed names, so simultaneous runs/users can conflict.
- API keys are stored in the checked-in settings-file location as comma-separated plaintext values. The source also contains hard-coded NewsAPI credential-like strings. Feedback is appended to a local log and code can upload logs via a private GitHub Gist and create an issue.

## Assessment logic

`DEFAULT_WEIGHTS` in `app/score_handler.py` assigns weights summing to 1.0: volatility 0.25, liquidity 0.25, exchange listings 0.125, transaction anomalies 0.125, and five binary project/social criteria with smaller weights. Numeric measures are treated as 0–10; binary `1` is converted to 10 and `0` to 0. The weighted result is multiplied by 10 and truncated to an integer, then clamped at 100. The UI presents higher totals as lower risk. The score is a custom rubric, not a learned prediction, and no evidence of calibration or empirical validation is in this repository.

Metric data is assembled through remote calls and heuristic mappings. `detect_anomalies` uses `IsolationForest`; the sentiment path calls NewsAPI and a pretrained DistilBERT model. `score_news_coverage` separately crawls CoinDesk/Cointelegraph and returns article-count bands, but the current `evaluate_cryptos` does not call it. The active social/community field is populated from sentiment as a binary threshold. This is an important interpretation mismatch: sentiment and community presence are not equivalent concepts.

## Dependencies and technologies

`requirements.txt` pins FreeSimpleGUI, Requests, pandas, NumPy, Matplotlib, Pillow, forex-python, PyGithub, Cerberus, Scrapy, scikit-learn, Transformers, TensorFlow, PyTorch, and pytest. Source inspection confirms actual uses of FreeSimpleGUI/Tk, Requests, pandas, forex-python, Pillow, Matplotlib, PyGithub, Cerberus, Scrapy, scikit-learn, Transformers and NumPy. TensorFlow is listed but no import/use was found in Python source. `itemadapter` appears Scrapy-related; `json`, `csv`, `logging`, `threading`, `configparser` and other standard-library modules are also used.

The pinned versions appear recent in the historical project context but cannot be called outdated solely from this checkout: current package releases and Python compatibility have not been checked. The more concrete portability concerns are lack of an explicit Python version, no lock/hash or platform-specific resolution, heavy native ML dependencies, model download at runtime, and GUI/Tk display requirements. Docker can pin a Linux runtime and system libraries, but does not by itself make a desktop GUI portable across operating systems; target deployment and GUI display strategy need to be decided.

## Baseline checks

- `python --version`: Python 3.14.0.
- `python -m compileall -q app tests`: passed. This validates syntax compilation, not imports or functionality.
- `python -m pytest -q`: could not run: `pytest` is not installed (`No module named pytest`). No test results are available.
- Application launch: not confirmed. The required packages are not installed in the interpreter, and this environment has not demonstrated a desktop display or working provider credentials/network access.
- No build metadata or packaging configuration (`pyproject.toml`, setup file, solution/project file, or Dockerfile) is present. This is a script-based app, so a conventional build was not available to run.

## Current uncertainties

- Which academic constraints/regulations were mandatory, and which implementation choices were compromises? No study report, requirements traceability, or cited research is included in this repository.
- What exactly does the original study define as “risk,” and are there rubric definitions, ground-truth labels, validation results, or approved wording outside the repository?
- Are tracked API-key values still live? They should be treated as compromised until checked and revoked by their owners.
- Is Windows-only desktop support a requirement, or should a future system be web-based/mobile/server-hosted?
- Are provider tiers/quotas and scraping permissions still valid for the intended use?
- Is feedback reporting consented to and expected to transmit logs and user-provided personal data?
