# Yazd site standard — MediationVerse

> **TL;DR:** Preserve the existing hex logos and the approved Inside treatment. Use rforge's bundled `yazd-standard v1` as the technical reference, and apply the documentation and accessibility rules below before proposing any visual rollout.

**Status:** Draft for owner review, 2026-12-28. This document consolidates the already-recorded V1 decisions; proposed refinements are explicitly marked. It does not change the bundle version, adopt new artwork, or authorize deployments.

## 1. Scope and authority

- Applies to pkgdown documentation for the seven R packages listed in [the ecosystem manifest](../../ECOSYSTEM-MANIFEST.yaml), including the mediationverse hub. The planning repository holds the prose, but is not a pkgdown package.
- [rforge's own Material site](https://github.com/Data-Wise/rforge/blob/main/docs/reference/adhd-design-system.md) remains governed by its own ADHD design system (D25).
- The source of the shared SCSS is [rforge's bundled stylesheet](https://github.com/Data-Wise/rforge/blob/main/lib/sitestd_assets/extra.scss), not another package's stylesheet. See [specification](https://github.com/Data-Wise/rforge/blob/main/SPEC-yazd-site-standard-2026-12-19.md), [decision ledger D1–D29](https://github.com/Data-Wise/rforge/blob/main/GRILL-yazd-site-standard-2026-12-19.md) and [checker documentation](https://github.com/Data-Wise/rforge/blob/main/docs/guides/site-standard.md).
- The shipped web palette is authoritative for websites (D1); the artwork palette is distinct. Do not recolor the artwork to match the web tokens. The local-only branding Design Guide is not available at a verified remote ref; reconcile it separately when the owner publishes it. Do not invent provenance.
- Historical generic MkDocs guidance still applies to non-pkgdown projects where relevant. For MediationVerse pkgdown websites, this standard takes precedence over the old academic-blue/Litera advice in the coordination document.

### Ownership

| Concern | Authority |
|---|---|
| Written web and documentation standard | This directory |
| Bundled SCSS, offline checker, machine-readable rules | rforge |
| Package identities, SVG/PNG artwork and licensing | Owner-approved asset sources in package repositories |
| Package-specific content, examples, rendered QA and publication | Individual package repositories |
| Versions/status/releases | Manifest, package DESCRIPTION/.STATUS, rforge; never duplicate manually as current truth |

## 2. Visual identity and assets

| ID | Requirement | Acceptance | Severity |
|---|---|---|---|
| YZ-B01 | Preserve all seven existing official hex logos, English and Persian lockups, colors and proportions. | Review diff: no artwork, names, favicon or logo changes in this phase. | Owner gate |
| YZ-B02 | Inside treatment remains the approved direction (D24). Original/External Nastaliq remain proposals. | No new treatment without explicit owner approval. | Owner gate |
| YZ-B03 | Preserve the established SVG brand-mark contract. | rforge standard-mark: parseable SVG, no DTD/entities, size ≤5 MB and exact viewBox `-30 0 460 460` for `pkgdown/brand/*.svg`. | Error (existing checker) |
| YZ-B04 | Preserve favicon integrity and scope. | rforge standard-favicon: square valid PNGs, valid webmanifest and referenced sizes/files. Render release/dev favicon URLs. | Error for existing checker findings; human review for rendered URLs |
| YZ-B05 | Proposed later: derive text-free small icons from existing approved marks without replacing them. | Distinct silhouette at 24 and 32 px, 48 px optional; no tiny lettering. Compare light/dark and mobile. Separate approval before asset adoption. | Proposal |
| YZ-B06 | Preserve artwork licensing and provenance. | Source license and reachable repository ref recorded before bundling new marks; never bundle font files under a conflicting license (D20). | Owner gate |

Logo width is **not enforced** in rforge v1. For proposed small-icon cards, use a common optical footprint, not a forced official hex sticker size. A site may retain its existing large logo when it passes rendered layout checks. Any later numeric default must be approved and should not rescale the source artwork.

## 3. Web tokens and typography

Use CSS variables from the bundle, not duplicated hex literals in package-local rules. Do not hand-edit the marked core block.

| Token | Light | Dark |
|---|---|---|
| page | #FFFCF6 | #121528 |
| panel | #FBF7EC | #1B2037 |
| ink | #1D1946 | #F6EFDC |
| link | #0B5D5E | #7FD6D2 |
| muted | #4A4D50 | #C3C9DC |
| rule | #D5DBE3 | #3B4466 |
| edge | #0B5D5E | #F6EFDC |
| code | #EDF5F2 | #22283F |
| code ink | #1F2A27 | #E6E9F2 |
| inline code | #232044 | #FFE3AF |
| code comment | #4F5B57 | #B4BDD6 |
| code string | #00665F | #79DECC |
| code function | #3C4194 | #FFCB80 |
| code number | #6B2F8F | #D9A8F0 |
| action | #F4F7FB | #22283F |
| action bar | #0054AD | #8AB8FF |

Indigo (#1D1946) and ochre (#C8902E) form the shared navigation identity. Navbar text is white; selected items use teal. Retain Inter body, Montserrat headings and Fira Code monospace with the bundled metric-adjusted fallbacks. Respect system preference and saved theme choice, reduced motion, keyboard access and reading order. The light-switch convention is advisory in the existing checker; do not claim it is prohibited.

**Contrast method:** sRGB channels linearized at 0.04045, relative luminance = 0.2126 R + 0.7152 G + 0.0722 B; ratio = (Llighter + 0.05)/(Ldarker + 0.05). Check actual foreground/background pairs at every interactive state, not a token in isolation. WCAG 2.2 AA targets: 4.5:1 normal text, 3:1 large text and relevant non-text UI. See [WCAG 2.2](https://www.w3.org/TR/WCAG22/).

| Representative pair | Computed ratio |
|---|---:|
| Light ink/page | 16.02:1 |
| Light link/page | 7.48:1 |
| Light muted/page | 8.31:1 |
| Light code ink/code | 13.35:1 |
| Dark ink/page | 15.73:1 |
| Dark link/page | 10.70:1 |
| Dark muted/page | 10.92:1 |
| Dark code ink/code | 11.99:1 |
| White/indigo navbar | 16.41:1 |
| White/teal active navigation | 7.66:1 |
| Ochre/ivory | 2.44:1 |

These are static sample calculations, **not** a whole-page compliance verdict. Proposed refinement: reserve ochre on ivory and other low-contrast pairs for nonessential decoration; never use them alone for normal text, focus, controls or data interpretation.

## 4. Structure and interaction

| ID | Requirement | Validation | Status |
|---|---|---|---|
| YZ-S01 | Core block and package-local block only. | Exact markers/order and normalized core hash; no rules outside blocks. | Existing error check |
| YZ-S02 | Bootstrap 5/bslib; no stock Bootswatch/preset or incompatible template keys. | rforge standard-template. | Existing error check |
| YZ-S03 | Package build exclusions. | rforge standard-buildignore checks `.Rbuildignore` for `_pkgdown.yml` and `pkgdown/`. | Existing warning |
| YZ-S04 | Consistent badge provenance and placement; no invented publication/status claims. | Existing [badge spec](https://github.com/Data-Wise/rforge/blob/main/SPEC-badge-sync-standard-2026-12-19.md) and audit; sidebar report-only (D22). | Existing warn/info |
| YZ-S05 | Avoid decorative emoji in README, NEWS and site-index prose. | Existing standard-emoji scan (code ignored). | Existing warning |
| YZ-S06 | Example-first home with package purpose, clear actions and a task-oriented route to guides/reference. | Human review and runnable example as in [documentation standard](DOCUMENTATION-STANDARD.md). | Proposed content gate |
| YZ-S07 | Prefer short, stable navigation: Home, Start, Methods/Guides, Reference, Project/Ecosystem; add Cookbook only where useful. | No more than 8 left items and aim for ≤7 links per group; exceptions documented for complex reference groups; distinct labels, no duplicated menu entries. | Human guidance from V1 spec; not checker-enforced |
| YZ-S08 | Preserve package-local components and tested workflows; no decorative layout churn. | Diff review plus screenshots and functional checks. | Proposed review gate |
| YZ-S09 | Responsive and accessible UI. | Keyboard order/focus, 24 CSS px target minimum or WCAG exception, zoom, dark/light, no unintentional overflow. | Proposed rendered gate |
| YZ-S10 | Release/dev documentation must be distinguishable. | Version banner, correct install command and site links; check release and dev base paths, including mobile. | Proposed rendered gate |

Use existing headings and cards where possible. Keep one primary action per content region; avoid redundant "learn more", status badges or decorative icon repetition. Use source data or textual descriptions when color depicts meaning. Long equations and tables may scroll within their own container; never force the entire page to scroll horizontally.

## 5. Adoption and changes

Run from an opted-in package root:

```yaml
site:
  profile: mediationverse
```

```text
/rforge:docs:check --standard --fail-on error
```

The command above is opt-in, offline, single-package, advisory by default unless a fail threshold is set. An INCOMPLETE verdict is not a pass. Do not use `--eco` with `--standard`. Any proposed content or rendered checks above are **not** implemented by the existing checker merely because they are written here.

Do not modify package sites in this standards PR. See [rollout and QA](QA-AND-ROLLOUT.md). A shared core change requires an approved rforge PR, independent bundle version increment and previewed patches (D21/D28). The present draft requires no version increment. The package-local block is the only permitted location for package-specific SCSS.

## 6. References and evidence

- Existing implementation and limits: [rforge checker guide](https://github.com/Data-Wise/rforge/blob/main/docs/guides/site-standard.md).
- Decisions D1, D3, D20–D28: [grill ledger](https://github.com/Data-Wise/rforge/blob/main/GRILL-yazd-site-standard-2026-12-19.md).
- Baseline technical identity: [bundled SCSS](https://github.com/Data-Wise/rforge/blob/main/lib/sitestd_assets/extra.scss).
- Site-specific evidence and proposed acceptance record: [QA and rollout](QA-AND-ROLLOUT.md).
