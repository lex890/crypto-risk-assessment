# Technical audit and modernization roadmap

This document records source-backed findings from the initial reconnaissance. “Confirmed” means directly visible in the repository; “risk/unknown” means the implementation creates a concern that needs runtime, credential-owner, or study-context confirmation.

## Findings

### Critical: credential material is committed

**Confirmed:** Credential-like strings are embedded in `app/score_handler.py`; tracked `app/assets/keys/settings.cfg`, root `setting.cfg`, and ad hoc scripts also contain credential fields or key values (`test.py`, `audit_test.py`). Values are intentionally excluded from this audit. This creates an exposure risk regardless of whether the repository is public. Remove/rotate the credentials with their issuers, inspect Git history and forks, then move secrets out of source control. Editing the current files is not enough to revoke historical exposure. The settings mechanism writes plaintext keys to a file inside the repository tree and has no visible restrictive permission handling or encryption.

### High: documented model and actual scoring do not match

**Confirmed:** README claims a Random Forest assessment, but no Random Forest implementation, training dataset, fit/predict call, model artifact, or evaluation report exists in the inspected source. `score_handler.py` computes a manually weighted rubric. It also imports `IsolationForest` for anomaly detection and calls a pretrained transformer for sentiment; these do not constitute a Random Forest risk model. Any external capstone report might explain the intended model, but is absent here. This is a correctness/provenance issue, especially for users interpreting the score as predictive.

**Confirmed:** Weights and thresholds are constants with no cited evidence or empirical validation in the repository. Values are combined and truncated to an integer, then displayed as risk bands. The score should not be presented as a probability or verified estimate of future investment performance based on this implementation.

### High: data/security/privacy boundaries are weak

**Confirmed:** API keys are saved as plaintext in an application asset path; hard-coded NewsAPI values exist. Feedback functions include user name/email/description in logs and can transmit a log as a GitHub Gist and open an issue. `send_automated_report` captures a traceback and routes it through the same reporting path. There is no clear consent, redaction, retention, or opt-out policy visible in code.

**Risk/unknown:** Tracked `audit.log` and `feedback.log` may contain user or environment details. Review content and whether historical log data is appropriate to distribute. Credentials in log files were not asserted without inspecting every record for secrets.

### High: user-interface and integration coupling

**Confirmed:** `main_screen.py` owns a large event loop and calls API, CSV, loading, plotting, assessment, and feedback modules. UI modules pass raw row lists and provider code strings; other modules use hard-coded positional indexes. `app/__init__.py` uses wildcard imports across nearly all application modules, so importing `app` loads a wide dependency graph and makes initialization side effects harder to reason about. Module-level state in `plot_graphs.py` further couples chart lifecycles to UI windows.

**Confirmed:** `loading.py` starts daemon worker threads, `request_api.py` starts timer/price threads, and UI updates occur from background threads in the timer. Tk-based GUI operations are generally expected on the UI thread; this is a concrete stability risk to verify/fix in a future design. Daemon tasks can be abandoned at process exit, and network work lacks a common cancellation/timeout policy.

### High: data contracts and persistence are fragile

**Confirmed:** CSV is both an interchange format and runtime persistence layer. UI screens expect fixed positional rows (for example `risk_assessment.py`, `table.py`, `main_screen.py`); provider output and persisted data must preserve exact column order. `csv_handler.convert_to_dict` appears to append only after the loop due to indentation, so it returns at most one converted item; it also destructures each row but only uses the final destructured values. This helper warrants correction if it is still used.

**Confirmed:** `read_csv` catches every exception, triggers automated reporting, and returns empty rows, hiding the original failure from callers. That report path can itself invoke GUI and network behavior. `export_to_csv` has two independent `if` branches with an `else` attached only to the tuple branch, so valid dict input can be written and then also reported as invalid; return behavior is inconsistent. `append_csv` appends rows without validating that headers/schema match and deletes a shared fixed temp path. Currency conversion fetches exchange rates value-by-value and has broad/empty exception handling that can leave the replacement lists shorter than the DataFrame.

**Confirmed:** Paths are predominantly relative to current working directory (`app/assets/...`). This breaks when launched from a different directory or packaged in a layout where the working directory differs. Live outputs are written beneath the source/assets tree and deleted when the UI closes. A fixed temp filename and mutable checked-in data location make concurrent runs unsafe.

### Medium: API reliability and performance

**Confirmed:** CoinMarketCap listings are followed by a metadata request for each coin and explicit sleeps. Each coin is then scored through several further remote lookups; `evaluate_cryptos` sleeps four seconds per coin. In `request_api.py`, the configured listing limit is 10. Total loading time and quota consumption therefore grow quickly with per-coin calls. The code has some retries for CoinGecko/GitHub, but timeout behavior is not consistently configured across Requests calls, CMC handling only catches selected failures in places, and retry/backoff/rate-limit policy is duplicated.

**Confirmed:** Search, validation, scoring and UI all contain provider-specific behavior. API response shape is relied on through dictionary indexing; validation checks the normalized input record, not a versioned provider contract. Error paths often show popups, print, log, return `None`, return empty arrays, or silently substitute fallback values, making failure states inconsistent.

### Medium: scoring semantics and inactive code

**Confirmed:** The active `evaluate_cryptos` does not call `score_news_coverage`; the Scrapy crawler is therefore not part of the normal scoring path shown here. Calling `CrawlerProcess.start()` repeatedly from an app that already has event loops could also fail or conflict if activated as-is. Confirm if the crawler was intended as a separate feature.

**Confirmed:** `get_sentiment_score` assigns news-headline sentiment to the “Community and Social Media Presence” binary feature. Those are different constructs. NewsAPI is queried with ticker symbol only, which may create false matches for common symbols; headline content/time/source is not persisted alongside the score. The model downloads from Hugging Face on first use, which adds network, storage, startup and version-reproducibility dependencies.

**Confirmed:** Scrapy spider parsing is coupled to specific CSS selectors and two sites. HTML changes can silently reduce counts; its fallback returns score 5, which is indistinguishable from a measured middle value unless the result is separately marked missing. The current code's metric fallbacks generally risk treating unavailable data as valid score data.

### Medium: tests and project hygiene

**Confirmed:** The only normal pytest tests cover `format_large_number` and `get_search_terms`. No tests cover score math, schema validation, API mapping, CSV write/read behavior, key storage, UI event flows, worker-thread behavior, or error paths. `audit_test.py` performs live API connectivity and CSV side effects and contains credential-like values; `test.py` opens a GUI rather than providing a deterministic test. There is no test fixture layer or provider mocking evident in the inspected tests.

**Confirmed:** Tracked `.pyc`/`__pycache__` files and logs/config files add generated or potentially sensitive content to version control. README currently serves as generic capstone/presentation guidance and states inaccurate model details; it does not provide tested installation/run instructions.

**Not confirmed:** Whether pinned versions are currently obsolete or incompatible. Python 3.14 is installed here but pytest and the required application dependency environment are absent, so dependency resolution and imports were not tested. The app pins many libraries (including TensorFlow and PyTorch); source search found no TensorFlow use. `requirements.txt` may include transitive/tooling dependencies beyond the app's actual needs.

## Preserve and understand before changing

- The domain rubric, weights, thresholds, descriptions, and indicator mappings embody academic requirements. Preserve their provenance and exact semantics in source control while separately reviewing their evidence and limitations.
- The provider normalization, bundled demo CSV, and ability to explore without entering an API key support an accessible demonstration flow. Keep a deterministic offline/demo mode in any modernization plan.
- The UI's walkthrough of coin data, component-level explanations, and aggregate score is a meaningful product concept. Improve the boundaries and accessibility without assuming the presentation must be discarded.
- Existing integrations (CMC/CoinGecko, GitHub feedback, news and sentiment) may reflect project requirements; establish current ownership, data rights, quotas, and actual user need before removing any.
- The academic study's original constraints, evaluation protocol, and expected outputs should be treated as design inputs. The repository alone cannot tell which unusual decisions were required versus expedient.

## Prioritized modernization roadmap

1. **Contain credential exposure and define data handling.** Revoke/rotate embedded or committed credentials; inspect history, logs and repository access; remove secrets from source control; choose an OS credential store or environment/secret injection for local execution. Document consent and redaction before automated reporting is retained.
2. **Recover the product and study specification.** Collect capstone requirements, cited studies, rubric definitions, validation artifacts, screenshots and supervisor constraints. Map each existing UI field and formula to those requirements. Resolve the README/model mismatch with evidence before changing terminology or behavior.
3. **Make the baseline reproducible.** Select supported Python versions and target operating systems; install dependencies in a clean environment; pin/lock a tested dependency graph and system requirements; remove unused dependencies only after verifying use. Add a documented offline smoke path. Evaluate Docker for a server/service or headless worker; for desktop GUI, compare native packaging/installer and OS-specific GUI image support instead of assuming Docker solves display and device compatibility.
4. **Create a behavior-preserving test baseline.** Add deterministic tests for score weights/boundaries, metric fallback semantics, schema/provider mapping, CSV round trips and sorting/search behavior. Mock HTTP, clock, filesystem, GitHub and transformer loading. Separate network smoke checks from default tests. Capture reference outputs for demo data before refactoring.
5. **Separate domain logic from UI and providers.** Introduce typed records/contracts around coin data and assessment results, replace positional CSV indexing with named fields, and define provider adapters and persistence boundaries. Extract rubric calculation from remote data collection and UI presentation. Keep the current GUI initially if that reduces migration risk.
6. **Harden IO, concurrency, and observability.** Centralize HTTP clients with explicit timeouts, retries, backoff and rate limits; reduce per-coin request fan-out where provider APIs allow batch calls; marshal all Tk updates through the UI event loop; add cancellation and clear resource cleanup. Store runtime files in an OS-appropriate user-data directory with unique atomic writes.
7. **Review assessment validity and transparency.** Decide whether sentiment is a separate context field or validly measures community presence; distinguish missing/unavailable evidence from neutral/mid scores; retain source, timestamp and method for each feature; validate the rubric against the original study's data and evaluation protocol. Do not replace the rubric or claim a learned predictor without an explicit research/product decision.
8. **Choose the next interface/deployment architecture.** Based on intended users and platforms, compare a refreshed desktop GUI, a web frontend plus API, or another form. Prototype one vertical slice (search/listing → assessment → explanation) and evaluate accessibility, offline needs, distribution, privacy, and operating cost before committing to a framework.
9. **Repository cleanup and release process.** Exclude bytecode, logs, secrets, generated CSVs and local configs; add packaging metadata, setup/run docs, CI, supported-platform matrix, and a release checklist. Keep historical academic artifacts separately and preserve their provenance.

The ordering is intentional: secure and understand the current behavior before choosing a replacement stack. No framework choice is made by this audit.
