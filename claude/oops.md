# OOPS (Object Oriented Prediction System)

> Last updated against commit `fc6d815a` (2026-12-07). Run `cd bundle/oops && git log --oneline fc6d815a..HEAD` to see what changed since.
>
> **Covers:** Variational, CostFunction, CostFct3DVar/3DFGAT/4DVar/WC4DVar/4DEnsVar, CostJo, CostJb3D/4D/Jq, Minimizer (PCG/DRPCG/FGMRES/RPCG/...), LocalEnsembleSolver, LETKF/GETKF (Deterministic/Stochastic), SequentialEnsembleSolver/EAKF, LocalEnsembleDA, Observer, Observers, Variables, FieldSet3D/4D, FieldSets, IncrementSet, StateSet, GeometryData, ProximitySearch/MeshTriangulation/InterpolationCache, Nonlinear/LinearEnsembleObservers, PseudoModel, CommRedistribution, CommRedistributionRepository, FieldSetSubCommunicators, Application runs (Forecast/HofX/EDA/GenEnsPertB/...), inflation (RTPP/RTPS/mult), cross-validation, Nerger regulation, implicit/explicit Diffusion, L95/QG toy models.

## Overview

C++/Fortran framework for model-agnostic NWP data assimilation. Source at `bundle/oops/`.

Build/test quirks in `claude/build-and-test.md`.

## Source Layout (`src/oops/`)

| Directory | Purpose |
|-----------|---------|
| `interface/` | Thin template wrappers delegating to `MODEL::*` / `OBS::*` implementations (e.g., `interface::State<MODEL>`, `interface::Geometry<MODEL>`, `interface::Norm<MODEL,IMPL>`). These enforce timing, logging, and the API contract. |
| `base/` | Higher-level OOPS objects built on `interface/` (e.g., `oops::State<MODEL>`, `FieldSet3D`, `FieldSets`, `Variables`, `GeometryData`, `IncrementSet`, `StateSet`, `NormBase` + `NormFactory`). This is where most algorithmic logic lives. |
| `assimilation/` | DA algorithms: cost functions (`CostFunction`, `CostFct3DVar`, `CostFct4DEnsVar`), minimizers (17 total), and local ensemble solvers (5 total). |
| `runs/` | Top-level `Application` subclasses that serve as entry points: `Variational`, `Forecast`, `LocalEnsembleDA`, `HofX3D`, `HofX4D`, `EDA`, etc. Each `Application::execute()` reads a YAML config and runs end-to-end. |
| `generic/` | Model-independent implementations: `IdentityModel`, `HybridLinearModel`, `AtlasInterpolator`, `UnstructuredInterpolator` (triangulation-based; nearest-neighbor fill outside regional domains via YAML key `regional nn fill distance in km`, chord distance), `NormScalar` + `instantiateNormFactory<MODEL>()` (registers `Scalar`, then calls `MODEL::registerNorms()`; called by `Variational` and `ControlPert`), `Diffusion` (Weaver & Courtier 2001 explicit horizontal + Mirouze & Weaver 2010 implicit vertical via `VerticalMethod::{Explicit,Implicit}`, explicit default; public API `multiply(fset, mode, symmetric=false)`, `multiplySqrt`, `multiplySqrtAD`: `symmetric=false` is a smoother L that preserves constants and the area-weighted integral, `symmetric=true` applies the symmetric W^1/2 L W^-1/2 (W = cell areas) `= multiplySqrt(multiplySqrtAD())` for covariances; without a precomputed area field it uses median-dual (barycentric lumped) control-volume area; the explicit-stability iteration count is the larger of a per-edge bound (each weight `khdt·aspectRatio·inv_area <= 1/4`) and a per-node bound (sum of a node's edge weights <= 1), stable on irregular NodeColumns; boundary edges use the cell mirrored across the edge for their control-volume face; zero-area nodes (inv_area 0) do not diffuse; `calculateDerivedGeom_NodeColumns` tolerates empty partitions for multi-PE obs-space diffusion; `Diffusion::inverseArea()` exposes the per-node 1/area field), FFT utilities, HTLM tools. |
| `util/` | Utilities: `DateTime`, `Duration`, `Logger` (`oops::Log::warning()` lines are prefixed `OOPS_WARNING`; env var `OOPS_LOG_TIMESTAMPS=1` timestamps the log channels, read in `LibOOPS.cc`), `ConfigFunctions` (`isVector`/`isFinal` exclude empty configs; `seekAndReplace` no-ops on an empty pattern; `mergeConfigs` merges vectors as `LocalConfiguration` sub-configs, copying config1's vector through when config2's entry is empty), MPI helpers, Fortran interop. Includes `Factory.h` (generic factory template with variadic maker args) and `FunctionSpaceHelpers.h` (`getSizeOwned`, `countOwned`, `executeFunc` dispatcher over concrete ATLAS function-space types). |
| `util/redistribution/` | `CommRedistribution` (abstract) for repartitioning ATLAS fields between parent/sub communicators. Concrete: `CommGatherScatterRedistribution` (gather-scatter) and `CommStraightRedistribution` (direct MPI `allToAllv` with global-index mapping, cached for reuse; uses `detail/AllToAllRouting`). `CommRedistributionCompatChecker` validates compatibility. `CommRedistributionRepository` is a multiton cache keyed on (parent FunctionSpace, sub FunctionSpace, method string); callers get an existing plan via `get()` rather than rebuilding the costly redistribution. `util/FieldSetSubCommunicators` (`redistributeToSubcommunicator`, `gatherAndSumFromSubcommunicator`) moves FieldSets between parent and sub-communicators; both copy each atlas field's metadata to the output field. |
| `mpi/` | MPI communicator management for ensemble/model decomposition. `ColorInfo` analyzes MPI color grouping in split communicators. `Scope` provides RAII temporary communicator switching. |
| `atlas/` | Atlas-based interpolation wrappers. |

### Key Base Classes

**`oops::Variables`** (`base/Variables.h`): container of `Variable` objects (no duplicates). Each `Variable` has a name, `VariableMetaData` (vertical stagger: CENTER/INTERFACE/TOP_INTERFACE/BOTTOM_INTERFACE/CENTER_WITH_TOP; data type: Real64 default; domain: Atmosphere/Ocean/Land), and optional vertical level count. Supports set operations (`+=`, `-=`, `intersection`), subset check (`<=`), and STL iteration.

**`oops::FieldSet3D`** (`base/FieldSet3D.h`): wraps `atlas::FieldSet` with a valid time and MPI communicator. Key methods: `deepCopy()`, `shallowCopy()`, `zero()`, arithmetic (`+=`, `-=`, `*=`, `/=`, `axpy(a, other)`), `dot_product_with()`, `norm()`, `read()`/`write()`, `serialize()`/`deserialize()`. Access fields by index, name, or `Variable` object.

**`oops::FieldSet4D`** (`base/FieldSet4D.h`): collection of `FieldSet3D` objects across time steps. Used for 4D increments and ensemble members. Can be constructed from `State4D` or `Increment4D`.

**`oops::FieldSets`** (`base/FieldSets.h`): extends `DataSetBase<FieldSet3D>` to hold a collection of `FieldSet3D` objects distributed across time and ensemble dimensions. Can be constructed from an `IncrementSet<MODEL>` (shallow-copying its field data), from YAML config for file I/O, or as an empty container populated via `emplace_back(timeIndex, ensIndex, fieldSet3D)`. Supports element-wise `operator*=` with a `FieldSet3D` or a scalar.

**`oops::IncrementSet`** (`base/IncrementSet.h`): collection of `Increment<MODEL>` objects distributed across time steps and ensemble members. Extends `DataSetBase<Increment<MODEL>, Geometry<MODEL>>`. Supports arithmetic (`+=`, `-=`, `*=`), `zero()`, `diff()`, `schur_product_with()`, `dot_product_with()`, and ensemble mean computation. Can be constructed from geometry + variables + times, from config (file I/O), or from a `StateSet`.

**`oops::StateSet`** (`base/StateSet.h`): collection of `State<MODEL>` objects distributed across time steps and ensemble members. Extends `DataSetBase<State<MODEL>, Geometry<MODEL>>`. Provides `ens_mean()` to compute ensemble mean and `transpose()` to redistribute states across communicators.

**`oops::GeometryData`** (`base/GeometryData.h`): Thin wrapper holding an ATLAS `FunctionSpace`, a `FieldSet` (`has()`/`getField()`), the MPI comm, and `levelsAreTopDown()`. No spatial queries or KD-trees; those live in the `generic/` registries below. Not a model interface.

**Spatial-query registries** (`generic/`): Process-local caches keyed by grid identity (comm name + grid UID + lon/lat hash), so interpolators on the same source geometry share one build. Construction is MPI-collective: call the getters uniformly on all ranks, outside loops.
- `ProximitySearch` (`getProximitySearch(fspace, comm)`): global KD-tree; `taskOwningClosestPoint(lat, lon)`, `closestPointWithinRadius(lat, lon, radius)` (task-local index of the globally-nearest owned point within the chord-distance radius, or `nullopt`).
- `MeshTriangulation` (`getMeshTriangulation(fspace, comm)`): mesh + local tree; `containingTriangleAndBarycentricCoords()`.
- `SourceProximityPartitioner` (`makeSourceProximityPartitioner(fspace, comm)`): handle to a shared `ProximitySearch`; `interpolatingTask(lat, lon)` maps a target point to the task owning the nearest source point.
- `InterpolationCache`: lazily builds and caches `atlas::Interpolation` objects keyed by target mask (used by `AtlasInterpolator`).

`UnstructuredInterpolator` holds references to the shared `MeshTriangulation` and `ProximitySearch`.

## Toy Models

| Directory | Description |
|-----------|-------------|
| `l95/` | Lorenz 1995 1D model, primary test bed for all DA algorithms |
| `qg/` | Quasi-geostrophic 2D model |
| `coupled/` | Coupled L95+QG tests for coupled model DA |

Toy model source lives in `l95/src/lorenz95/` and implements all required `MODEL::*` types (State, Geometry, ErrorCovariance, etc.). The forecast model is registered rather than typedef'd: each traits struct defines `static void registerModels()`, which `instantiateModelFactory<MODEL>()` calls after registering `Identity` and `PseudoModel`; it registers `ModelMaker<MODEL, interface::Model<MODEL, IMPL>>` under each model name. L95 and QG do this in `L95Traits.cc` and `QgTraits.cc`.

## Minimizers (17 total)

Three families, all configured via `variational: { algorithm: "<name>" }` in YAML:

**Primal** (minimize in model space): `PCG`, `FGMRES`, `MINRES`, `GMRESR`, `PLanczos`, `PFF`

**Dual** (minimize in observation space): `IPCG`, `RPCG`, `RPLanczos`, `SaddlePoint`

**DR (Derber-Rosati)**, uses auxiliary variable with B⁻¹x: `DRPCG`, `DRIPCG`, `DRPLanczos`, `DRPBlockLanczos`, `DRPFOM`, `DRGMRESR`, `LBGMRESR`

## Local Ensemble Solvers (5 total)

Configured via `local ensemble DA: { solver: "<name>" }`:

| Solver | Description |
|--------|-------------|
| `Deterministic LETKF` | Local Ensemble Transform Kalman Filter (Hunt et al. 2007) |
| `Stochastic LETKF` | LETKF with perturbed observations |
| `Deterministic GETKF` | Generalized ETKF with modulated-ensemble vertical localization (Lei 2018) |
| `Stochastic GETKF` | GETKF with perturbed observations |
| `EAKF` | Ensemble Adjustment Kalman Filter, serial scalar-obs update (Anderson 2003) |

See [ensemble-da.md](ensemble-da.md#local-ensemble-solvers).

## Cost Functions (5 total)

Every variational cost function minimizes `J(x) = Jb + Jo [+ Jc]` where Jb is the background term, Jo the observation term, and Jc an optional constraint (e.g. `CostJcDFI` for digital filter initialization). All live in `src/oops/assimilation/`. Configured via `cost type` in YAML:

| YAML Name | Class | Control Variable | Needs TLM/ADM? | Notes |
|-----------|-------|------------------|----------------|-------|
| `3D-Var` | `CostFct3DVar` | 3D state at window midpoint | No | `J = ½(x-xb)ᵀB⁻¹(x-xb) + ½(y-H(x))ᵀR⁻¹(y-H(x))`. Fastest. |
| `3D-FGAT` | `CostFct3DFGAT` | 3D state at initial time | Yes | Background forecast to obs times, H(x) evaluated at correct time; analysis is single-time. `fgat final evaluation: true` makes the final evaluation use bg trajectory + accumulated increment at obs times. |
| `4D-Var` | `CostFct4DVar` | Initial condition x₀ | Yes | Strong constraint: state must lie on trajectory `M(x₀)`. `J = ½(x₀-xb)ᵀB⁻¹(x₀-xb) + ½Σₜ (yₜ-Hₜ(Mₜ(x₀)))ᵀRₜ⁻¹(...)`. |
| `4D-Var-Weak` | `CostFctWC4DVar` | 4D: states at sub-window boundaries + model-error increments qₖ | Yes | Weak constraint: allows `qₖ ~ N(0,Qₖ)`. Sub-windows distributed across `commTime`. |
| `4D-Ens-Var` | `CostFct4DEnsVar` | 4D state at snapshot times | No | 4D ensemble B provides time covariance; no TLM/ADM needed. |

**Jc** (`CostJcDFI`): takes a `norm:` sub-config (`name: Scalar`, `alpha`, default 1.0) (no top-level `alpha`). The norm is built from `NormFactory<MODEL>` with the filtered variables and mid-window state.

**Jb classes**: `CostJb3D` (single-time B, used by 3D-Var/FGAT/4D-Var), `CostJb4D` (4D-Ens-Var), `CostJbJq` (weak 4D-Var, B + model error Q per sub-window). Key ops: `linearize()`, `Bmult()`, `Bminv()`, `randomize()`.

**Jo** (`CostJo.h`): runs observers, loads `ObsValue`, computes departures `H(x)-y`, applies `R⁻¹` to get gradient, returns `½ ydep · gradFG`. Rejected obs (qcflag != 0 → obs error masked to missing) are skipped via missing-value propagation in `ObsVector` arithmetic and `dot_product_with`.

**`ObsSpaces` construction**: `ObsSpaces<OBS>` takes the *whole* `observations:` section, not the `observers:` list. The obs-space specs must sit under an `observers:` key; if it is absent the constructor throws `eckit::UserError`. Keys placed directly under `observations:` become per-obs-space defaults, applied by `detail::applyObsSpaceDefaults` in `base/ObsSpaces.h`. Recognized keys: `obs data container: ObsGroup|OSDF` (sets each space's `use data frame container` bool) and `max io pool size: <int>` (sets each space's `io pool.max pool size`, must be >= 1). Obs-space-level settings always win. `ObsSpaces::redistribute(config)` re-decomposes each space whose obs-space config has a `redistribution` sub-config (refuses while any `ObsDataVector` is still attached). `CostJo`, `HofX3D`, `HofX4D`, and `LocalEnsembleDA` pass the full section. `test/interface/ObsTestsFixture.h` also accepts a bare `observers` sequence, with a deprecation warning.

**`ObsSpaces` access and dependents**: `ObsSpaces` holds `std::shared_ptr<ObsSpace<OBS>>` and is iterated with `begin()`/`end()` (plus `size()`, `has(name)`); there is no `operator[]`. Each `oops::ObsSpace<OBS>` (`base/ObsSpace.h`) carries its own `observers[i]` entry, read via `obs_config()`, `operator_config()`, `obserror_config()`. So `ObsAuxControls`, `ObsAuxCovariances`, `ObsErrors`, `ObsLocalizations`, and `CostJbObsAux` are constructed from `ObsSpaces` alone, and `Observers`/`ObserversTLAD` from `(ObsSpaces, get-values config)`. `ObsAuxCovariance::write()` takes no arguments.

**Non-const obs aux during H(x)**: `ObsOperatorBase::simulateObs`, `interface::ObsOperator::simulateObs`, and `Observer(s)::initialize` take `ObsAuxControl_ &` **non-const**, so an obs operator may initialize its bias coefficients while computing H(x) (see the ufo VarBC cold start). `CostJo::setPostProc` `const_cast`s `xx.obsVar()`; on the ensemble side `EnsembleObserversBase::computeHofX4D` takes `ObsAux_ &` non-const, and `NonlinearEnsembleObservers`/`LinearEnsembleObservers::computeHofX` build a local `ObsAux_` per call. `CostJbObsAux` reads `obs bias.cold start.enable` per obs space and, on the first outer loop, adopts the cold-started coefficients as the Jb background so Jb does not pull them back toward zero. Every `OBS::ObsOperator::simulateObs` must match this signature.

**Outer/inner loops** (`Variational::execute`): outer loop does NL model eval + relinearization of B/TLM/H; inner loop runs the minimizer against the linearized problem to produce δx; update `x ← x + δx`; repeat.

**Variational outputs**: a top-level `final:` block is rejected (`ASSERT`), as are `output.prints`, `output.increment to structured grid`, and `output.analysis to structured grid`. Outputs live under `output:`; `output.increment` and `output.analysis` each take one config or a list. `IncrementalAssimilation` dispatches each entry on `grid type` (default `native`): increments go to `IncrementWriter` (native) or `StructuredIncrementWriter`, analyses to `StateWriter` (native) or `StructuredStateWriter`. `output.do not evaluate o minus a: true` writes without O-A. Diagnostic `prints` sit under `variational:`.

## Ensemble Inflation Options

See [ensemble-da.md](ensemble-da.md#inflation).

## Observation Distribution Modes

See [ioda.md](ioda.md#obs-distributions). Local ensemble DA uses `Halo` (patch `center`/`radius` injected by `LocalEnsembleDA`).

## PseudoModel

`oops::PseudoModel<MODEL>` (`generic/PseudoModel.h`; `PseudoModelState4D.h` is a separate class): model-agnostic "model" that reads pre-computed states from files at each time step instead of running a forecast. Used for H(x) and testing applications where model integration is unnecessary. Supports `states from template` for many time steps. The non-template config validators (`MultipleStateTemplateConfigValidator`, `PseudoModelConfigValidator`) live in `generic/PseudoModel.cc`.

## Cross-Validation (LocalEnsembleDA)

See [ensemble-da.md](ensemble-da.md#letkf--getkf-grid-point-loop).

## Helper Applications (`runs/`)

Beyond the main DA applications, oops provides:
- `GenEnsPertB`: generate ensemble with random perturbations from B matrix
- `AddIncrement`: add analysis increment to model state
- `DiffStates`: compute difference between two states
- `EnsRecenter`: recenter ensemble around a provided state
- `EnsMeanAndVariance`: compute ensemble mean and variance
- `GenHybridLinearModelCoeffs`: generate H-TLM (Hybrid Tangent Linear Model) coefficients

## LocalEnsembleDA Driver Options

See [ensemble-da.md](ensemble-da.md#localensembleda-flow-localensembledaexecute).

## Factory Pattern

See [factory-pattern.md](factory-pattern.md#instantiatefactory-pattern). Minimizers, cost functions, covariances, inflation methods, and local ensemble solvers are all selected by name from YAML.

## YAML Configuration

All applications are driven by YAML files. Test configs live in `l95/test/testinput/`, `qg/test/testinput/`, and `coupled/test/testinput/`. Reference outputs for comparison are in `testref/` or `testoutput/`.

## Data Flow (Variational DA)

See [observation-data-flow.md](observation-data-flow.md#3dvar-cycle-end-to-end).

## Data Flow (Local Ensemble DA)

See [ensemble-da.md](ensemble-da.md#applications).

## Cross-Repo Interfaces

oops defines the `MODEL` and `OBS` template contracts that all other repos implement:

- **Model repos** (fv3-jedi, mpas-jedi, pyiri-jedi) implement `MODEL` traits: Geometry, State, Increment, etc., plus `static void registerModels()` to register their forecast models.
- **UFO/IODA** implement `OBS` traits via `ufo::ObsTraits`: ObsSpace (ioda), ObsOperator (ufo), GeoVaLs (ufo)
- **SABER** registers as a covariance model via `saber::instantiateCovarFactory<MODEL>()`
- **GetValues** (`base/GetValues.h`) bridges MODEL state to OBS operators by interpolating to obs locations; see [cross-repo-interactions.md](cross-repo-interactions.md#how-getvalues-bridges-model-to-observations).

See `claude/cross-repo-interactions.md` for full details.
