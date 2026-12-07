# Ensemble Data Assimilation

> Last updated 2026-11-30. Based on the same repo commits as the individual `claude/*.md` files.
>
> **Covers:** LocalEnsembleDA driver, EnsembleObserversBase / NonlinearEnsembleObservers / LinearEnsembleObservers, split observer/solver runs, obs redistribution, EnsembleApplication / TemplatedEnsembleApplication, EnsMeanAndVariance, EnsRecenter, EnsembleInflation, LocalEnsembleSolver, DeterministicLETKF / StochasticLETKF, DeterministicGETKF / StochasticGETKF, VerticalLocEV, SequentialEnsembleSolver / EAKFSolver, DeparturesEnsemble, assimilated (QC) mask, Nerger regulation, cross validation (SubensembleSplitter), DFSCalculator, EnKF model-side methods (addFields/removeFields/allReduceInPlace/schur_quotient_with), StateSet/IncrementSet ensemble distribution, inline ensemble forecasts + transpose, ObsLocalizations, ufo obs localization classes, soca Rossby localization, RTPP/RTPS/multiplicative inflation.

End-to-end local ensemble DA in JEDI: how members are read and distributed, how ensemble H(x) is computed and masked, how the solvers update each grid point or observation, and how localization and inflation plug in. Solver code lives in `oops/src/oops/assimilation/`, observer/container code in `oops/src/oops/base/`, applications in `oops/src/oops/runs/`.

## Applications

| Application | File (`oops/src/oops/runs/`) | Purpose |
|---|---|---|
| `LocalEnsembleDA<MODEL,OBS>` | `LocalEnsembleDA.h` | Ensemble H(x), local solver, posterior observer, output |
| `EnsembleApplication<APP>` | `EnsembleApplication.h` | Runs one `APP` per member (e.g. `EnsembleApplication<HofX4D>` for ensemble H(x)); `files:` or `members:` list |
| `TemplatedEnsembleApplication<APP>` | `TemplatedEnsembleApplication.h` | Same, members generated from `template yaml` + `templating information` (`number of members`, `first member index`, `pattern with zero padding`) |
| `EnsMeanAndVariance` | `EnsMeanAndVariance.h` | `ensemble:` in; `mean output`, `variance output`, `standard deviation output` (+ `... to structured grid` variants) |
| `EnsRecenter` | `EnsRecenter.h` | Recenter `ensemble:` on `center:` (`zero center`, `recenter variables`, `recentered output`) |
| `EnsembleInflation` | `EnsembleInflation.h` | Offline inflation of an analysis ensemble (see [Inflation](#inflation)) |
| `GenEnsPertB`, `RescaleEnsPerts` | `GenEnsPertB.h`, `RescaleEnsPerts.h` | Generate perturbations from B; rescale perturbations |

`EnsembleApplication` splits the world comm into `nmembers` blocks of `ntasks/nmembers` ranks (`comm_member_<i>`, asserts even division) and runs each member's config on its block. Model repos ship these as executables, e.g. soca `soca_letkf.x`, `soca_enshofx.x`, `soca_ensmeanandvariance.x`; mpas-jedi `mpasjedi_enkf.x`, `mpasjedi_enshofx.x`; fv3-jedi `fv3jediLETKF`.

### LocalEnsembleDA flow (`LocalEnsembleDA::execute`)

1. Build `Geometry` on the app comm; read `background:` into a `StateSet` (or run inline forecasts, see [MPI layout](#mpi-layout)).
2. Build `ObsSpaces` from the whole `observations:` section. If `driver.update obs config with geometry info` (default true), the patch center/radius of this rank's geometry are written into each obs space's `distribution` (Halo) or `redistribution` block, whichever it declares.
3. Background mean `ens_mean()` (or `control member:` when `driver.use control member: true`).
4. Ensemble H(x), iteration 0: `NonlinearEnsembleObservers` (default) or `LinearEnsembleObservers` (`local ensemble DA.use linear observer: true`, H linearized about the mean). If the solver name contains `GETKF`, the observers also compute H(x) of the modulated ensemble. With `driver.read HX from disk: true`, H(x) and `EffectiveQC0` come from the obs files of an earlier observer-only job. QC flags are saved as `PriorQcFlags` for the posterior observer.
5. `driver.run as observer only: true`: save obs and exit (first half of a split observer/solver run).
6. `obsdb.redistribute(...)`: obs spaces with a `redistribution` sub-config (dataframe ioda backend) are re-decomposed onto the solver's patches.
7. `IncrementSet bkg_pert(ens, mean, incvars)`; solver from `LocalEnsembleSolverFactory` by `local ensemble DA.solver`; `solver->measurementUpdate(bkg_pert, ana_pert)`.
8. Analysis: mean + `ana_pert` when `increment variables` equals the state variables, else `ens += (ana_pert - bkg_pert)`.
9. Outputs, then the posterior observer (`driver.do posterior observer`, default true) masked with the prior QC flags.

`driver:` keys:

| Key | Default | Effect |
|---|---|---|
| `save posterior ensemble` | true | write analysis members via `output` |
| `save posterior mean` / `save prior mean` | false | `output` / `output mean prior` (member 0) |
| `save posterior mean increment` | false | `output increment` |
| `save posterior ensemble increments` | false | `output ensemble increments` |
| `save prior variance` / `save posterior variance` | false | `output variance prior` / `output variance posterior` |
| `do posterior observer` | true | posterior H(x) for O-A diagnostics |
| `read HX from disk` / `run as observer only` | false | split observer/solver runs |
| `use control member` | false | center on `control member:` instead of the mean |
| `update obs config with geometry info` | true | fill Halo/redistribution patch center and radius |
| `do test prints` | true | per-member test output |
| `dfs` | false | DFS diagnostic (see below) |

Minimal YAML (l95 `letkf.yaml` shape):

```yaml
background:
  members from template:
    template: {date: ..., filename: Data/forecast.ens.%mem%...}
    pattern: "%mem%"
    nmembers: 5
observations:
  observers:
  - obs space: {...}
    obs operator: {...}
    obs error: {covariance model: diagonal}
    obs localizations:
    - localization method: Horizontal Gaspari-Cohn
      lengthscale: 1000e3
driver:
  save posterior mean: true
local ensemble DA:
  solver: Deterministic LETKF
  inflation: {mult: 1.1, rtpp: 0.5, rtps: 0.5}
output: {...}
```

### Ensemble observers (`oops/src/oops/base/`)

`EnsembleObserversBase` holds the shared machinery; `NonlinearEnsembleObservers` and `LinearEnsembleObservers` derive from it. Saved obs-space variables are the interface to the solvers: `hofx<it>_<m>` per member, `hofx_y_mean_xb<it>`, `EffectiveError<it>`, and for GETKF `hofxm<it>_<eig>_<m>`. `LocalEnsembleSolver` reads them back in its constructor, so in-memory and split-run paths share one solver code path.

**Assimilated mask (per-member QC)**: `invVarR_` holds inverse obs-error variance with missing values where an obs is not assimilated. `updateAssimilatedMask` is called for every member's departures (and every modulated member), so an obs that fails QC or has missing H(x) in any one member is excluded for all members, the mean, and `HZb`. The solver constructor repeats the masking against `omb_` and each `Yb` member; `GETKFSolver` masks again with each modulated H(x). `maskWithPriorQcFlags` keeps an obs rejected by the background observer rejected in the posterior diagnostics too.

## Local ensemble solvers

Registered in `assimilation/instantiateLocalEnsembleSolverFactory.h`, selected by `local ensemble DA.solver`:

| `solver:` | Class (file) | Base | Notes |
|---|---|---|---|
| `Deterministic LETKF` | `DeterministicLETKF` (`LETKFSolver.h`) | `LocalEnsembleSolver` | Hunt et al. 2007 |
| `Stochastic LETKF` | `StochasticLETKF` (`LETKFSolverPert.h`) | `DeterministicLETKF` | perturbed obs |
| `Deterministic GETKF` | `DeterministicGETKF` (`GETKFSolver.h`) | `LocalEnsembleSolver` | modulated ensemble, model-space vertical localization (Lei 2018) |
| `Stochastic GETKF` | `StochasticGETKF` (`GETKFSolverPert.h`) | `DeterministicGETKF` | perturbed obs |
| `EAKF` | `EAKFSolver` (`EAKFSolver.h`) | `SequentialEnsembleSolver` | serial scalar-obs update (Anderson 2003) |

Shared dense algebra (weights, posterior inflation) is in `ETKFLinearAlgebra.{h,cc}`; the Fortran ETKF path is `gletkf_mod.f90` via `gletkfInterface.h`.

### LETKF / GETKF (grid-point loop)

`LocalEnsembleSolver::measurementUpdate(bkg, ana)` loops over `GeometryIterator`. At each point it sets a `Departures` vector to ones, calls `obsloc().computeLocalization(iter, locvector)`, applies the assimilated mask, and packs the local `omb`. No local obs: `copyLocalIncrement` (analysis = background at that point). Otherwise optional Nerger regulation, `R_->localize(locvector)`, then the derived `measurementUpdate(omb, R, locvector, bkg, iter, ana)` computes weights from the packed `Yb` and applies them through `getLocal`/`setLocal`.

`local ensemble DA` keys:

| Key | Default | Meaning |
|---|---|---|
| `solver` | required | factory name above |
| `inflation` | `{}` | `mult`, `rtpp`, `rtps` (see [Inflation](#inflation)) |
| `use linear observer` | false | linearized ensemble H(x) |
| `use nerger regulation` | false | Nerger et al. 2012 localization regulation, per obs in `computeNergerLocalR()`; diagonal R only |
| `inverse analysis error covariance decomposition method` | `eigendecomposition` | or `svd` / `singular value decomposition` |
| `fortran ETKF` | LETKF false, GETKF true | use the Fortran ETKF kernel |
| `unperturbed obs ensemble member index` | none | stochastic filters: member left with unperturbed obs, in `[0, nens-1]` |
| `vertical localization` | GETKF only | `VerticalLocEV`: `lengthscale`, `lengthscale units`, `fraction of retained variance` (default 1.0), `read eigen vectors` / `list of eigen vectors to read`, `write eigen vectors` / `list of eigen vectors to write` |
| `cross validation` | absent | LETKF/GETKF: `number of subensembles` (in `[2, nens]`), `splitting method` (`Contiguous` default, or `Random`), `random seed`; each member is updated with statistics from the other subensembles (`SubensembleSplitter`) |

**DFS**: `driver.dfs: true` builds a `DFSCalculator` (`assimilation/DFSCalculator.h`, Hu et al. 2025). `DeterministicLETKF::measurementUpdate` accumulates per-obs DFS from the weights; at the end the per-block means are logged and a `DFS` variable is saved per obs. Throws `NotImplemented` when the geometry comm has more than one task.

**`DeparturesEnsemble`** (`base/DeparturesEnsemble.h`): `nens × nobs_total` float Eigen matrix. `packEigen(mask)` returns the columns of the locally unmasked obs; it caches member 0 as `dep0_` to get the serial indices without rebuilding a full `Departures` at every grid point, and the cache is dropped when member 0 is set again.

Tests: l95 `letkf*.yaml`, `getkf*.yaml` (incl. `letkf_nerger_localization`, `letkf_svd`, `letkf_qc`, `*_crossvalid`, `*_linearobserver`, `getkf_offline_hofx`); qg `letkf.yaml`, `getkf.yaml`, `letkf_crossvalid.yaml`.

### Sequential solvers (EAKF)

`SequentialEnsembleSolver` derives from `LocalEnsembleSolver` for its H(x)/mask setup and overrides the whole-domain `measurementUpdate`; the per-point overload ABORTs. Derived classes implement `obsEnsembleUpdate(yb_k, omb_k, oberr_variance_k, delta_y_k)` (double precision `Eigen::VectorXd`); `EAKFSolver` is the only one registered.

Algorithm in `measurementUpdate`:
- Analysis starts as background; if no obs exist on any rank, return (analysis = background, no inflation).
- Prior `mult` is applied as `sqrt(mult)` on `Xa` and `yb`, matching LETKF semantics; `mult <= 0` and `nens <= 1` ABORT.
- `ana_pert` is cached per grid point (one extra IncrementSet worth of memory) instead of `packEigen`/`setEigen` per obs-gridpoint pair.
- Obs are processed globally one at a time in rank order. The owner computes `delta_y_k`, then broadcasts `yb_k`, `delta_y_k` and the obs location on the geometry comm. All ranks update their remaining obs priors (obs-on-obs, rank-1 GEMM) and their cached state columns, each weighted by the scalar `computeLocalization(Point3, Point3)`.
- Posterior `rtpp`/`rtps` are applied after the obs loop.

Gotchas: obs order follows rank order, so answers change with PE count. Nothing checks that the geometry-iterator and obs-iterator vertical coordinates are compatible (ioda `iterator vertical coordinate`), so mixed pressure/height configs give silent nonsense. `ObsLocalizations::computeLocalization(Point3, Point3)` multiplies the localizations of every obs space, not only the space of the current obs. Tests: l95/qg `sequential_enkf.yaml`, l95 `sequential_enkf_noobs.yaml`.

## Model-side contract

The EnKF-related MODEL methods are part of the `State`/`Increment` contract (wrappers in `oops/src/oops/interface/State.h` and `Increment.h`). The canonical method tables are in [cross-repo-interactions.md](cross-repo-interactions.md#state) (`State` and `Increment` sections); summary of what each does:

- `State::addFields(Variables)`: allocate zeroed new fields; the wrapper asserts none already exist. `State::removeFields(Variables)`: drop fields; asserts at least one remains. Both reset the cached FieldSet.
- `State::allReduceInPlace(commEns)` / `Increment::allReduceInPlace(commEns)`: sum the object in place across the ensemble communicator. Every task in `commEns` must hold identically decomposed data (one member each on the same geometry decomposition), never the geometry's own comm. Summing then scaling gives an ensemble mean or variance without going through FieldSets.
- `Increment::schur_quotient_with(Increment)`: elementwise divide; finite/0 is an error, 0/0 returns 0.

Callers in oops: `StateSet::ens_mean()` and `IncrementSet::ens_mean()`/`ens_var()` reduce with `State`/`Increment::allReduceInPlace(commEns)`; `RTPS::computeMultiplier` divides with `schur_quotient_with`; the coupled wrappers (`StateCoupled`, `IncrementCoupled`) forward to each component. Interface tests for `allReduceInPlace` and the `StateSet`/`IncrementSet` mean/variance live in `oops/src/test/interface/EnsembleInterfaces.h`; `schur_quotient_with` is tested in `test/interface/Increment.h`. Grid-point access for the solvers is `Increment::getLocal`/`setLocal` with a `GeometryIterator`.

Model-specific placement: soca implements `allReduceInPlace` once on `Fields` (shared by State and Increment); pyiri-jedi backs all four on `FieldsPyiri`; fv3-jedi and mpas-jedi implement them on State and Increment directly.

## MPI layout

**Containers**: `StateSet` / `IncrementSet` derive from `DataSetBase` (`oops/src/oops/base/`), which holds `localtimes × localmembers` objects per rank over two communicators: `commTime` (sub-windows) and `commEns` (members).

```cpp
localtimes_   = ntimes   / commTime.size();
localmembers_ = nmembers / commEns.size();
mymembers_[jm] = commEns.rank() * localmembers_ + jm;   // jm < localmembers_
dataset_[im * localtimes_ + it];                         // (*this)(it, im)
```

`check_consistency` errors on non-divisible member or time counts and on mismatched valid times across members. Members are listed with `members:` or `members from template:` (`template`, `pattern`, `nmembers`, `zero padding`, `start`, `except`), each with optional `states:` for 4D.

**Statistics**: `ens_mean()` accumulates local members then calls `State::allReduceInPlace(commEns)` on each time's sum; `IncrementSet` mean/variance likewise via `Increment::allReduceInPlace(commEns)`; `IncrementSet::dot_product_with` sums over `commTime` then `commEns`.

**LocalEnsembleDA** builds its `StateSet` with the default `commEns = commTime = mpi::myself()`: every rank reads every member on its own geometry patch, and spatial parallelism comes only from the geometry comm (grid points split across ranks, each rank solves its own points). Obs need a `Halo` (or `InefficientDistribution`) distribution or a `redistribution` so each rank sees the obs within localization range of its patch; `patchObs()` marks owned obs so halo copies are not double counted.

**Inline ensemble (`Run Inline: true`)**: `inline parameters:` gives `Forecast configuration` (one forecast YAML per member), `forecast batch size`, `output file pattern`. Ranks split into `comm_member_<i>` (forecast geometry, `ntasks/nmembers` ranks each) and `patch_member_<r>`; each member runs its forecast into a `StateSetSaver`, then `StateSet::transpose(global, DAgeometry, member)` turns "one member on a large patch" into "all members on a 1/N patch" of the DA geometry, whose layout must be N times the forecast layout.

**Parallel member work** outside LocalEnsembleDA goes through `EnsembleApplication` (one sub-comm per member). There is no separate parallel ensemble reader on develop: ensemble reads go member by member through `State(Geometry, Configuration)`, so read cost scales with ensemble size on every rank.

**EAKF** communicates only over the geometry comm (one broadcast set per obs), so its cost grows with total obs count, not obs per rank.

More general MPI patterns (GetValues allToAll, ioda distributions, utilities): [mpi-patterns.md](mpi-patterns.md).

## Observation localization

Configured per observer under `observations.observers[i].obs localizations:` (a list, optional; absent gives no localization). `oops::ObsLocalizations` (`base/ObsLocalizations.h`) holds one list per obs space and applies the entries in sequence, so multiple entries multiply. Each entry is an `oops::ObsLocalization` (`interface/ObsLocalization.h`) wrapping a model-side or ufo implementation from the factory keyed by `localization method`. Model repos register the ufo set via `ufo::instantiateObsLocFactory<GeometryIterator>()` (`ufo/src/ufo/instantiateObsLocFactory.h`).

Two entry points on `ObsLocalizationBase` (`ufo/src/ufo/obslocalization/`):
- `computeLocalization(GeometryIterator, ObsVector &)`: localization of every obs relative to a grid point, used by LETKF/GETKF to build `locvector` (R-localization).
- `computeLocalization(Point3, Point3) -> double`: scalar weight for an obs/obs or obs/state pair, used by `SequentialEnsembleSolver`/EAKF. Both points carry a vertical coordinate in `p[2]`. The base default ABORTs.

| `localization method` | Class | Notes |
|---|---|---|
| `Horizontal Gaspari-Cohn` | `ObsHorLocGC99` | GC99 taper with cutoff `lengthscale` |
| `Horizontal SOAR` | `ObsHorLocSOAR` | `soar horizontal decay` |
| `Horizontal Box car` | `ObsHorLocalization` | 1 inside `lengthscale`; half-chord angle clamped to pi/2 for very large lengthscales |
| `Vertical localization` | `ObsVertLocalization` | `localization function` (`Box Car`, `Gaspari Cohn`, `SOAR` + `soar decay`), `vertical lengthscale` > 0, `ioda vertical coordinate` / `ioda vertical coordinate group`, `apply log transformation`, `assign constant vertical coordinate to obs` / `constant vertical coordinate value`; 0 beyond the lengthscale |
| `3D Gaspari-Cohn` | `Obs3DLocalization` | ellipsoidal `gc99(sqrt((rH/LH)^2 + (rV/LV)^2))`; `horizontal lengthscale`, `vertical lengthscale` (both > 0), `ioda vertical coordinate group` (default `MetaData`), `ioda vertical coordinate`, `apply log transformation` |

All five override the scalar overload. Horizontal keys: `lengthscale`, `search method` (`kd_tree` default or `brute_force`; `cartesian` requires `brute_force`), `distance type` (`geodesic` or `cartesian`), `max nobs` (keep closest). Horizontal, vertical and 3D localizations require a `Halo` or `InefficientDistribution`, with the horizontal lengthscale no larger than the halo. `ufo/test/ufo/ObsLocalization.h` checks the scalar form via `point pair tests` (`p1`, `p2`, `reference value`, `tolerance`).

**soca Rossby** (`soca/src/soca/ObsLocalization/ObsLocRossby.{h,cc}`): `localization method: Rossby`, derived from `ufo::ObsHorLocGC99<soca::GeometryIterator>`. Scale `L = base value + rossby mult * rossby_radius` (from the iterator's `rossby_radius` field), floored at `min grid mult * sqrt(cell area)`, clamped to `[min value, max value]`, converted to a GC99 cutoff `L * 2 / sqrt(0.3)`. LETKF/GETKF only: the scalar overload ABORTs, so EAKF and obs-obs localization are unsupported.

Other model-side localizations: pyiri-jedi `ObsLocNull` (returns 1.0 for both overloads). GETKF vertical localization is in model space (`VerticalLocEV` eigenvectors), not in this obs-localization stack.

## Inflation

**In-solver** (`local ensemble DA.inflation:`), read by `LocalEnsembleSolver` and applied in `ETKF_posteriorInflation` (`ETKFLinearAlgebra.cc`) and `SequentialEnsembleSolver`:

| Key | Default | Effect |
|---|---|---|
| `mult` | 1.0 | Prior multiplicative inflation (LETKF/GETKF in the weights; EAKF as `sqrt(mult)` on Xa and yb) |
| `rtpp` | 0.0 | Relaxation to prior perturbations: `Xa = (1-rtpp) Xa + rtpp Xb`, applied when in (0, 1] |
| `rtps` | 0.0 | Relaxation to prior spread: per-row factor `rtps (sigma_b - sigma_a)/sigma_a + 1`, clamped to >= 1 |

**Offline** (`EnsembleInflation` application, `base/Inflation.h`): `background:` ensemble, `analysis:` ensemble, `analysis type` (`state` or increments with `analysis variables`), `output:` (`zero padding`), and an `inflation:` list where each entry picks a method from `InflationFactory` (`base/instantiateInflationFactory.h`) by `method`:
- `Multiplicative` (`MultiplicativeInflation.h`): `factor`, or `levels` + `factors` interpolated between levels. Increments: `dxa_i <- a dxa_i + (1-a)(xb'_i - dxa_mean)`.
- `RTPP` (`RTPP.h`): `factor`.
- `RTPS` (`RTPS.h`): `factor`; `gamma = 1 - a + a (sigma_b/sigma_a)`; states `xa'_i <- gamma xa'_i`, increments `dxa_i <- gamma dxa_i + (gamma-1)(xb'_i - dxa_mean)` (Inverarity et al. 2023), so state and increment paths agree.

Tests: qg `ens_infl_inc.yaml`, `ens_infl_states.yaml`.

Ensemble-B inflation for EnVar (`inflation field` / `inflation value` in `EnsembleBlockChain`) is a SABER covariance feature: see [saber.md](saber.md).
