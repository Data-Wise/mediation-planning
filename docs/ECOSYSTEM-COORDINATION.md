# Mediationverse Ecosystem Coordination

> **Historical design (reviewed 2026-10-26).** Dates and version examples below are from the 2025 plan and are not current; the dependency-compatibility matrix is maintained.
> For live state use [`ECOSYSTEM-MANIFEST.yaml`](../ECOSYSTEM-MANIFEST.yaml) and [`PROJECT-HUB.md`](../PROJECT-HUB.md); rforge generates dependency order and CRAN sequence.

This document provides coordination guidelines for the mediationverse multi-package ecosystem.

---

## Package Dependency Graph

```
mediationverse (meta-package)
|
+-- Imports all packages for user convenience
|
+------------------------------------------------------------------+
|                                                                  |
v                                                                  v
medfit (foundation)                                           medsim (simulation)
|   - S7 classes: MediationData, SerialMediationData              |
|   - Functions: extract_mediation(), fit_mediation(),            |
|                bootstrap_mediation()                            |
|                                                                  |
+----------------+----------------+----------------+               |
|                |                |                |               |
v                v                v                v               |
probmed      RMediation      medrobust      (future packages)      |
- P_med        - DOP/MBCO CIs   - Sensitivity     ...              |
- Uses medfit  - Uses medfit    - Suggests medfit                  |
               extraction       for naive est.                     |
                                                                   |
<------------------------------------------------------------------+
      medsim can test any mediation method
```

---

## Version Compatibility Matrix

| medfit | probmed | RMediation | medrobust | medsim | Status |
|--------|---------|------------|-----------|--------|--------|
| 0.1.x  | 0.2.x   | 1.5.x      | 0.2.x     | 0.1.x  | Development (2025, historical) |
| 0.2.x  | 0.3.x   | 1.6.x      | 0.3.x     | 0.2.x  | Planned: lmer support |
| 0.7.x  | 0.3.x   | 1.7.x      | 0.4.x     | 0.5.x  | Released 2026-10-10 (GitHub) |
| 0.8.x  | 0.3.x   | 1.7.x      | 0.4.x     | 0.5.x  | Released 2026-10-11 (GitHub; r-universe verified 2026-10-12) |
| 0.26.x | 0.7.x   | 1.11.x     | 0.4.x     | 0.7.x  | Released 2026-12-24 (GitHub) |
| 1.0.x  | 1.0.x   | 2.0.x      | 1.0.x     | 1.0.x  | Stable release target |

The 0.8.x row retains the 0.7.x dependent version ranges as compatibility intent. [medfit 0.8.0](https://github.com/Data-Wise/medfit/releases/tag/v0.8.0) adds nonlinear native SEM constraints, `mbco_sem(paths = )`, and `SEMFit` methods. Release checks recorded in medfit `.STATUS` passed for probmed and RMediation; mediationverse had 36 passing tests. missingmed was not run for this release because the check environment needed lavaan >= 0.7-3. medfit 0.8.0 is GitHub/r-universe only: CRAN remains at 0.3.2, so RMediation CRAN release work that requires newer medfit features remains blocked. See medfit `planning/specs/GRILL-0.8.0-release-2026-10-11.md` (R1) and `.STATUS` (`release_0.8.0`).

The 0.26.x row lists the dependents' current releases; the versions between 0.8.x and 0.26.x have no row. [medfit 0.26.0](https://github.com/Data-Wise/medfit/releases/tag/v0.26.0) changes no class property that a dependent reads (medfit's `test-dependents-contract.R` passes). probmed 0.7.3 was run against the 0.26.0 code for medfit's comparison article. The test suites of the dependents were not run for this release.

### Current Versions — generated, not hand-maintained

> Live per-package versions, branches, and status are **not** tabulated here (they
> drift). Generate the current snapshot:
>
> ```bash
> cd ~/projects/r-packages && /rforge:status      # or :thorough for the full rollup
> ```
>
> Each package's `.STATUS` file is the source of truth `/rforge:status` reads. The
> matrix above is *design intent* (which versions are meant to work together), which
> is why it stays in this prose doc. See [RFORGE-COMMANDS.md](RFORGE-COMMANDS.md).

---

## Change Propagation Workflow

### When medfit Changes

```
+-------------------+
| 1. Make changes   |
|    in medfit      |
+--------+----------+
         |
         v
+-------------------+
| 2. Update         |
|    NEWS.md        |
+--------+----------+
         |
         v
+-------------------+
| 3. Run revdepcheck|    revdepcheck::revdep_check()
|    locally        |
+--------+----------+
         |
         v
+-------------------+
| 4. All pass?      |--No--> Fix issues or notify dependents
+--------+----------+
         | Yes
         v
+-------------------+
| 5. For breaking   |
|    changes:       |
|    - Create issue |
|    - 2 month      |
|      notice       |
+--------+----------+
         |
         v
+-------------------+
| 6. Release medfit |
+--------+----------+
         |
         v
+-------------------+
| 7. Dependent pkgs |
|    update & test  |
+-------------------+
```

### Breaking Change Protocol

1. **Announce** - Create GitHub issue in medfit with breaking change notice
2. **Timeline** - Minimum 2 months before removal of deprecated features
3. **Deprecation** - Use `lifecycle::deprecate_warn()` for soft deprecation
4. **Migration Guide** - Document migration path in vignette or NEWS.md
5. **Coordinate** - Schedule dependent package updates before release

### Non-Breaking Change Protocol

1. **Document** - Update NEWS.md with feature description
2. **Test** - Run `revdepcheck::revdep_check()` to verify no breakage
3. **Release** - Can release independently
4. **Notify** - Optional: inform dependent packages of new features

---

## Release Coordination Timeline

### Quarterly Release Schedule

The 2025 quarterly table (medfit v0.1.0 to v1.0.0) was a plan, not the record, and is removed. Current versions, CRAN state and holds: [`ECOSYSTEM-MANIFEST.yaml`](../ECOSYSTEM-MANIFEST.yaml), [`PROJECT-HUB.md`](../PROJECT-HUB.md).

### Release Checklist (medfit)

Before any medfit release:

- [ ] All tests passing (`devtools::test()`)
- [ ] R CMD check passing (`devtools::check()`)
- [ ] NEWS.md updated with all changes
- [ ] Reverse dependency check passed:
  ```r
  revdepcheck::revdep_check(num_workers = 4)
  ```
- [ ] Version bumped (`usethis::use_version()`)
- [ ] For breaking changes:
  - [ ] 2-month notice given
  - [ ] Migration guide written
  - [ ] Dependent packages notified

### Release Checklist (Dependent Packages)

Before any probmed/RMediation/medrobust release:

- [ ] All tests passing with CRAN medfit version
- [ ] All tests passing with medfit @main:
  ```r
  remotes::install_github("data-wise/medfit@main")
  devtools::test()
  ```
- [ ] NEWS.md updated with ecosystem notes
- [ ] DESCRIPTION has correct medfit version requirement
- [ ] Version bumped

---

## Cross-Package CI/CD

### GitHub Actions Setup

**In medfit** (`.github/workflows/revdep-check.yaml`):

```yaml
name: Reverse Dependency Check
on:
  workflow_dispatch:
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sunday

jobs:
  revdep:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: r-lib/actions/setup-r@v2
      - uses: r-lib/actions/setup-r-dependencies@v2
      - name: Install revdepcheck
        run: install.packages("revdepcheck")
        shell: Rscript {0}
      - name: Check reverse dependencies
        run: revdepcheck::revdep_check(num_workers = 4)
        shell: Rscript {0}
      - name: Upload results
        uses: actions/upload-artifact@v4
        with:
          name: revdep-results
          path: revdep/
```

**In dependent packages** (add to R-CMD-check.yaml):

```yaml
      # After standard check, also test with medfit dev
      - name: Test with medfit @main
        run: |
          remotes::install_github("data-wise/medfit@main")
          devtools::test()
        shell: Rscript {0}
```

---

## Package Locations

| Package | GitHub | Website | Local Development |
|---------|--------|---------|-------------------|
| medfit | [data-wise/medfit](https://github.com/data-wise/medfit) | [Website](https://data-wise.github.io/medfit/) | GoogleDrive/packages/medfit/ |
| probmed | [data-wise/probmed](https://github.com/data-wise/probmed) | [Website](https://data-wise.github.io/probmed/) | GoogleDrive/packages/probmed/ |
| RMediation | [data-wise/rmediation](https://github.com/data-wise/rmediation) | [Website](https://data-wise.github.io/rmediation/) | GoogleDrive/packages/rmediation/ |
| medrobust | [data-wise/medrobust](https://github.com/data-wise/medrobust) | [Website](https://data-wise.github.io/medrobust/) | GoogleDrive/packages/medrobust/ |
| medsim | [data-wise/medsim](https://github.com/data-wise/medsim) | [Website](https://data-wise.github.io/medsim/) | GoogleDrive/packages/medsim/ |
| mediationverse | [data-wise/mediationverse](https://github.com/data-wise/mediationverse) | [Website](https://data-wise.github.io/mediationverse/) | GoogleDrive/packages/mediationverse/ |

---

## Website Standards

The [Yazd site standard](../standards/site/README.md), [scientific documentation standard](../standards/site/DOCUMENTATION-STANDARD.md) and [QA and rollout plan](../standards/site/QA-AND-ROLLOUT.md) consolidate the existing written V1 decisions and identify proposed documentation and rollout requirements for MediationVerse pkgdown sites. rforge's existing `yazd-standard v1` bundle and D1–D29 decisions remain authoritative; new requirements do not become automated checks or package adoption instructions without separate approval. Preserve all existing hex logos; no package-site change is authorized by this standards documentation alone. The former academic-blue/Litera recommendation is historical and must not be used to override the approved V1 SCSS.

<details>
<summary>Historical 2025 website guidance (not current adoption instructions)</summary>

All package websites follow consistent mediationverse branding:

### Navbar Structure
All packages include these menus:
- **Home** | **Reference** | **Articles** | **Ecosystem** | **Status** | **News** | **GitHub**

### Ecosystem Dropdown
Links to all packages:
- mediationverse (Meta-package)
- medfit (Foundation)
- probmed (P_med Effect Size)
- RMediation (Confidence Intervals)
- medrobust (Sensitivity Analysis)
- medsim (Simulation Infrastructure)

### Status Dropdown
Links to:
- Package Status Dashboard (STATUS.md)
- Development Roadmap
- Contributing Guide

### Styling
- **Primary Color**: #0054AD (Academic blue)
- **Fonts**: Inter, Montserrat, Fira Code
- **Theme**: Bootstrap 5 with Litera bootswatch

---

</details>

---

## Communication Channels

| Purpose | Location |
|---------|----------|
| Package-specific bugs/features | GitHub Issues in each repo |
| Ecosystem-wide design discussions | GitHub Discussions in medfit |
| Breaking change announcements | GitHub Issues in medfit + NEWS.md |
| Planning documents | `~/projects/r-packages/mediation-planning/` (this hub) |

---

## S7 Class Stability

### Stable (Do Not Change Without Major Version Bump)

| Class | Package | Properties (stable) |
|-------|---------|---------------------|
| MediationData | medfit | a_path, b_path, c_prime, estimates, vcov |
| BootstrapResult | medfit | estimate, ci_lower, ci_upper, boot_estimates, method |

### Shipped and experimental classes

Current medfit state (2026-12-24): CRAN 0.21.3 (2026-11-28); GitHub 0.26.0 (2026-12-24; releases after 0.21.3 are GitHub only, CRAN on hold).

| Class | Package | Notes |
|-------|---------|-------|
| SerialMediationData | medfit | Shipped; stable since v0.2.0 |
| InteractionMediationData | medfit | Shipped (X × M four-way decomposition) |
| ParallelMediationData | medfit | Shipped |
| JointMediationData | medfit | Shipped (several mediators with X × M products) |
| ClusterMediationData | medfit | Shipped (cluster-level treatment, lmer engine) |
| SEMFit | medfit | Shipped (fit from the sem engine) |
| TwoLevelMediationData | medfit | Shipped, experimental API (two-level 1-1-1) |
| TwoLevelParallelMediationData | medfit | Shipped, experimental API (two-level parallel mediators) |

---

## Semantic Versioning Policy

All packages follow semantic versioning: `MAJOR.MINOR.PATCH`

| Change Type | Version Bump | Example | Notice Required |
|-------------|--------------|---------|-----------------|
| Breaking S7 class changes | MAJOR | 1.0.0 -> 2.0.0 | 2 months |
| Breaking function signature | MAJOR | 1.0.0 -> 2.0.0 | 2 months |
| New non-breaking features | MINOR | 1.0.0 -> 1.1.0 | None |
| Bug fixes | PATCH | 1.0.0 -> 1.0.1 | None |
| Development version | .9000 suffix | 1.0.0.9000 | N/A |

---

## Monthly Ecosystem Sync

See [MONTHLY-CHECKLIST.md](MONTHLY-CHECKLIST.md) for recurring tasks (in same folder).

---

## Appendix: medfit ↔ dependents API compatibility

> Merged 2026-06-10 from `medfit/planning/ECOSYSTEM.md` (originally 2025-12-03)
> during planning consolidation. Kept here as the canonical record of what the
> medfit foundation provides and how the historic probmed/RMediation integrations
> were performed. medfit retains a pointer stub.

### What medfit provides

**Classes (current, 0.24.2):** `MediationData`, `InteractionMediationData`,
`SerialMediationData`, `ParallelMediationData`, `JointMediationData`,
`ClusterMediationData`, `TwoLevelMediationData`, `TwoLevelParallelMediationData`,
`SEMFit`, `BootstrapResult`. The 2025 design below (`Decomposition`,
`estimate_mediation()`) is the historical plan, not the shipped API.

**Functions (MVP):** `fit_mediation()`, `extract_mediation()` (lm/glm + lavaan),
`bootstrap_mediation()`.

**Functions (post-MVP):** `estimate_mediation()` — unified interface with
`effects = "natural"|"controlled"|"interventional"` and
`engine = "regression"|"gformula"|"ipw"|"tmle"`.

| Engine | Package | Method | Status |
|--------|---------|--------|--------|
| `regression` | (internal) | VanderWeele closed-form | MVP default |
| `gformula` | CMAverse | G-computation | Planned |
| `ipw` | CMAverse | Inverse probability weighting | Planned |
| `tmle` | tmle3 | Targeted learning | Future |
| `dml` | DoubleML | Double machine learning | Future |

### Integration status (historical)

- **probmed** — ✅ migrated to `medfit::MediationData`; ~1,568 lines of duplicate
  extraction removed; re-exports `extract_mediation`; `pmed()` methods updated.
- **RMediation** — ✅ `ci()` methods for `MediationData` / `SerialMediationData`
  added (dynamic registration in `.onLoad()`); covariance extraction (PR #4).
- **medrobust** — optional medfit use for naive estimates.

### Coordination points (when changing medfit)

- **Changing `MediationData` / `BootstrapResult`:** check probmed + RMediation
  uses, update simultaneously, bump MAJOR (breaking). See Semantic Versioning above.
- **Changing `extract_mediation()` / `bootstrap_mediation()`:** check probmed's
  formula interface + RMediation's uses; preserve backward compatibility; document
  in `NEWS.md`.
- **Adding engines (lmer/brms, or adapters):** add to `Suggests`, follow the
  `.adapter_template()` contract, register in `.engine_registry` at `.onLoad()`,
  add skip-if-not-installed tests, announce across dependents.

---

*Last Updated: 2026-12-24 (medfit state brought to 0.26.0; merged medfit/planning/ECOSYSTEM.md 2026-06-10; live versions now via `/rforge:status`)*
