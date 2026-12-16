# Anatole Zhou

How do we know a browser agent completed a task, a benchmark measured what it claims, or a Python release is consistent across platforms? I build developer tools and reproducible tests to check those claims in AI evaluation, software testing, and research.

## Research map

See the [repository ecosystem review](https://github.com/ingijy/reproducibility-portfolio/blob/docs/repository-ecosystem-review-20261216/docs/REPOSITORY_ECOSYSTEM_REVIEW.md) for project roles, evidence standards, maturity boundaries, and prioritized next steps.

## Selected projects

| Project | What it does |
| --- | --- |
| [Browser Agent Eval](https://github.com/ingijy/browser-agent-eval) | Evaluates whether a browser agent actually leaves a simulated shopping task in the requested final state, using an independent verifier. |
| [HAR Replay Check](https://github.com/ingijy/har-replay-check) | An offline preflight tool for detecting response-selection and incomplete-recording risks in Playwright HAR fixtures. |
| [Wheel Deps Diff](https://github.com/ingijy/wheel-deps-diff) | Compares dependency metadata across platform wheels from one release to identify potential universal-lock inconsistencies. |
| [FieldWeave](https://github.com/ingijy/reproducibility-portfolio/tree/main/projects/fieldweave) | A local-first reporting QA tool. [v0.6.0](https://github.com/ingijy/reproducibility-portfolio/pull/5) adds source-cited numeric subset checks with Decimal arithmetic; semantic matching and product-market fit remain unvalidated. |

## Independent products

- [Ownsteps](https://github.com/ingijy/ownsteps) — a Chrome extension that turns browser workflows into editable step-by-step guides with screenshots. [Website](https://ingijy.com/ownsteps/).
- [Ownchats](https://github.com/ingijy/ownchats) — a Chrome extension that exports ChatGPT and Claude conversations to Word, PDF, Markdown, or HTML locally, with a message-count receipt. [Website](https://ingijy.com/ownchats/).

## Open-source contributions

- **playwright-advanced-har** — opt-in round-robin selection among tied HAR matches and improved matching for identical nonempty POST bodies. [PR #143](https://github.com/NoamGaash/playwright-advanced-har/pull/143) · [PR #144](https://github.com/NoamGaash/playwright-advanced-har/pull/144) · included in [v1.5.0](https://github.com/NoamGaash/playwright-advanced-har/releases/tag/v1.5.0).
- **pywrkr** — diagnostics explaining why unsupported WebSocket and other URLs are skipped during HAR processing. [PR #401](https://github.com/kurok/pywrkr/pull/401) · included in [v3.0.0](https://github.com/kurok/pywrkr/releases/tag/v3.0.0).

## Research and reproducibility

- [Reproducibility Portfolio](https://github.com/ingijy/reproducibility-portfolio) — reproducible software-testing research, independent checks of published results, and an evidence register. The [Python property-based testing study](https://github.com/ingijy/reproducibility-portfolio/tree/main/studies/python-pbt) distinguishes recovered published results from exploratory reanalysis.
- [VWC Research](https://github.com/ingijy/vwc-research) — computational graph-theory exploration with certificates and Lean proofs.

I use AI extensively in implementation, analysis, and documentation. I distinguish AI-executed checks from personal manual work, and document verification scope, evidence, and limitations in the relevant repositories.

**Open to collaboration on AI evaluation, developer tools, and research software.**

Email me at [j67089430@gmail.com](mailto:j67089430@gmail.com).
