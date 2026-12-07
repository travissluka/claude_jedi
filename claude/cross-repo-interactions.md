# Cross-Repo Interactions

> Last updated 2026-12-07. Based on the same repo commits as the individual `claude/*.md` files.
>
> **Covers:** MODEL template contract (Geometry/State/Increment/Model/LinearModel/VariableChange/LinearVariableChange/ErrorCovariance/ModelAux*/LocalInterpolator/ModelData), ufo::ObsTraits, GetValues<MODEL,OBS>, saber::ErrorCovariance<MODEL>, instantiateCovarFactory, instantiateObsFilterFactory, instantiateObsLocFactory, ATLAS as shared data layer, impact map (what-changes-affects-what), C++/Fortran interop patterns (ISO_C_BINDING / opaque-handle / ATLAS bridge), coupled DA, CRTM integration.

## The Two Template Parameters

All JEDI algorithms in oops are templated on `MODEL` and `OBS`:

```cpp
oops::Variational<fv3jedi::Traits, ufo::ObsTraits>
oops::LocalEnsembleDA<mpas::Traits, ufo::ObsTraits>
```

- **`MODEL`** is a Traits struct (defined in each model repo) bundling all model-specific types: Geometry, State, Increment, LinearModel, VariableChange, ErrorCovariance, etc. It must also define `static void registerNorms()` (may be empty), called by `oops::instantiateNormFactory<MODEL>()`, and `static void registerModels()`, called by `oops::instantiateModelFactory<MODEL>()`, which registers a `ModelMaker<MODEL, interface::Model<MODEL, IMPL>>` under each model name.
- **`OBS`** is `ufo::ObsTraits` (`ufo/src/ufo/ObsTraits.h`), bundling observation types from both UFO and IODA: `ioda::ObsSpace`, `ioda::ObsVector`, `ufo::ObsOperator`, `ufo::GeoVaLs`, `ufo::ObsFilters`, `ufo::ObsBias`, etc.

## What MODEL Must Implement

oops `interface/` headers wrap the inner classes automatically; model repos only implement the inner types. Every implementation class needs `static const std::string classname()`.

### Geometry: `Geometry(const eckit::Configuration &, const eckit::mpi::Comm &)`

| Method | Purpose |
|--------|---------|
| `GeometryIterator begin()/end() const` | Gridpoint iteration |
| `std::vector<double> verticalCoord(std::string &) const` | Vertical coordinate values |
| `std::vector<size_t> variableSizes(const Variables &) const` | Levels per variable at one location (typically delegates to `FieldsMetadata`) |
| `bool levelsAreTopDown() const` | True if vertical levels ordered top→bottom (fv3-jedi and soca hardcode true) |
| `const eckit::mpi::Comm & getComm() const` | MPI communicator |
| `const atlas::FunctionSpace & functionSpace() const` | ATLAS function space (grid) |
| `const atlas::FieldSet & fields() const` | ATLAS fields (lat, lon, masks) |

### State

Required constructors: `(Geometry, Variables, DateTime)` (empty), `(Geometry, Configuration)` (read/analytic), `(Geometry, State)` (copy + resolution change), `(State)` (copy).

| Method | Purpose |
|--------|---------|
| `validTime()`, `updateTime(Duration)` | Time accessors |
| `read/write(Configuration)` | File I/O |
| `norm()`, `variables()`, `zero()` | Basic queries/ops |
| `accumul(double, const State &)` | `this += w * other` |
| `toFieldSet(FieldSet &) const` / `fromFieldSet(const FieldSet &)` | **ATLAS bridge.** `toFieldSet` includes halo; `fromFieldSet` reads interior only. |
| `serialSize()`, `serialize(vec)`, `deserialize(vec, i)` | Used in 4DEnVar, weak 4DVar, Block-Lanczos |
| `addFields(Variables)`, `removeFields(Variables)` | Allocate zeroed new fields / drop existing ones |
| `allReduceInPlace(const eckit::mpi::Comm &)` | Sum across ensemble comm |

### Increment

Required constructors: `(Geometry, Variables, DateTime)` (zero), `(Geometry, Increment)` (copy + resolution), `(Increment, bool copy=true)` (copy or zero with same shape).

| Method | Purpose |
|--------|---------|
| `diff(State, State)` | Set to `state1 - state2` |
| `zero()`/`zero(DateTime)`, `ones()`, `sqrt()` | Bulk element ops |
| `dirac(Configuration)` | Impulse response (SABER tests) |
| `+=`, `-=`, `*=(double)`, `axpy(w, dx)` | Linear algebra |
| `dot_product_with(Increment)`, `schur_product_with(Increment)` | Inner/Hadamard products |
| `schur_quotient_with(Increment)` | Elementwise divide |
| `allReduceInPlace(const eckit::mpi::Comm &)` | Sum across ensemble comm |
| `random()` | Randomize (tests) |
| `accumul(double, const State &)` | `this += w * state` (WeightedDiff) |
| `getLocal(GeometryIterator)` → `LocalIncrement`, `setLocal(LocalIncrement, GeometryIterator)` | Column access, **essential for LETKF/GETKF** |
| `read/write/norm/variables/validTime/updateTime` | As State |
| `toFieldSet/fromFieldSet` | ATLAS bridge |
| `serialSize/serialize/deserialize` | Serialization support |

### Model (Nonlinear): `Model(Geometry, Configuration)`

Not a traits typedef: each implementation class `IMPL` is wrapped as `interface::Model<MODEL, IMPL>` and registered by `MODEL::registerModels()`. Required methods:
`initialize(State)`, `step(State, ModelAuxControl)`, `finalize(State)`, `timeResolution()`.

### LinearModel (TLM/ADM): `LinearModel(Geometry, Configuration)`

Required for 4DVar. TL runs forward; AD runs backward.

| Method | Purpose |
|--------|---------|
| `setTrajectory(State, State, ModelAuxControl)` | Store NL trajectory |
| `initializeTL/stepTL/finalizeTL(Increment)` | TL pass |
| `initializeAD/stepAD/finalizeAD(Increment)` | AD pass (ModelAuxIncrement modified) |
| `timeResolution()`, `stepTrajectory()` | Timing |

### GeometryIterator

Forward iterator over gridpoints (LocalEnsembleDA). Methods: `operator==`, `operator!=`, `operator*` (→ `eckit::geometry::Point3(lon, lat, vert)`), `operator++`.

### VariableChange / LinearVariableChange

- **Nonlinear**: `changeVar(State, Variables)`
- **Linear**: `changeVarTraj(State, Variables)`, `changeVarTL`, `changeVarAD`

The oops contract has no inverse methods. `ModelSpaceCovarianceBase::inverseMultiply` with a `linear variable change` needs an explicit `inverse linear variable change:` YAML block (its input/output variables are overwritten from the forward change).

### ErrorCovariance: `Covariance(Geometry, Variables, Configuration, State, State)`

`randomize(Increment)`, `multiply(Increment, Increment)`, `inverseMultiply(Increment, Increment)`. Most model repos leave this as a stub; SABER registers `"SABER"` in the covariance factory instead.

### ModelAuxControl / ModelAuxIncrement / ModelAuxCovariance

Auxiliary state for model bias/parameters; minimal stubs in most repos. ModelAuxIncrement supports full linear algebra + `diff(Control, Control)`.

### ModelData: `ModelData(Geometry)`

`modelData()` (metadata as config), `oops::Variables defaultVariables() const` (instance method, not `static`; looks up defaults from the `Geometry`'s `FieldMetaData`).

### LocalInterpolator: `LocalInterpolator(Configuration, Geometry, lats, lons)`

`apply(Variables, State, mask, vec)`, `apply(Variables, Increment, mask, vec)`, `applyAD(Variables, Increment, mask, vec)`. `apply` must leave masked-out targets **untouched** in the buffer (not even a missing value): GetValues relies on this across time sub-windows. A non-generic `LocalInterpolator` (not derived from `atlasbase::Interpolator`) must also provide `static makeTargetPartitioner(const Geometry &)` returning an object with `int interpolatingTask(lat, lon) const` (generic ones get `oops::SourceProximityPartitioner` from `GeometryData`); GetValues uses it to scatter targets to source-grid tasks. Most repos (fv3-jedi, mpas-jedi, soca) use `oops::UnstructuredInterpolator`; pyiri-jedi uses custom interpolators for field-aligned geometry.

## How GetValues Bridges Model to Observations

`oops::GetValues<MODEL, OBS>` (`oops/src/oops/base/GetValues.h`) is the critical bridge. `Observer::initialize` creates one per obs space (unless GeoVaLs are read from file) for all required variables; `oops::Locations<OBS>` wraps one `ufo::SampledLocations` per sampling method and GetValues loops over them internally.

**Constructor (target exchange):**
1. `LocalInterpolator<MODEL>::makeTargetPartitioner(geom)` (generic interpolators: `oops::SourceProximityPartitioner` from `GeometryData`); `partitioner.interpolatingTask(lat, lon)` picks the geometry rank that interpolates each obs location.
2. Per sampling method, obs coordinates (lat, lon, serialized time) are packed per destination task; `recvLayout_` (`ObsBufferDescriptor`, counts per interpolating task per sampling method) is built, and the constructor throws `eckit::UserError` if any per-task buffer would exceed `INT_MAX` doubles.
3. `comm_.allToAll(coords_mt, coords_ot)` sends coordinates to the interpolating tasks ("mt": grouped by interpolating task; "ot": grouped by obs-owning task).
4. Each rank concatenates received targets from all obs-owning tasks, in ascending task order, into one list per sampling method (`sendLayout_` records the counts) and builds one `LocalInterpolator<MODEL>` per sampling method over them.

**Time stepping:** `process(State)` / `processTL(Increment)` call `LocalInterpolator::apply` with a time mask each model step; `oops::TimeInterpolationAccumulator` owns the time-weighting rule and the placement of weighted values into the unified per-sampling-method buffer. `apply` must leave masked-out entries untouched (see LocalInterpolator above).

**Return exchange:** `finalize()` packs the unified buffers into per-task buffers with `splitByTask` (`base/ObsRedistributor.{h,cc}`; `joinTasks` is its inverse, used on the adjoint path), then posts non-blocking `iSend`/`iReceive` per task (not `allToAll`); `fillGeoVaLs(GeoVaLs)` completes them with `waitAny` and fills `GeoVaLs<OBS>` on the obs-owning rank. `ufo::ObsOperator::simulateObs(GeoVaLs, ...)` then computes H(x).

`ObsBufferDescriptor` (buffer sizing/layout) and `TimeInterpolationAccumulator` are MODEL/OBS-independent and unit-tested in `src/test/base/GetValuesUtils.h`, so edit and test them there.

## How SABER Provides Error Covariance to Any Model

`saber::ErrorCovariance<MODEL>` (`saber/src/saber/oops/ErrorCovariance.h`):

1. Inherits `oops::ModelSpaceCovarianceBase<MODEL>`; plugs into oops cost function as the B matrix
2. Converts `MODEL::Increment` → `atlas::FieldSet` using model-provided `toFieldSet()`
3. Applies SABER block chain on ATLAS FieldSets (model-agnostic)
4. Converts back via `fromFieldSet()`

**This is why all model repos must implement `toFieldSet()`/`fromFieldSet()`**: it's the bridge to SABER.

SABER also provides `Localization<MODEL>` for ensemble methods (same FieldSet conversion pattern).

SABER block base classes are `OuterBlockBase` / `CentralBlockBase` (wrapped by `CentralBlockWrapper`), registered through `OuterBlockMaker` / `CentralBlockMaker`. Out-of-tree blocks (e.g. soca `SaberBlocks/`) derive from these. Filter-type blocks (`NICASFilter`, `DiffusionFilter`, `SpectralAnalyticalCorrelation`) are central blocks run inside an `OuterBlockChain`; `DiffusionImpl` is the shared diffusion implementation.

## How UFO and IODA Split the OBS Contract

`ufo::ObsTraits` (`ufo/src/ufo/ObsTraits.h`) bundles types from **both** repos:

| Type | Source Repo | Purpose |
|------|------------|---------|
| `ObsSpace` | **ioda** | Observation data container, file I/O, MPI distribution |
| `ObsVector` | **ioda** | Vector of observation values |
| `ObsDataVector<T>` | **ioda** | Templated observation data |
| `ObsOperator` | **ufo** | Forward operator H(x) |
| `LinearObsOperator` | **ufo** | TL/AD of H(x) |
| `GeoVaLs` | **ufo** | Model state at obs locations |
| `ObsFilters` | **ufo** | QC filter chain |
| `ObsError` | **ufo** | Observation error covariance R |
| `ObsBias` | **ufo** | Observation bias correction |
| `ObsDiagnostics` | **ufo** | H(x) diagnostics for filters |
| `SampledLocations` | **ufo** | Interpolation paths |

**ioda** handles data I/O and storage. **ufo** handles physics (operators, filters, bias).

**OBS-side contract points that cost time:**

- `OBS::ObsSpace` has no oops base class (`ioda::ObsSpace` and the toy ObsSpaces derive only from `util::Printable`). oops wraps it in `oops::interface::ObsSpace<OBS>`; `oops::ObsSpace<OBS>` (`base/ObsSpace.h`) derives from that wrapper and also holds the obs space's `observers:` entry, exposed as `obs_config()`, `operator_config()`, `obserror_config()`. `OBS::ObsSpace` must provide `const util::TimeWindow & timeWindow() const` (the wrapper's `timeWindow()` returns that const ref, and `windowStart()`/`windowEnd()` read it) and `redistribute(const eckit::Configuration &)`; `oops::ObsSpaces::redistribute` forwards each `obs space.redistribution:` subconfig when present.
- `simulateObs` takes its obs-aux argument **non-const**: `simulateObs(const GeoVaLs_ &, ObsVector_ &, ObsAuxControl_ & obsaux, const ObsDataInt_ &, ObsVector_ &, ObsDiags_ &)` in both `oops::ObsOperatorBase` and `oops::interface::ObsOperator`, mirrored by `ufo::ObsOperator::simulateObs(..., ObsBias &, ...)`. This lets an operator initialize bias coefficients while computing H(x) (the ufo VarBC cold start). Any out-of-tree `OBS::ObsOperator` must match.
- `oops::ObsSpaces<OBS>` is constructed from the **whole `observations:` section**, not the `observers:` list. The obs-space specs must sit under `observers:` (absent key → `eckit::UserError`), and keys directly under `observations:` act as per-obs-space defaults (`detail::applyObsSpaceDefaults`; keys listed in `oops.md`). Every driver that builds `ObsSpaces` (including mains such as ufo's `RunCRTM`) and every obs YAML must use this shape.

## How VADER Integrates with Model Variable Changes

VADER is a non-template library operating on `atlas::FieldSet` directly. Model repos use it in their `VariableChange` implementations:

```
fv3jedi::VariableChange::changeVar(State, Variables)
  → VADER::changeVar(FieldSet, Variables)   // generic recipes first
  → fv3jedi-specific transforms             // model-specific fallback
```

- VADER's `planVariable()` algorithm auto-discovers recipe chains from available ingredients
- If VADER can't produce a variable, the model-specific transform handles it
- Both fv3-jedi and mpas-jedi use this pattern; pyiri-jedi has simpler variable changes

SABER also uses VADER internally via `VaderBlock` (in `saber/src/saber/vader/`) for variable transforms within covariance block chains.

## Factory Instantiation Wiring

See [factory-pattern.md](factory-pattern.md#executable-registration). Each model main calls the `instantiate*Factory` functions for the repos it uses (SABER covariance/localization, UFO filters, obs localization) before constructing the oops application, which is why model mains are ~10 lines.

## ATLAS as the Common Data Layer

ATLAS (`atlas::FieldSet`, `atlas::FunctionSpace`) is the shared data representation across all repos:

- **Model repos** store State/Increment data as ATLAS FieldSets, expose via `toFieldSet()`/`fromFieldSet()`
- **SABER** operates exclusively on ATLAS FieldSets for covariance operations
- **VADER** operates exclusively on ATLAS FieldSets for variable transforms
- **oops** uses `oops::FieldSet3D`/`FieldSet4D` wrappers around ATLAS FieldSets
- **UFO** uses its own `GeoVaLs` (Fortran-backed) for obs-location data, separate from ATLAS

The ATLAS FieldSet is the "lingua franca" that lets SABER and VADER work with any model without knowing its internals.

## Data Flow: Complete 3DVar Cycle

See [observation-data-flow.md](observation-data-flow.md#3dvar-cycle-end-to-end).

## Impact Map: What Changes Where

| If you change... | You may need to update... |
|-----------------|--------------------------|
| oops interface contract (e.g., new method on State) | All model repos (fv3-jedi, mpas-jedi, pyiri-jedi, soca, L95, QG) |
| ufo::ObsTraits (new type alias) | All model repo mains that instantiate with `ufo::ObsTraits` |
| oops `ObsOperatorBase::simulateObs` signature | Every `OBS::ObsOperator` implementation (ufo, plus any out-of-tree obs backend) |
| oops `ObsSpaces` constructor / `observations:` YAML shape | All applications constructing `ObsSpaces`; all obs YAML in every repo's tests |
| SABER block interface | All blocks in saber; model repos unaffected (ATLAS abstraction) |
| VADER recipe | No other repos need changes (auto-discovered via cookbook) |
| ioda::ObsSpace API | ufo (uses ObsSpace in operators/filters), model repo tests (YAML obs configs) |
| Model Geometry/State | Only that model repo; oops/saber/ufo are insulated by templates |
| ATLAS FieldSet format | Potentially everything (it's the shared data layer) |
| YAML config schema | Tests in the affected repo; possibly downstream model repo tests |
| CRTM coefficient files or API | ufo CRTM operators; all model repo radiance tests |
| oops coupled types (GeometryCoupled, etc.) | coupling repo; soca+fv3-jedi coupled tests |

## C++/Fortran Interop Patterns (Shared Across Repos)

Three patterns used throughout JEDI:

1. **UFO pattern**: `*.cc` ↔ `*.interface.h` (C declarations) ↔ `*.interface.F90` (ISO_C_BINDING wrappers) ↔ `*_mod.F90` (Fortran modules). Used by UFO operators, SABER BUMP, ioda engines.

2. **Opaque handle pattern** (mpas-jedi, fv3-jedi): C++ holds an integer handle (`F90geom`, `F90state`), passes it to `extern "C"` functions with `_f90` suffix. Fortran side uses a registry/linked-list to look up the actual Fortran derived type.

3. **ATLAS bridge pattern**: C++ converts to `atlas::FieldSet`, Fortran accesses the same memory via ATLAS Fortran API (`atlas_FieldSet`). Used by SABER, model repos for `toFieldSet()`/`fromFieldSet()`.

## Coupled Data Assimilation

The **coupling** repo enables atmosphere-ocean coupled DA using oops coupled types:
- `oops::GeometryCoupled<fv3jedi::Traits, soca::Traits>` (two geometries)
- `oops::StateCoupled<fv3jedi::Traits, soca::Traits>` (atmosphere and ocean states)
- `oops::AuxCoupledModel<fv3jedi::Traits, soca::Traits>` (coupled model bias)

This enables coupled 3DVar/4DVar, coupled forecasting, and coupled H(x) with a unified state spanning both atmosphere and ocean.

## CRTM Integration

CRTM (Community Radiative Transfer Model) provides satellite radiance simulation. UFO wraps it as observation operators: `ObsRadianceCRTM` (forward), `ObsRadianceCRTMTLAD` (TL/AD), `ObsAodCRTM` (aerosol optical depth). `ufo_radiancecrtm_mod.F90` / `ufo_crtm_utils_mod.F90` map GeoVaLs to CRTM atmospheric profiles.
