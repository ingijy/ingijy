# Anatole Zhou

I am a second-year undergraduate at **Zhejiang University of Science and Technology (ZUST)**. My interests are software testing, reproducibility, and research software that other people can inspect and run.

My [reproducibility portfolio](https://github.com/ingijy/reproducibility-portfolio) connects public contributions to upstream decisions, executable checks, and a bounded research-data study.

## Selected work

- **HAR replay behavior:** [playwright-advanced-har #143](https://github.com/NoamGaash/playwright-advanced-har/pull/143) adds opt-in round-robin replay for tied matches. [#144](https://github.com/NoamGaash/playwright-advanced-har/pull/144) handles identical nonempty POST bodies before JSON parsing. Maintainers merged both and included them in [v1.5.0](https://github.com/NoamGaash/playwright-advanced-har/releases/tag/v1.5.0).
- **Failure diagnostics:** [pywrkr #401](https://github.com/kurok/pywrkr/pull/401), released in [v3.0.0](https://github.com/kurok/pywrkr/releases/tag/v3.0.0), explains skipped unsupported URLs during HAR processing.
- **An inspectable tool:** [HAR Replay Check](https://github.com/ingijy/har-replay-check) analyzes HAR files offline for modeled replay risks, with examples and public CI.
- **Research reproducibility:** the [Python property-based testing study](https://github.com/ingijy/reproducibility-portfolio/tree/main/studies/python-pbt) checks four published numerical summaries from pinned public measurements, examines project sensitivity, and provides a [reviewer-style report](https://github.com/ingijy/reproducibility-portfolio/blob/main/studies/python-pbt/REPORT.md) and [cross-platform verification](https://github.com/ingijy/reproducibility-portfolio/actions/workflows/reproduce.yml).

## How to read the evidence

Implementation, analysis, and documentation use substantial AI assistance. Runs labeled AI-executed or automated were performed by assistants or CI, not as my personal manual reproductions. Upstream adoption establishes acceptance of particular changes; tests establish behavior within their recorded scope.

The [evidence register](https://github.com/ingijy/reproducibility-portfolio/blob/main/EVIDENCE.md) records sources and limits. My aim is a useful, checkable body of work with clear provenance.
