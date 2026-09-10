# VE Estimator

Premier Lighting's internal estimating substitution finder. These pages are generated from the
code by [OpenWiki](https://github.com/langchain-ai/openwiki) and refreshed automatically — see
[`openwiki/`](https://github.com/jesseww07/estimating_optimization/blob/main/openwiki) for the source markdown.

## Start here

- **[VE Estimator Quickstart](Quickstart)** — Entry point for the Premier Lighting VE (value engineering) estimating substitution finder — what it does, how the pieces fit together, and where to go next in the wiki.

## Architecture

- **[Runtime Architecture and Request Flow](Architecture-Overview)** — How the VE Estimator Next.js app is structured — upload (sheet, PDF, image, or Word schedule), recommendation, per-line and batch identification, and export — with the API contract for each route and the app's env-var configuration surface.

## Engine

- **[Accuracy Eval Harness](Engine-Eval-Harness)** — How the VE engine's substitution accuracy is measured against labeled historical outcomes (leave-one-project-out replay), the metrics it reports, and the CI regression ratchet that enforces it on every PR.
- **[Recommendation Engine](Engine-Recommendation-Engine)** — How analyzeLineItem scores, ranks, and gates VE substitution recommendations against Premier's catalogs and estimator History, including the Phase 4 family/series matching, the null-category junk gate, the learned series→category map, the 3rd-party earn-your-slot rule, and the exact-history confidence/auto-select-eligibility rework.

## Data

- **[Airtable Integration and the History Learning Loop](Data-Airtable-Integration)** — How the VE Estimator reads Premier Lighting's Airtable catalogs and History table by field ID, resolves linked-record lookups, caches the engine context in memory, and writes accepted substitutions back to History to close the learning loop.

## Workflows

- **[Spec Identification: Schedule Extraction, Per-Line Lookup, and Batch Categorization](Workflows-Spec-Identification)** — How the app turns unreadable or under-specified bid lines into scoreable line items — Claude-based schedule extraction on upload, per-line identify (URL/web/cut sheet), and the batched sheet-wide category pass — and how base-item catalog-number extraction feeds all three.

## Operations

- **[Testing and Continuous Integration](Operations-Testing-and-CI)** — The Vitest test suites covering the VE Estimator's parser, engine tuning/parity/category taxonomy, identify (single and batch), export, write-back, and eval logic, plus the GitHub Actions CI workflow that enforces typecheck/lint/the accuracy eval ratchet on every pull request.

---

<sub>This wiki is generated. Edits made here are overwritten on the next run — change the code or
the [`openwiki/`](https://github.com/jesseww07/estimating_optimization/blob/main/openwiki) source instead.</sub>
