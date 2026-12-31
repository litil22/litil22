# Litil Yadav

**Open-source contributor · Developer tooling · AI & LLM infrastructure**

Building practical open-source tools for software quality, data validation, global market intelligence and media workflows. Focus: reproducible bug fixes, regression tests, reliable APIs and maintainable code.

---

### Featured open-source projects

| Project | Purpose | Release / CI |
| :-- | :-- | :-- |
| **[TrendAtlas Observatory](https://github.com/litil22/TrendAtlas-Observatory)** | Global product signals, trade, historical food security, market prices, crop production, dated monthly grain imports for all 27 EU national reporters, supply-use metrics and world population–food comparison; public research pilot | [Live dashboard](https://trendatlas-litil.buddingart256.chatgpt.site) · [v1.6.4 research pilot](https://github.com/litil22/TrendAtlas-Observatory/releases/tag/v1.6.4) · [Full map](https://trendatlas-litil.buddingart256.chatgpt.site/map) · [CI](https://github.com/litil22/TrendAtlas-Observatory/actions) |
| **[RenderGuard](https://github.com/litil22/RenderGuard)** | Video delivery QC, signal checks and subtitle bounds | [v0.1.0](https://github.com/litil22/RenderGuard/releases/tag/v0.1.0) · [CI](https://github.com/litil22/RenderGuard/actions) |
| **[RepoReady](https://github.com/litil22/RepoReady)** | Repository readiness audits and structured CLI reports | [v0.2.0](https://github.com/litil22/RepoReady/releases/tag/v0.2.0) · [CI](https://github.com/litil22/RepoReady/actions) |
| **[SubtitleLint](https://github.com/litil22/SubtitleLint)** | SRT structure, timing, overlap and readability checks | [v0.1.0](https://github.com/litil22/SubtitleLint/releases/tag/v0.1.0) · [CI](https://github.com/litil22/SubtitleLint/actions) |
| **[TabularGuard](https://github.com/litil22/TabularGuard)** | CSV validation and spreadsheet formula risk reports | [v0.1.0](https://github.com/litil22/TabularGuard/releases/tag/v0.1.0) · [CI](https://github.com/litil22/TabularGuard/actions) |
| **[Hindi Short Script Helper](https://github.com/litil22/hindi-short-script-helper)** | Hindi/Hinglish narration timing and script checks | [CI](https://github.com/litil22/hindi-short-script-helper/actions) |

### Data quality and research toolkit

| Project | Purpose |
| :-- | :-- |
| [EvidenceLedger](https://github.com/litil22/EvidenceLedger) | Offline SHA-256 provenance and integrity manifests |
| [GeoCoverageAudit](https://github.com/litil22/GeoCoverageAudit) | Geographic coverage and GeoJSON validation |
| [MarketSeriesAudit](https://github.com/litil22/MarketSeriesAudit) | Comparable commodity price-series validation |
| [SourceFreshWatch](https://github.com/litil22/SourceFreshWatch) | Bounded RSS, Atom and JSON source freshness checks |
| [QuietDocIndex](https://github.com/litil22/QuietDocIndex) | Local SQLite full-text indexing and document search |

All five are MIT-licensed Python tools with install instructions, synthetic examples, regression suites and passing hosted CI.

### Accepted upstream contributions

| Project | Contribution |
| :-- | :-- |
| [JudgeSense #60](https://github.com/rohithreddybc/judgeSense/pull/60) | **Merged** — precise submission-directory diagnostics and regression tests |
| [AGY Anti-Drift #15](https://github.com/UnknownObject777/agy-anti-drift/pull/15) | **Merged** — read-only telemetry reporting CLI with 40 tests |
| [Lockfile Lint #256](https://github.com/lirantal/lockfile-lint/pull/256) | **Merged** — parser-selection error handling for in-memory lockfiles |
| [Licenseye #34](https://github.com/lirantal/licenseye/pull/34) | **Merged** — deterministic CSV license-count exports |
| [CodeClone #76](https://github.com/Sanjays2402/codeclone/pull/76) | **Merged** — MinHash deduplication threshold correction, seven regressions and passing CI |
| [Mycel #91](https://github.com/MycelLayer/Mycel/pull/91) | **Merged** — tracked-label validation, first community PR; seven tests independently verified by the maintainer |
| [Data Forge #12](https://github.com/Sanjays2402/data-forge/pull/12) | **Merged** — JSON Lines / NDJSON support with line-number errors; all 11 tests independently verified by the maintainer |

### Selected work under review

- [OpenVidStudio #295](https://github.com/AnayDhawan/openvidstudio/pull/295) — dark brand palette extraction; 22 focused tests and 1,130 local checks passed (15 skipped), upstream CI pending.

- [Sunbird SERVE #326](https://github.com/Sunbird-Serve/sunbird-serve-ui/pull/326) — admin error handling; 45 regression tests and six rendered browser failure/retry cases verified.

- [Alibaba MNN #5530](https://github.com/alibaba/MNN/pull/5530) — native ONNX Upsample channel-scaling validation; reproduced four cases and verified regression tests.

- [Cloudflare AI #713](https://github.com/cloudflare/ai/pull/713) — documented Workers AI error status mapping; 823 affected unit tests passed.
- [Ansible Dispatcherd #235](https://github.com/ansible/dispatcherd/pull/235) — stale worker result handling; all nine fork CI jobs passed.
- [GSA-TTS DevCrew #121](https://github.com/GSA-TTS/devCrew_s1/pull/121) — RICE score input validation for the US GSA's open-source agent tooling.
- [Bilingual Invoice Evals #6](https://github.com/hassan-IG/bilingual-invoice-evals/pull/6) — synthetic bidirectional formatting regression tests; 22 exact-head tests and hosted CI passed, 24 tests with latest main.
- [Video64 #25](https://github.com/ShaelRiley/v64/pull/25) — video-track duration fix; 160 JavaScript tests passed.
- [Apfel MCP #16](https://github.com/Arthur-Ficial/apfel-mcp/pull/16) — bounded offline manual-page lookup.
- [Splat Studio #170](https://github.com/CodeByKeegan/splat-studio/pull/170) — ZIP64 viewer diagnostics and API regression.

Drafts: [Axios #11698](https://github.com/axios/axios/pull/11698) (rate-limit timer cleanup, full gate pending) · [WT-Leeks #27](https://github.com/pixtolero/wt-leeks/pull/27)

**Issue verification:** [Webpack #24753](https://github.com/webpack/webpack/issues/24753) — reproduced the reporter's HTML minifier example on current main; confirmed it already passes and avoided a redundant PR.

### Technical focus

**Languages used in projects and contributions:** Python · JavaScript · TypeScript · C++

**Areas:** command-line interfaces · software testing & CI · data quality · video tooling · AI agents & LLM evaluation · cloud infrastructure and machine-learning tooling

**Approach:** reproducible evidence, focused changes, local-first processing and clear documentation.

---

Feedback and reproducible issue reports are welcome. Linked PRs document test results, AI-assisted development where applicable, and upstream review status.
