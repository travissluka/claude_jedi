# Observation Data Flow in JEDI

> **Covers:** IODA ObsSpace load → GetValues → GeoVaLs → ObsOperator::simulateObs → ObsFilters chain → ObsError (R) → CostJo path. QC flag → obs error masking to missing → minimizer skip. EffectiveError/EffectiveQC naming. Observer::finalize. obserr→R update cycle.

End-to-end trace of how observations move from IODA files through UFO operators to the oops cost function.

## Overview

```
IODA File → ObsSpace → GetValues → ObsOperator H(x) → QC Filters → Cost Function Jo
```

Six stages, spanning three repos: ioda (stages 1, 6), ufo (stages 3, 4), oops (stages 2, 5). The `Observer<MODEL, OBS>` class in oops orchestrates stages 2-4.

## Stage 1: IODA File → ObsSpace

**Entry**: `ObsSpace` constructor (`ioda/src/ObsSpace.cc`)

1. **Read obs data** from HDF5/NetCDF files into either an OSDF frame (default) or an ObsGroup container
2. **Distribute across MPI** via `Distribution` (default `RoundRobin`; `Halo` overlaps and uses `patchObs()` for exclusive ownership). See [ioda.md](ioda.md#obs-distributions).
3. **Time window filter**: discard obs outside `[window.start, window.end)`
4. **Categorize variables**: `obsvars_` (all), `initial_obsvars_` (from file), `derived_obsvars_` (computed), `assimvars_` (simulated by H(x))

**Data containers**:
- `osdf::IFrame` (default) or `ObsGroup` for raw storage
- `ObsVector` wraps data with linear algebra ops and missing-value semantics

## Stage 2: ObsSpace → GetValues (Model Interpolation)

**Orchestrator**: `Observer<MODEL, OBS>` (`oops/src/oops/base/Observer.h`)

### Observer::initialize (each outer loop)

1. Build the `ObsFilters` for this iteration and run `filter_->preProcess()`: pre-GetValues QC (time/domain checks)
2. First call only: collect required variables from operator, bias, and filters; build `Locations` (lat/lon/time per sampling method) from `obsop_->locations()`; create one `GetValues` for the obs space (skipped when GeoVaLs are read from file)

### GetValues

Obs locations are sent to the model rank that interpolates them (`allToAll`), model fields are interpolated there during time stepping, and results return to the obs-owning rank to fill `GeoVaLs`. See [cross-repo-interactions.md](cross-repo-interactions.md#how-getvalues-bridges-model-to-observations).

### GeoVaLs (`ufo/src/ufo/GeoVaLs.h`)

Two storage formats:
- **Sampled**: multiple profiles per location (from multiple interpolation paths)
- **Reduced**: one profile per location (averaged/reduced from sampled). Used by bias predictors and filters.

## Stage 3: GeoVaLs → ObsOperator H(x)

**Called in**: `Observer::finalize` (`oops/src/oops/base/Observer.h`)

### Sequence

1. `obsop_->computeReducedVars()`: reduce multi-path GeoVaLs for filters/bias
2. `filter_->priorFilter(geovals)`: background-dependent QC (before H(x))
3. `obsop_->simulateObs(geovals, yobsim, biascoeff, qcflags, ybias, ydiags)`: **compute H(x)**
4. `filter_->postFilter(geovals, yobsim, ybias, ydiags)`: post-H(x) QC

### ObsOperator contract (`ufo/src/ufo/ObsOperatorBase.h`)

```cpp
virtual const oops::Variables & requiredVars() const = 0;  // model vars needed
virtual void simulateObs(const GeoVaLs &, ioda::ObsVector & hofx,
                         ObsDiagnostics &, const QCFlags_t &) const = 0;

// ufo::ObsOperator (the factory-dispatching wrapper); note the non-const ObsBias:
void simulateObs(const GeoVaLs &, ioda::ObsVector &, ObsBias &,
                 const QCFlags_t &, ioda::ObsVector & ybias, ObsDiagnostics &) const;
```

- `requiredVars()`: which model variables to interpolate
- `locations()`: sampling method (default: vertical columns at obs times)
- `simulateObs()`: compute H(x) from GeoVaLs, write to `hofx` ObsVector

### Bias correction

`ObsAuxControl` holds bias coefficients (e.g., VarBC for radiances). The bias estimate is added to H(x) during `simulateObs()`. Bias predictors read from GeoVaLs (reduced format).

The obs-aux argument is **non-const**: `ufo::ObsOperator::simulateObs` calls `ObsBias::coldStart(odb_, yy, qc_flags)` on the raw H(x) *before* running `ObsBiasOperator`, so VarBC coefficients with no prior value can be seeded from the `y - H(x)` histogram mode (see `ufo.md`, VarBC cold start). `oops::CostJbObsAux` then adopts those cold-started coefficients as the Jb background on the first outer loop.

## Stage 4: QC Filters

**Manager**: `ObsFilters` (`ufo/src/ufo/ObsFilters.h`)

### Three filter stages

| Stage | When | Available Data | Example Filters |
|-------|------|---------------|-----------------|
| `preProcess()` | Before GetValues | Metadata only | Time/domain checks, missing value detection |
| `priorFilter(GeoVaLs)` | After GetValues, before H(x) | GeoVaLs | Background check, buddy check |
| `postFilter(GeoVaLs, H(x), bias, diags)` | After H(x) | Everything | Gross error check on \|y - H(x)\| |

### Filter mechanics

Each filter implements `applyFilter()`, which returns per-variable, per-location rejection flags. Rejections set QC flags in `ObsDataVector<int>`.

### QC flag values (`ufo/src/ufo/filters/QCflags.h`)

- `0` = pass (assimilated)
- `1` = passive (H(x) computed, not assimilated)
- `>1` = rejected: `missing=10`, `preQC=11`, `bounds=12`, `domain=13`, `Hfailed=15`, `buddy=22`, `fguess=19`, etc. (27 total flags)

### Effect on obs errors

After filtering, obs errors for rejected obs are masked:
```cpp
obserrfilter_.mask(qcflags_);    // Set to missing where flag > 0
Rmat_->update(obserr);           // Update R matrix with modified errors
```

Filters can also inflate obs errors (e.g., Bayesian background check).

## Stage 5: Cost Function Assembly

**Class**: `CostJo` (`oops/src/oops/assimilation/CostJo.h`)

### Jo computation

1. `observers_->finalize(yeqv, qcflags)`: get H(x) and final QC flags
2. Load observations: `yobs = Observations(obspaces, "ObsValue")`
3. Compute departures: `ydep = H(x) - y`
4. Compute gradient: `gradFG = R⁻¹ · (H(x) - y)`
5. Compute cost: `Jo = 0.5 · (H(x) - y)ᵀ · R⁻¹ · (H(x) - y)`

**Rejected obs don't contribute**: they are masked as missing values, and `dot_product_with()` skips missing entries.

### Departures (`oops/src/oops/base/Departures.h`)

Container of per-obs-type `ObsVector`s. Global dot product sums across obs types with MPI reduction.

### ObsErrors / R matrix (`oops/src/oops/base/ObsErrors.h`)

- `multiply(Departures)`: apply R
- `inverseMultiply(Departures)`: apply R⁻¹
- Typically diagonal: `R[i,i] = obs_error_variance[i]`

### Integration into total cost

`CostFunction` aggregates: `J = Jb + Jo + Jc + ...`

## Stage 6: ObsVector Linear Algebra

**Class**: `ObsVector` (`ioda/src/ObsVector.h`)

### Storage

`std::vector<double> values_`: flat array `[loc0_var0, loc0_var1, ..., loc1_var0, ...]`. Size = `nlocs × nvars` per MPI rank. Missing value constant marks rejected/invalid data.

### Missing-value-aware operations

All arithmetic skips missing values:
- `operator+=`, `-=`, `*=`, `/=`: skip where either operand is missing
- `dot_product_with()`: local sum of non-missing products + `MPI_Allreduce`
- `nobs()`: count non-missing across all ranks (MPI reduction)

### Masking

```cpp
void mask(const ObsDataVector<int> & qcflags);  // Set to missing where flag > 0
```

Once masked, the observation is invisible to all subsequent operations. This is how rejected obs are excluded from Jo.

## MPI Synchronization Points

| Point | Where | What |
|-------|-------|------|
| Obs distribution | ObsSpace constructor | Obs assigned to ranks via Distribution |
| GetValues exchange | `GetValues` constructor (`allToAll`), `finalize`/`fillGeoVaLs` (`iSend`/`iReceive`) | Obs locations to interpolating ranks; interpolated values back to obs owners |
| Dot product | `ObsVector::dot_product_with()` | Local sum + `MPI_Allreduce` |
| Obs count | `ObsVector::nobs()` | Local count + `MPI_Allreduce` |
| Patch ownership | `Distribution::patchObs()` | Prevents double-counting in Halo distribution |

## Rejection Flow

```
Filter sets QC flag > 0
  → mask(qcflags) applied to H(x) ObsVector
    → values set to missing constant
      → dot_product_with() skips missing
        → Jo excludes rejected obs term
```

## 3DVar cycle end to end

Where the observation path sits in a full variational run (`oops::Variational` → `IncrementalAssimilation`):

```
YAML
  cost function:
    ├─ geometry ─────────────→ MODEL::Geometry (grid, MPI layout)
    ├─ background ───────────→ MODEL::State (read from file)
    ├─ background error ─────→ covariance via CovarianceFactory
    │                           (covariance model: SABER → saber::ErrorCovariance<MODEL> → block chain)
    └─ observations ─────────→ ioda::ObsSpace[] (stage 1)
                               ufo::ObsOperator[], ufo::ObsFilters[], ufo::ObsBias
  variational:
    ├─ minimizer ────────────→ oops::Minimizer (DRPCG, PCG, ... via factory)
    └─ iterations ───────────→ one entry per outer loop
  output: ───────────────────→ analysis / increment writers

Execution:
1. CostFunction<MODEL, OBS> built from `cost function:` (cost type 3D-Var → CostFct3DVar)
2. Outer loop: nonlinear evaluation; GetValues interpolates the background to obs
   locations, ObsOperator computes H(x_b), filters run, departures d = y - H(x_b);
   B, H, and obs bias are relinearized
3. Inner loop: the minimizer solves for dx in control space, applying the linearized
   operators as matrix objects (BMatrix, HMatrix/HtMatrix, RinvMatrix, HtRinvHMatrix,
   HessianMatrix, depending on the algorithm):
   a. B dx (SABER: Increment → FieldSet → block chain → FieldSet → Increment)
   b. H dx (GetValues TL: Increment → interpolate → GeoVaLs → ObsOperator TL)
   c. H^T dy (adjoint of b)
   d. R^{-1} dy
4. Update x ← x + dx; repeat outer loops per `iterations:`
5. Variable change (VADER + model-specific) if needed; write `output:`
```

## Key Files Reference

| Stage | Class | File |
|-------|-------|------|
| 1 | ObsSpace | `ioda/src/ObsSpace.h`, `.cc` |
| 1 | Distribution | `ioda/src/distribution/Distribution.h` |
| 2 | Observer | `oops/src/oops/base/Observer.h` |
| 2 | GetValues | `oops/src/oops/base/GetValues.h` |
| 2 | GeoVaLs | `ufo/src/ufo/GeoVaLs.h`, `.cc` |
| 3 | ObsOperatorBase | `ufo/src/ufo/ObsOperatorBase.h` |
| 4 | ObsFilters | `ufo/src/ufo/ObsFilters.h`, `.cc` |
| 4 | QCflags | `ufo/src/ufo/filters/QCflags.h` |
| 5 | CostJo | `oops/src/oops/assimilation/CostJo.h` |
| 5 | Departures | `oops/src/oops/base/Departures.h` |
| 5 | ObsErrors | `oops/src/oops/base/ObsErrors.h` |
| 6 | ObsVector | `ioda/src/ObsVector.h`, `.cc` |
