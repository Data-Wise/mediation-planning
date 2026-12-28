# MediationVerse documentation standard

> **TL;DR:** Lead with a runnable example. Let readers choose the statistical task, then document the estimand, assumptions, estimator, inference and interpretation in that order.

**Status:** Reviewed proposed package-content extension to [Yazd site standard V1](README.md), 2026-12-28; owner approval required before package rollout/enforcement. No new rforge rules or package-code/API changes are authorized by this text.

## Audience and reading paths

- **New users:** installation, first analysis, interpretation and next task.
- **Applied researchers:** method choice, worked example, diagnostics, sensitivity and reporting.
- **Methodologists:** precise estimand and assumptions, derivation, algorithms, edge cases and primary references.
- **Maintainers:** API reference, compatibility, contribution and release notes.

Use progressive disclosure: first a short answer, then a complete worked example, then technical details. Keep required caveats beside the claim or code they qualify, not hidden in a separate appendix.

## Required content

| ID | Page or section | Acceptance evidence |
|---|---|---|
| DOC-01 | Home | One-line purpose, minimal first example, expected output, actionable guide links and citation/install routes. |
| DOC-02 | Getting started | Release install instructions; distinguish GitHub/dev and R-universe binary/source availability; list prerequisites and required packages. Explicitly distinguish selective loading from installation of the whole ecosystem. |
| DOC-03 | Method selection | Task → package/function → estimand → assumptions → limitations. Do not mix causal and associational claims. |
| DOC-04 | Methods and technical notes | State assumptions, estimator and inferential target with definitions and scope. Include derivation or primary source and any known failure modes. |
| DOC-05 | Tutorials | Self-contained reproducible data; named model, inputs, code, output, interpretation and follow-up diagnostics; link to API. |
| DOC-06 | Cookbook | Task-driven short recipes for common tasks/errors; include a minimal working call, why it works, and when not to use it. |
| DOC-07 | Reference | roxygen source with complete arguments, return type/class, units, defaults, constraints, lifecycle and runnable example where appropriate. Generate Rd; never hand-edit generated files. |
| DOC-08 | Reporting | Distinguish point estimate from confidence interval or bound; identify uncertainty method, assumptions, model/data limitations, relevant sensitivity parameters and citation. |
| DOC-09 | Project | Changelog, version and source link, installation compatibility, contribution path, known limitations or roadmap. Planned capabilities are not supported features. |
| DOC-10 | Navigation | Searchable, meaningful labels; guide a reader to the next step; one canonical destination for each major topic. Shared links are generated or verified from the ecosystem manifest. |
| DOC-11 | Error handling | Show the actual symptom, likely cause and non-destructive remedy. Explain when results must not be interpreted. |
| DOC-12 | Evidence and citations | Cite foundational papers using verified DOI/URL and distinguish what a referenced method establishes from package implementation details. Cite the installed package version in reproducibility instructions. |

These are proposed human-review gates, not existing automated V1 checker results. Reuse the existing rforge `docs:check` static signature/arity and export-coverage checks where relevant, `--release-docs` for version drift, and supervised `--run-examples` for supported root README transcripts. They do not verify causal identifiability, every S3/S4/S7 method, every vignette, or arbitrary rendered output. Treat incomplete, unverified and excluded coverage explicitly; check flagged examples against their source before classifying the finding. Not every specialized package requires a separate file for every row: related content can share a page if it is discoverable, with an explicit "not applicable" rationale.

## Scientific explanation template

1. **Question and estimand.** Specify the target population, treatment contrast, mediator, outcome, time ordering, scale and conditioning/marginalization. For causal work, distinguish natural, interventional and controlled effects where relevant. In linear models, identify product-of-coefficients estimates and what they do and do not establish.
2. **Identification.** State assumptions beside the estimand: consistency, exchangeability, positivity/overlap, and the appropriate mediator–outcome/cross-world assumptions when necessary. Do not suggest regression adjustment alone establishes causal identification. Distinguish untestable assumptions from diagnostics.
3. **Estimation.** State model/engine, likelihood or estimating equation, parameters, link, handling of missingness and uncertainty. Distinguish time-varying, clustered and latent-variable structures.
4. **Inference.** State CI method, level, null, test targets, simulation/bootstrapping assumptions, convergence and warnings; distinguish identified-set bounds from sampling uncertainty.
5. **Worked example.** Start with public or bundled reproducible data; show code and actual version-matched output. Include a simple numerical interpretation on the correct scale.
6. **Limitations and reporting.** Explain when the method does not apply, diagnostics/sensitivity, reproducibility and citations. Do not label experimental implementations as validated or imply a package is published on CRAN without evidence.

### Notation conventions

Use uppercase random variables and lowercase observed values. Define treatment as X or A consistently within a page, mediator M, outcome Y, covariates C or Z. Use potential-outcome superscripts where applicable, e.g. $M^0$, $M^1$, $Y^{a,m}$, $Y^{a,M^{a^*}}$. Define any new symbol and distinguish random quantities from estimates (e.g. $\theta$ vs $\hat\theta$). For $P_{\mathrm{med}}$, specify the exact comparison, tie convention and null (0.5 for the documented superiority measure), including whether the compared potential outcomes have a specified joint distribution or are independent draws from different marginal distributions. For same-unit comparisons distinguish identification of the marginals from identification of the joint coupling. A neutral probability of 0.5 does not in general establish that the unit-level mediated effect is zero. Do not use an illustrative causal graph to imply identification it does not support.

Equations and diagrams must have a text explanation; include alt text conveying substantive relationships. Check arrows against the intended DAG. A three-node chain illustrates a mediated path, not the assertion that all direct or confounding paths are absent in every model.

## Package-specific content focus

| Package | Distinct documentation priority |
|---|---|
| mediationverse | Installation sources, selective loading, one reproducible workflow and task-based choices. |
| medfit | Shared object contracts, model fitting/extraction, engines, supported versus experimental features. |
| RMediation | Indirect-effect distributions, CI method selection, MBCO tests and reporting; no generic normal-product assumptions. |
| probmed | Exact probabilistic effect definition, tie rule, coupling/identification assumptions and sensitivity. |
| medrobust | Differential misclassification, bounds, falsification, sensitivity parameter interpretation. |
| missingmed | Distinguish multiple imputation and IPW, identify missingness assumptions and sensitivity to departures. |
| medsim | ADEMP study structure (aims, data-generating mechanisms, estimands, methods, performance measures), Monte Carlo error, seeds, failures, reproducibility and resource use. |

Do not use this table as a claim that any specific method has been implemented in the installed release; the relevant version's docs and code are the authority.

## Reproducibility rules

- Code uses supported R versions and the package's actual exported API, namespacing where ambiguity is possible.
- Prefer the same public example across related pages only when it supports the method; include expected output captured from a clean, version-recorded run.
- Set seeds for stochastic examples; choose a modest tutorial simulation count and clearly label it illustrative if it is not sufficient for inferential conclusions. Preserve longer validation studies separately.
- State installation options accurately: CRAN release, stable GitHub release, R-universe or dev. Do not conflate availability or claim binaries on every platform.
- If examples cannot run (missing dependencies, time budget, network), report **not run/incomplete** with reason, not success.
- A "known limitation" must identify the affected version or behavior and link to relevant source evidence. Do not invent or silently erase existing caveats.
- Never use the supervised README replay as a security sandbox; run trusted code only in the approved environment and record what was actually exercised. Maintain docs sources (README.qmd/Rmd, roxygen, vignettes); rebuild generated README/Rd/site output when the source changes, using each repository's established workflow.

## Review template

For each major page record:

| Field | Evidence |
|---|---|
| URL/file and source ref | Exact branch/commit |
| Audience and purpose | One sentence |
| Claims verified | References to code/tests/papers |
| Example execution | Versions, command, output, PASS/FAIL/NOT RUN |
| Accessibility | Keyboard/zoom/phone/light/dark check and result |
| Open limitations | Specific owner decisions or remaining work |

Continue with [QA and rollout](QA-AND-ROLLOUT.md). The generic [R development standards](../../specs/DEVELOPMENT-STANDARDS.md) remain applicable to coding and testing.
