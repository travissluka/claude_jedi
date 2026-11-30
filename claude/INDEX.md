# Keyword Index

Point from a topic/symbol/YAML key to the file(s) that cover it. When multiple files cover a topic at different depths, the deepest-detail file is listed first.

Every per-repo and cross-cutting doc also has its own `> **Covers:** ...` line at the top; grep for a symbol across `claude/*.md` for finer matches.

## DA algorithms & cost functions

| Topic | File |
|-------|------|
| 3D-Var, 3D-FGAT, 4D-Var, 4D-Ens-Var, weak 4D-Var math/YAML/TLM needs | `oops.md` (#cost-functions-5-total) |
| Jb / Jo / Jc terms, `CostJcDFI` `norm:` config | `oops.md` (#cost-functions-5-total) |
| Minimizers (PCG/FGMRES/DRPCG/RPCG/RPLanczos/SaddlePoint/...) | `oops.md` (#minimizers-17-total) |
| LocalEnsembleDA flow and driver options (`read HX from disk`, `update obs config with geometry info`, obs `redistribution`) | `ensemble-da.md` (#localensembleda-flow-localensembledaexecute) |
| Ensemble observers (Nonlinear/Linear, `use linear observer`, GETKF modulated H(x)) | `ensemble-da.md` (#ensemble-observers-oopssrcoopsbase) |
| EnsembleApplication, EnsMeanAndVariance, EnsRecenter | `ensemble-da.md` (#applications) |
| LETKF / GETKF (deterministic & stochastic), grid-point loop, Nerger regulation | `ensemble-da.md` (#letkf--getkf-grid-point-loop), `oops.md` (#local-ensemble-solvers-5-total) |
| EAKF, SequentialEnsembleSolver (serial scalar-obs update) | `ensemble-da.md` (#sequential-solvers-eakf) |
| RTPP / RTPS / multiplicative inflation | `ensemble-da.md` (#inflation) |
| Cross-validation (subensembles, `SubensembleSplitter`), DFS diagnostic (`DFSCalculator`) | `ensemble-da.md` (#letkf--getkf-grid-point-loop) |
| Ensemble MPI layout: StateSet/IncrementSet over `commEns`, inline ensemble forecasts + transpose | `ensemble-da.md` (#mpi-layout) |
| Outer/inner-loop structure of Variational | `oops.md` (#cost-functions-5-total) |
| 3DVar cycle end to end (Variational, CostJo, GetValues, minimizer) | `observation-data-flow.md` (#3dvar-cycle-end-to-end) |
| Variational `output:` (IncrementWriter / StateWriter, native vs structured `grid type`) | `oops.md` (#cost-functions-5-total) |
| Norm / NormFactory, `MODEL::registerNorms()` | `factory-pattern.md` (#executable-registration), `cross-repo-interactions.md` (#the-two-template-parameters), `oops.md` |

## Observations (H(x), filters, R)

| Topic | File |
|-------|------|
| IODA ObsFile → ObsSpace → CostJo end-to-end | `observation-data-flow.md` |
| QC flag semantics, FilterBase, QCmanager | `ufo-filter-lifecycle.md`, `ufo.md` |
| QC → obs error mask → missing-value propagation in Jo | `observation-data-flow.md`, `ufo-filter-lifecycle.md` |
| Filter actions (reject / assign error / inflate error / ...) | `ufo-filter-lifecycle.md` (#filter-actions) |
| ObsFunctions, ObsFilterData | `ufo-filter-lifecycle.md`, `ufo.md` |
| ObsOperator, LinearObsOperator, composite operator | `ufo.md` (#operators-srcufooperators) |
| CRTM `ShareCoefficients`, RTTOV (RTTOVCPP) | `ufo.md` (#operators-srcufooperators), `cross-repo-interactions.md` (#crtm-integration) |
| Near-surface (10 m) wind GeoVaLs | `variable-naming.md` (#worked-example-near-surface-wind), `ufo.md`, `vader.md` |
| ObsError types (Diagonal, WithinGroupCov, CrossVarCov, DiagonalInvGamma, Diffusion) | `ufo.md` (#observation-error-srcufoerrors) |
| ObsLocalization (box car, GC99, SOAR, vertical, Obs3DLocalization, Rossby) | `ensemble-da.md` (#observation-localization), `soca.md` (Rossby) |
| EffectiveError / EffectiveQC output variables | `observation-data-flow.md` |
| ObsBias / VarBC predictors, VarBC cold start, `LapseRateHelper` | `ufo.md` (#bias-correction-srcufopredictors) |
| SuperOb filter + superob algorithms (mean/circular mean/count/max/range/radar) | `ufo.md` (#filters-srcufofilters) |
| `observations:` / `observers:` YAML shape, section-wide defaults, ObsSpaces construction | `ioda.md` (#yaml-configuration), `oops.md` (#cost-functions-5-total), `cross-repo-interactions.md` |
| GeoVaLs (model state at obs locations) | `ufo.md`, `observation-data-flow.md`, `cross-repo-interactions.md` |
| ioda::ObsSpace, ObsVector, ObsDataVector, `removeGroups` | `ioda.md` (#two-layer-library-design) |
| OSDF container (frames, slice columns, ContainerFacade, schema check, reader, writer) | `ioda.md` (#osdf-containers) |
| I/O pool modes, `write multiple files` | `ioda.md` (#io-pool-modes), `ioda.md` (#osdf-containers) |
| ObsSpace distributions (RoundRobin / Halo / Atlas / Inefficient) | `ioda.md` (#obs-distributions) |
| Obs-side IODA names and groups, `ObsSpace.yaml` validation | `variable-naming.md` (#observation-names), `ioda.md` (#data-layout-and-group-conventions) |
| `ufo::VariableNameMap` obs-to-GeoVaL name mapping (`observation alias file`, `variable maps`) | `variable-naming.md` (#obs-to-geoval-name-mapping-ufo) |
| dot_product with missing values (DistributionUtils) | `observation-data-flow.md` (#missing-value-aware-operations), `ioda.md` |

## Background error covariance (B, R, localization)

| Topic | File |
|-------|------|
| SABER block abstraction (central / outer / chain) | `saber.md` (#block-abstraction) |
| Parametric / ensemble / hybrid block chains (HybridBlockChain) | `saber.md` (#block-chains) |
| Multiply order, square-root B (multiplySqrt / multiplySqrtAD), control-vector sizing | `saber.md` (#chain-multiply-order) |
| BUMP_NICAS, Diffusion, FastLAM, Bifourier, SpectralB, MGBF, GSI | `saber.md` (#block-directory-reference) |
| Generic blocks (GeographicalMask, ShadowLevels, ...) | `saber.md` (#generic-universal-utility-blocks-c-only) |
| Block YAML names | `saber.md` (#block-yaml-name-reference) |
| QUENCH pseudo-model testbed | `saber.md` (#quench-testbed-quench) |
| ErrorCovarianceToolbox (dirac tests, randomization) | `saber.md` |
| ProcessPerts (ensemble band filtering) | `saber.md` |
| Localization<MODEL>, saber::ErrorCovariance<MODEL>, CovarianceFactory | `saber.md` (#oops-integration), `cross-repo-interactions.md`, `factory-pattern.md` |
| Calibration modes (direct / iterative) | `saber.md` |
| TorchBalance (PyTorch ML balance) | `saber.md` (#torchbalance-ml-balance-operator-requires-libtorch) |
| Hybrid B run in parallel (sub-communicators) | `mpi-patterns.md` (#hybrid-parallel-components) |
| Coupled B matrix (block-diagonal) | `coupling.md`, `saber.md` |

## Variable names & transforms

| Topic | File |
|-------|------|
| VADER recipe/cookbook, planVariable algorithm | `vader.md` (#core-architecture) |
| Recipe catalog (humidity, 10 m wind, DryAirDensity, ...) | `vader.md` (#recipe-categories-140-recipes) |
| Adding a new recipe | `vader.md` (#adding-a-new-recipe) |
| Met Office SVP lookup tables (`src/mo/`) | `vader.md` |
| GSW ocean conversions | `vader.md` |
| VaderBlock (SABER integration) | `saber.md`, `vader.md` |
| Model-side VariableChange / LinearVariableChange | `cross-repo-interactions.md` (#variablechange--linearvariablechange) |
| GeoVaL / model variable naming (snake_case, `_at_surface`, `_at_10m`, `wrt_moist_air`), where names are defined | `variable-naming.md` (#model--geoval-names), `variable-naming.md` (#where-the-model-side-names-are-defined) |
| Units conventions (SI, kg/kg, RH ratio), `model units coeff` | `variable-naming.md` (#units) |
| Variable rename checklist (ufo, vader, model interfaces, saber, data repos, jedi-docs) | `variable-naming.md` (#where-a-variable-rename-must-land) |

## Model interfaces (MODEL traits)

| Topic | File |
|-------|------|
| Full MODEL contract (Geometry/State/Increment/Model/...) | `cross-repo-interactions.md` (#what-model-must-implement) |
| EnKF State/Increment methods (`allReduceInPlace`, `schur_quotient_with`, `addFields` / `removeFields`) | `ensemble-da.md` (#model-side-contract), `cross-repo-interactions.md` (#state), `cross-repo-interactions.md` (#increment) |
| LocalInterpolator contract, makeTargetPartitioner | `cross-repo-interactions.md`, `observation-data-flow.md` |
| toFieldSet / fromFieldSet halo rules | `atlas-fieldset-guide.md`, `cross-repo-interactions.md` |
| GeometryIterator (gridpoint iteration for LETKF) | `cross-repo-interactions.md` |
| fv3jedi::Traits, cubed-sphere, GEOS/GFS/UFS, I/O backends | `fv3-jedi.md` |
| soca::Traits, MOM6, Icepack, ML balance | `soca.md` |
| SOCA CICE-restart postprocessing (`PostProcessIce`, `AnalysisPostproc`) | `soca.md` (#cice-restart-postprocessing-postprocess) |
| SOCA increment QC, `freezing point floor` | `soca.md` (#increment-qc-utilsincrqc) |
| mpas::Traits, Voronoi mesh | `mpas-jedi.md` |
| pyiri::Traits, ionosphere, LETKF, field-line tracing | `pyiri-jedi.md` |
| Coupled traits (TraitCoupled, GeometryCoupled, StateCoupled) | `coupling.md` |

## Shared infrastructure

| Topic | File |
|-------|------|
| ATLAS FieldSet, FunctionSpace, oops::FieldSet3D/4D, FieldSets | `atlas-fieldset-guide.md`, `oops.md` |
| GeometryData; ProximitySearch / MeshTriangulation / SourceProximityPartitioner / InterpolationCache (shared kd-tree + triangulation registries) | `oops.md` (#key-base-classes), `atlas-fieldset-guide.md` |
| Factory + Maker registration, instantiate*Factory.h, model-main wiring | `factory-pattern.md` (#instantiatefactory-pattern), `factory-pattern.md` (#executable-registration) |
| Parameters / RequiredParameter / OptionalParameter / PolymorphicParameter | `parameters-system.md` |
| MPI: commTime, commEns, IncrementSet/StateSet, patchObs | `ensemble-da.md` (#mpi-layout), `mpi-patterns.md` |
| GetValues<MODEL,OBS> bridge, ObsBufferDescriptor, TimeInterpolationAccumulator | `cross-repo-interactions.md` (#how-getvalues-bridges-model-to-observations) |
| ObsRedistributor (per-sampling-method ↔ per-task buffers) | `cross-repo-interactions.md` (#how-getvalues-bridges-model-to-observations) |
| C++/Fortran interop patterns (ISO_C_BINDING / opaque handle / ATLAS bridge) | `cross-repo-interactions.md` (#cfortran-interop-patterns-shared-across-repos) |
| Impact map (what changes where) | `cross-repo-interactions.md` (#impact-map-what-changes-where) |
| oops::Variables, VariableMetaData, vertical stagger | `oops.md` |

## Testing & build

| Topic | File |
|-------|------|
| ecbuild_add_test, MPI/OMP matrices, tier system | `testing-patterns.md` |
| Adjoint tests (dot-product), dirac, randomization | `testing-patterns.md`, `saber.md` |
| Reference outputs (testref / testoutput) | `testing-patterns.md` (#reference-output-comparison) |
| Runtime env vars affecting tests, `VALIDATE_PARAMETERS` | `build-and-test.md` (#ctest-env-var-gotchas), `testing-patterns.md` (#runtime-environment-variables-affecting-tests) |
| Per-repo build flags & unique deps | `build-and-test.md` |
| Build dependency DAG (find_package + link-time deps), parallel-build levels | `build-and-test.md` (#build-dependency-dag) |
| `BRANCH develop UPDATE` force-reset, per-repo rebuild scope | `build-and-test.md` (#bundle-quirks) |
| Squash-merge and branch-ancestry checks | `build-and-test.md` (#squash-merge-consequences-for-branch-ancestry-checks) |
| Ctest commands, lint (cpplint/pycodestyle) | `CLAUDE.md` |

## External knowledge

| Topic | File |
|-------|------|
| IODA data conventions (variable names, units, groups) | `variable-naming.md` (#observation-names), `jedi-docs.md` (→ `bundle/jedi-docs/docs/inside/conventions/`) |
| JEDI git flow / PR process | `jedi-docs.md` |
| spack-stack / JEDI version compatibility | `jedi-docs.md` |
| YAML config reference with annotated examples | `jedi-docs.md` |
| Per-repo maintainers (who to ping on stalled PRs) | `maintainers.md` |
| PR template, labels, reviewer assignment, CI re-trigger | `pr-conventions.md` |
| PR description annotations (`build-group=`, `run-ci-on-draft=`) | `pr-conventions.md` (#annotation-syntax-read-by-ci) |

## Active / in-flight work

In-flight feature work (PRs, branches, follow-ups, technical reference) lives in user memory rather than `claude/`, since the state changes faster than docs and is per-user. See the per-project `MEMORY.md` index that Claude Code maintains, and the `project_*.md` files it points to.

## When in doubt

1. Grep `claude/*.md` for the symbol; every doc's `Covers:` line lists its key symbols and classes.
2. If it's not in any doc, the source is authoritative. Start from `bundle/<repo>/src/<repo>/` with the closest `claude/<repo>.md` as a source-layout map.
3. `CLAUDE.md` has the one-line file index; this file has the topic index.
