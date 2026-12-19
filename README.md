# Anatole Zhou

I maintain open-source tools for Playwright tests and Python releases. I also work on browser-agent evaluation and reproducible research.

## Tools I maintain

### [HAR Replay Check](https://github.com/ingijy/har-replay-check)

A test adds an item to a cart. The next request returns HTTP 200, but the cart is still empty. This offline checker shows which recorded response Playwright is likely to select and flags missing response bodies.

[Try one recording](https://github.com/ingijy/har-replay-check#check-one-recording) · [Release v0.2.0](https://github.com/ingijy/har-replay-check/releases/tag/v0.2.0) · [Compare with Playwright](https://github.com/ingijy/har-replay-check/tree/main/study) · [Redirect regression and fix](https://github.com/ingijy/har-replay-check/pull/5)

### [Wheel Deps Diff](https://github.com/ingijy/wheel-deps-diff)

A universal lockfile can miss a Linux dependency when the resolver reads metadata from a Windows wheel. This CLI and GitHub Action compare the declarations before upload.

[Try the ecCodes case](https://github.com/ingijy/wheel-deps-diff/blob/main/study/eccodes/preflight.md) · [Release v0.1.0](https://github.com/ingijy/wheel-deps-diff/releases/tag/v0.1.0) · [Maintenance log](https://github.com/ingijy/wheel-deps-diff/blob/main/MAINTENANCE.md)

## Contributions to other projects

- **playwright-advanced-har** shipped [opt-in rotation for tied matches](https://github.com/NoamGaash/playwright-advanced-har/pull/143) and [matching identical POST bodies before parsing JSON](https://github.com/NoamGaash/playwright-advanced-har/pull/144) in [v1.5.0](https://github.com/NoamGaash/playwright-advanced-har/releases/tag/v1.5.0). A [follow-up test](https://github.com/NoamGaash/playwright-advanced-har/pull/148) checks that requests with different headers rotate independently.
- **pywrkr** shipped [diagnostics for skipped WebSocket and other unsupported URLs in HAR imports](https://github.com/kurok/pywrkr/pull/401) in [v3.0.0](https://github.com/kurok/pywrkr/releases/tag/v3.0.0).

## Experiments and research

- [Browser Agent Eval](https://github.com/ingijy/browser-agent-eval) checks the final state of a simulated shop after a browser agent acts.
- [FieldWeave](https://github.com/ingijy/reproducibility-portfolio/tree/main/projects/fieldweave) checks numeric constraints against cited reporting rules. Semantic matching remains unvalidated.
- [VWC Research](https://github.com/ingijy/vwc-research) studies graph independence polynomials with explicit examples, certificates and Lean proofs.
- [Reproducibility Portfolio](https://github.com/ingijy/reproducibility-portfolio) collects the [project map](https://github.com/ingijy/reproducibility-portfolio/blob/main/docs/REPOSITORY_ECOSYSTEM_REVIEW.md), evidence and a [reanalysis of published Python testing data](https://github.com/ingijy/reproducibility-portfolio/tree/main/studies/python-pbt).

## Independent products

[Ownsteps](https://ingijy.com/ownsteps/) turns browser workflows into editable guides with screenshots. [Ownchats](https://ingijy.com/ownchats/) exports ChatGPT and Claude conversations locally to Word, PDF, Markdown or HTML.

I use AI extensively for implementation, testing, research and writing. I document what was checked, who or what ran the checks, and what remains uncertain.

**Working on testing, agent evaluation or research software?** [j67089430@gmail.com](mailto:j67089430@gmail.com).
