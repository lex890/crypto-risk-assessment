# Modernization handoff: ideas worth carrying forward

This note extracts product ideas and useful user-facing choices from the original application. It is not a recommendation to preserve the existing implementation or technology stack. The replacement is planned as a separate project, so each item should be checked against current user needs and the original study materials.

## Product ideas to retain or reconsider

### 1. Let people explore before connecting an account

The existing demo mode loads bundled market and assessment data without requiring an API key. That lowers the barrier to trying the tool and gives demonstrations a predictable path. A new project could preserve an offline/sample mode, but the sample should be clearly dated and labeled as illustrative or historical.

### 2. Put several evidence types in one research workflow

The original idea combines listing/market context with project criteria such as team transparency, contract audits, documentation, regulatory standing, and exchange availability. This breadth can help users investigate a token from several angles. Keep the research workflow as a product concept, while independently validating each indicator and avoiding an unsupported claim that the combined number measures investment safety.

### 3. Explain components of an aggregate

The UI exposes category scores, descriptions, visual statuses, and an overall chart/score guide. That transparency is more useful than showing only a single opaque number. In a new system, show each input's source, timestamp, measurement rule, missing-data state, and uncertainty alongside its contribution to any summary.

### 4. Support discovery and comparison

Search, sorting, paging, price/market-cap context, and a compact listing table make the app usable as an exploration tool. The workflow is: find an asset, inspect context, open its assessment, and investigate categories. This can guide a redesigned flow even if the interface and storage model change.

### 5. Keep the assessment language cautious

The project is best positioned as a research aid, not a trading signal. Preserve clear language about limitations and independent research. Avoid implying that a score guarantees lower losses, predicts returns, or is a probability unless a future study explicitly validates that interpretation.

### 6. Treat API choice and live-data provenance as visible concerns

The original supports two market-data providers and asks users for their own API credentials. The reusable idea is provider choice and source transparency. A new app should also show the source, retrieval time, coverage, and what happens when data is missing or stale. Credential ownership and storage should be redesigned; the current plaintext/tracked key approach must not carry forward.

## Choices to preserve only if requirements still justify them

- **Weighted rubric:** The hand-authored weights and thresholds may encode academic decisions. Preserve their history and rationale for auditability, but don't assume they are empirically sound or carry them into the replacement without reviewing the study and evaluation evidence.
- **News sentiment:** The current path uses headline sentiment as a binary community-presence input. This conflates distinct concepts. Keep news as a separate context feature unless research supports a defensible connection.
- **CSV as runtime storage:** CSV is easy to inspect and exchange, and the bundled sample supports demos. It is fragile as the live multi-user persistence model and should not automatically be carried forward.
- **Desktop-only GUI:** The original desktop form may suit the academic demonstration. Choose the new interface after confirming target devices, offline needs, distribution, and accessibility.
- **Scraping and GitHub reporting:** Both exist in the code, but actual usage, data rights, privacy expectations, and maintenance cost need confirmation before preserving them.

## Questions for the new project brief

1. Which constraints came from academic requirements or regulation, and which were implementation compromises?
2. Is the new product for personal research, public release, classroom demonstration, or a different audience?
3. Which devices and operating systems must it support? Is offline use needed?
4. Which parts of the rubric have research backing, labeled evaluation data, and approved wording?
5. Should news be an independent context panel, a score input, or out of scope?
6. What sources can be used under current API terms, quotas, and data rights?
7. What personal information, logs, or credentials may the product store or transmit?

## Repository references

- [README](../README.md) now describes the implemented behavior and its limits.
- [Technical reconnaissance](technical-reconnaissance.md) records the code map and data flow.
- [Technical audit and roadmap](technical-audit-and-roadmap.md) records defects, risks, and a staged modernization sequence.
