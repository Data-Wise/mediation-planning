# Yazd site QA and rollout

> **TL;DR:** Audit first, preview changes one package at a time, verify rendered sites, then ask for publication approval. Existing logos are out of scope.

**Status:** Reviewed proposed rollout plan, 2026-12-28; package execution requires separate owner approval. This is a proposed implementation and verification plan, not an assertion that the websites currently pass. No package releases or checker changes are part of this standards PR.

## 1. Source baseline

Read-only GitHub content audit on 2026-12-28. The table describes inspected source files on main/dev, not a browser assessment or a full rforge run. `M` = both stylesheet markers and the mediationverse profile were found; `L` = Yazd-related stylesheet without the marked core/profile; `-` = stylesheet not found at the checked path. The two marked packages' core blocks on both main and dev exactly matched the rforge bundle text at the review baseline. Profile presence is a literal-text screen, not a strict YAML parse; core equality does not prove marker positions/outside-block validity, favicon integrity or full checker compliance.

| Repository | main | dev | Other observation |
|---|---|---|---|
| [mediationverse](https://github.com/Data-Wise/mediationverse) | M | M | Hub homepage has example and six package cards; preserve package choices and selective loading. |
| [missingmed](https://github.com/Data-Wise/missingmed) | M | M | Candidate second audit, not assumed pass beyond inspected structure/core. |
| [medfit](https://github.com/Data-Wise/medfit) | L | L | Reference visual pioneer; preserve local cookbook/guide structure. |
| [rmediation](https://github.com/Data-Wise/rmediation) | L | L | Keep method, cookbook and reference navigation. |
| [medrobust](https://github.com/Data-Wise/medrobust) | L | L | Keep sensitivity and misclassification content. |
| [medsim](https://github.com/Data-Wise/medsim) | - | L | Main still has Litera; dev has Yazd-related stylesheet without markers. Do not overwrite dev or redesign logo. |
| [probmed](https://github.com/Data-Wise/probmed) | L | L | Customized homepage and larger logo footprint; pilot last per D9. No visual regression accepted. |

### Source audit evidence (GitHub blob IDs, abbreviated)

These are file-content identifiers, not package commit IDs or deployed-website versions; capture exact branch commit IDs during individual package audits. Recorded on 2026-12-28, against rforge v2.33.1, bundle core manifest hash documented in [the visual standard](README.md).

| Repository | Ref | extra.scss | .rforge.yaml | _pkgdown.yml |
|---|---|---|---|---|
| mediationverse | main | ca7ee26f0fc3 | a8e326f4aa4d | 888b21009274 |
| mediationverse | dev | ca7ee26f0fc3 | a8e326f4aa4d | 888b21009274 |
| medfit | main | 30dbe26f7ba2 | 9220e33d6f65 | 6a9e009de130 |
| medfit | dev | 30dbe26f7ba2 | 9220e33d6f65 | 6a9e009de130 |
| rmediation | main | d97479c60a30 | cb29f8c34972 | c8cdc62431c1 |
| rmediation | dev | d97479c60a30 | cb29f8c34972 | c8cdc62431c1 |
| probmed | main | 09dcb63b0237 | absent | 3da3184e59c4 |
| probmed | dev | 09dcb63b0237 | absent | 3da3184e59c4 |
| medrobust | main | d282be2b14a1 | absent | 0af587ea6c2d |
| medrobust | dev | d282be2b14a1 | absent | 20e857f448bc |
| medsim | main | absent (404) | aed26c0fd086 | 286dffa7691f |
| medsim | dev | 6e379862fa10 | aed26c0fd086 | 1b966b9efb43 |
| missingmed | main | 091f6647fd69 | 89ed4a03135e | b4b9e09761e6 |
| missingmed | dev | 091f6647fd69 | 89ed4a03135e | b4b9e09761e6 |

All seven existing official logos were inspected through their GitHub `man/figures/logo.png` files in the initial audit. Keep every one untouched, including medsim's differing design. The artwork's unpublished local worktree is not a rollout source. No reachability or license verification of any new mark is implied by this inventory.

## 2. Gates and decisions

### G0 — written standard alignment (planning-repository PR)

- [ ] Record standards review and approval to merge the written planning documents. This is distinct from adopting new rules, changing package files, or approving a package deployment.
- [ ] Cross-reference rforge site spec and ledger; no change to approved Inside treatment, bundle hash or token values.
- [ ] Confirm whether the local branding guide should be published/amended in a separate owner-controlled step (D24/D26).
- [ ] No package website or production branch altered.

### G1 — read-only technical audit, per package/branch

Record commit, bundle version, R/pkgdown and rforge versions, and exact command.

```text
/rforge:docs:check --standard --fail-on error
```

Requires valid `.rforge.yaml` with `site.profile: mediationverse` and PyYAML, and one resolved package. A missing opt-in is evidence of INCOMPLETE, not a green result. Inspect JSON `audited`, `incomplete`, stage state, reasons, findings and coverage as well as the exit code: under `--fail-on error`, warnings alone do not fail the command, and incomplete exits 2. Resolve or document warnings and unverified badge applicability. Preserve read-only behavior; do not silently add opt-in during audit. Review separately the badge audit's not-evaluable-offline findings. For current deployment source/sitemap comparisons use the established `docs:check --site` workflow, with an explicit locally available source ref when needed; this compares sitemap routes only, not HTTP status of every page, freshness, content, deployment layout, or deployed SHA. Do not infer full link validation from this stage.

- [ ] Record all standard findings and INCOMPLETE stages.
- [ ] Classify core vs package-local rules, including any differences not represented in the V1 bundle.
- [ ] Inventory pages, source files, hidden/archive links, meaningful images and current package-specific behavior.
- [ ] Capture baseline rendered screenshots and outputs before proposing a patch. If the environment is unavailable, mark NOT RUN.

### G2 — package-specific preview (no deployment)

Use a new docs branch targeting the package's dev branch, never main. Prepare one package PR at a time; owner approval required before applying or merging any rollout patch. Standard core from rforge, local CSS within its designated markers; retain the package's tests and navigation semantics. Do not conflate a website change with a CRAN/package release or override existing submission holds.

- [ ] No changes to logo assets, package functionality, version, release/submission state, or production branches.
- [ ] Preview only proposed technical convergence changes. Document local behavior preserved and removed/replaced rule rationale.
- [ ] Review docs against DOC-01–DOC-12; each claim supported by the target release/source; no speculative package capabilities.

### G3 — rendered and scientific QA (package-side)

Run the package's established site build (non-deploy), preferably against an isolated clean tree/destination. Use the [rforge website guide](https://github.com/Data-Wise/rforge/blob/1812fcd5fb319da91cb6b7a27435264884318240/docs/guides/website.md) for supported preview/build modes rather than inventing a deployment command. Do not use a dirty worktree to publish.

| ID | Gate | Acceptance evidence |
|---|---|---|
| QA-01 | Build | Pkgdown build succeeds on the exact proposed commit; record build command, errors/warnings, use existing strict preview/leak checks where applicable, and check that no unintended planning files were rendered. |
| QA-02 | Links | Crawl internal links, fragment anchors and generated function references; no broken required links; verify release/dev base paths, canonical navigation, package and citation links. |
| QA-03 | Home first example | Execute against clean environment, record versions, compare displayed results to actual output with declared tolerance; stale or unexecuted result is not a pass. Supervised `docs:check --run-examples` covers eligible root README transcripts only, not every site example or asserted rendered result. |
| QA-04 | Content integrity | Human statistical review checks estimands, assumptions, data/model eligibility, inference, interpretation and known limitations against target API and references. |
| QA-05 | Visual baseline | Compare before/after at representative viewports 320, 375, 768 and 1280 CSS px in light/dark; verify layout, visible actions, badges, graphs, tables and formulas. No unintended clipping, overlap, loss of content or page-level sideways scroll. |
| QA-06 | Keyboard / reflow | Tab through nav/dropdowns/search/controls; visible focus, logical order, escape behavior; test 200% zoom and 320 CSS px reflow; target minimum 24 CSS px or documented accessibility exception. |
| QA-07 | Contrast | Computed token-pair evidence plus rendered contrast checks for heading/body/link/code/nav/focus and relevant graphical/UI states. Normal text ≥4.5:1, large text and applicable UI ≥3:1. Decorative exceptions labeled. |
| QA-08 | Accessibility scan | No unresolved serious/critical accessibility findings in the reviewed surfaces; record tool/version/score and manual review. Do not treat a pre-existing defect as passing just because it is not new. A perfect automated score is not proof of WCAG conformance. |
| QA-09 | Performance and stability | Compare like-for-like build/device/network conditions. Record CLS and material loading changes; investigate regression (especially logo/badge/font loading). Proposed target CLS ≤0.1 when measurable. No claim if not measured. |
| QA-10 | Theme and asset safety | System/saved theme behavior, reduced motion, readable code in both modes, meaningful alt text, correct relative assets, unchanged official hex logos. |
| QA-11 | Provenance and badges | Source URLs/version claims and official citations verified; applicable badges per existing rules; CRAN/release state not inferred from style. |
| QA-12 | Package regression | Run existing relevant docs/API examples and package checks appropriate to change; review CI for exact candidate SHA. Do not skip or report unsupported checks as passed. |

Proposed thresholds are human review gates, not currently enforced by rforge's offline checker. For full reproducibility link the exact input/ref, tool/version, command, output and timestamp per gate; a source-only pass never substitutes for rendered QA. If any required gate is NOT RUN, INCOMPLETE or FAIL, pause release and report the blocker; owner may decide a documented exception only when it does not conceal broken behavior or misleading scientific claims.

### G4 — owner review and rollout

Order: (1) mediationverse + missingmed as source-convergence baselines; (2) medfit reference pilot; (3) RMediation/medrobust; (4) medsim dev, preserving current art; (5) probmed last, preserving its bespoke homepage and validated content. Order is a proposed docs plan, not CRAN dependency order; choose only after real audit. Use one preview and PR per repo. Do not target main for direct package rollout; normal project release rules apply.

Before any publication: record approved diff, exact candidate SHA, evidence register, and owner decision for rollout. Preserve rollback to last verified site and rebuild from the previous approved source if needed. No auto-deploy permission is implied.

## 3. Evidence record (copy into each package PR)

```yaml
package: "<package>"
source_ref: "<main or dev SHA>"
candidate_ref: "<review SHA>"
site_standard: "yazd-standard v1"
checker_version: "<rforge version>"
rendered_url: "<preview URL, not public production>"
gates:
  standard: "NOT RUN"
  build: "NOT RUN"
  links: "NOT RUN"
  examples: "NOT RUN"
  statistical_review: "NOT RUN"
  responsive: "NOT RUN"
  accessibility: "NOT RUN"
  performance: "NOT RUN"
  package_ci: "NOT RUN"
  logos_unchanged: "NOT RUN"
evidence: []
known_exceptions: []
owner_approval: pending
```

Use `PASS`, `FAIL`, `INCOMPLETE`, `NOT RUN` or documented `NOT APPLICABLE`. No aggregate pass when required items are incomplete. Track version/status dynamically through the manifest and rforge, not by maintaining version lists in this file.

## 4. Follow-up to rforge (separate proposal)

The present standard does not change rforge. Potential later work: add read-only summary of relevant site gates if reliable evidence exists, introduce a preview workflow that does not overwrite package-local zones, and improve guide cross-links between the checker and this written standard. Preserve existing one-package offline contract and independent bundle versioning; new flag/rule/behavior requires its own spec, tests, review and permission. Don't duplicate the existing badge checker or build/deploy guard. Do not change rforge's Material website design in this standard.

## References

- [Yazd V1 spec and D9/D23](https://github.com/Data-Wise/rforge/blob/1812fcd5fb319da91cb6b7a27435264884318240/SPEC-yazd-site-standard-2026-12-19.md)
- [Decision ledger](https://github.com/Data-Wise/rforge/blob/1812fcd5fb319da91cb6b7a27435264884318240/GRILL-yazd-site-standard-2026-12-19.md)
- [Checker guide and actual limits](https://github.com/Data-Wise/rforge/blob/1812fcd5fb319da91cb6b7a27435264884318240/docs/guides/site-standard.md)
- [Existing ecosystem manifest](../../ECOSYSTEM-MANIFEST.yaml)
- [Scientific documentation standard](DOCUMENTATION-STANDARD.md)
