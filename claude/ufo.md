# UFO (Unified Forward Operators)

> Last updated against commit `fa948b68` (2026-12-07). Run `cd bundle/ufo && git log --oneline fa948b68..HEAD` to see what changed since.
>
> **Covers:** ObsOperator, LinearObsOperator, CompositeObsOperator, GeoVaLs, SampledLocations, ObsFilters, ObsBias, ObsDiagnostics, ObsError (Diagonal/WithinGroupCov/CrossVarCov/DiagonalInvGamma/Diffusion), ObsLocalization (Hor/HorGC99/HorSOAR/VertLocalization/Obs3DLocalization), QCflags, ObsFunctions, SuperOb filter + superob algorithms, VarBC cold start, variable transforms, FilterBase, QCmanager (see also `ufo-filter-lifecycle.md`), ObsTraits, CRTM/RTTOV integration.

## Overview

Mixed C++17/Fortran 2008 library providing observation operators, QC filters, bias correction, and related components for data assimilation. Source at `bundle/ufo/`.

UFO is built only as part of the bundle. Depends on: `oops`, `ioda`, `eckit`, `fckit`, `NetCDF`, `Eigen3`, `Boost`, `MPI`. Optional: `crtm`, `rttov`, `gsw`, `ropp-ufo`, `geos-aero`.

## Build and Tests

```bash
cmake --build build --target ufo -j16                        # build only UFO targets
ctest --output-on-failure --test-dir build/ufo -R <name>     # single test (partial match)
ctest --output-on-failure --test-dir build/ufo -E coding_norms
ctest --test-dir build/ufo -N                                # list tests
```

Tests are named `ufo_<name>` via `ufo_add_test(NAME ...)` (`cmake/ufo_functions.cmake`), with prefixes `opr_`/`linopr_` (operators), `qc_` (filters), etc.; e.g. `ufo_opr_pathsum_slant`. Executables are `test_<Class>.x` (`test_ObsOperator.x`, `test_ObsFilters.x`, ...).

## Coding Standards

- **C++**: Google style (`.clang-format`), line length 100. Lint: `tools/ufo_cpplint.py <file>` (config in `CPPLINT.cfg`, `src/CPPLINT.cfg`).
- **Fortran**: Fortran 2008 standard, no extensions.
- FPE trapping is on in tests (`OOPS_TRAPFPE=1`); disable per test with `NOTRAPFPE` in cmake.

## Architecture

### Core Abstractions (`src/ufo/`)

- **`ObsOperatorBase`** / **`ObsOperator`**: base class and wrapper for forward operators H(x), factory-registered. Each has a matching `LinearObsOperatorBase` for TL/AD.
- **`ObsFilterBase`** / **`ObsFilter`**: base class for QC filters.
- **`ObsFilters`**: container running all configured filters for an obs space. `QCmanager` (`src/ufo/QCmanager.h`) is not a filter and not factory-registered; `ObsFilters` holds it as `qcmanager_` and calls `preSetQc()` before filters, `postSetQc(hofx)` after POST filters, `finalSetQc()` at the end. Details in `ufo-filter-lifecycle.md`.
- **`GeoVaLs`**: model state interpolated to obs locations (C++ wrapper over `ufo_geovals_mod.F90`). `allocate(nlev, vars)` is private, reachable only by its friend `ObsDiagnostics`.
- **`ObsDiagnostics`**: diagnostics produced by operators (for filters and output).
- **`ObsBias`** / **`ObsBiasOperator`**: bias correction state and application.
- **`SampledLocations`** (`SampledLocations.h`): vertical interpolation paths at obs locations; one location may be sampled by several paths (e.g. GNSS-RO). Key API: `nlocs()`, `pathsGroupedByLocation()`, `isInTimeWindow()`, `areLocationsSampledOnceAndInOrder()` (fast-path check).

### Observer Lifecycle

Per obs type: PRE filters (metadata only) → GetValues to `GeoVaLs` → PRIOR filters → `ObsOperator::simulateObs` → POST filters (departures available). Stage is chosen by which YAML list a filter sits in (`obs pre filters` / `obs prior filters` / `obs post filters`), or auto-detected from data dependencies under `obs filters`; see `ufo-filter-lifecycle.md`.

Gotcha: `DerivedObsValue` overshadows `ObsValue`. If a transform writes `DerivedObsValue/airTemperature`, that value is used for departures. `getScalarOrFilterData` takes an optional `skipDerived` flag (default `false`) for callers that need the un-derived value.

### Operators (`src/ufo/operators/`)

Each subdirectory (e.g. `crtm/`, `rttov/`, `gnssro/`, `identity/`, `vertinterp/`, `radarpolarimetric/`) is a self-contained operator with optional TL/AD. C++ calls Fortran via an `interface.F90` layer.

**Meta-operators** (wrap or dispatch to other operators):
- **Composite** (`compositeoper/`): splits simulated variables across operators; each component handles a disjoint subset.
  ```yaml
  obs operator:
    name: Composite
    components:
    - name: VertInterp
      variables: [relativeHumidity, windNorthward]
    - name: Identity
      variables: [surfacePressure]
  ```
- **Categorical** (`categoricaloper/`): picks an operator per obs from a categorical variable (e.g. surface type).
- **TimeOperLinInterp** (`timeoper/`): interpolates H(x) in time between model states.
- **Density Reduction** (`densityreduction/`): reduces obs density before applying another operator.

**CRTM** (`crtm/`):
- `linear obs operator` accepts `nullify jacobian params`: list of `{variable, channels}` (variable must be in `Absorbers`; `channels` is an int-set string like `1, 5-10`) whose Jacobians are zeroed in TL/AD.
- Near-surface wind GeoVaLs: `wind_speed_at_10m` + `wind_to_direction_at_10m` (direction blown toward), or `eastward_wind_at_10m` / `northward_wind_at_10m` for `SurfaceWindGeoVars: uv`.
- `ShareCoefficients` (default true) keeps coefficients loaded and shared across CRTM operators; `false` loads per call. Test: `test/ufo/ObsOperatorShared.h`.
- `ProfilesPerBatch` (optional int, in `obs options`): profiles per CRTM call; unset means derived from a memory estimate.
- **ExtinctionCoefficientProfileCRTM** (`ObsExtCoeffProfCRTM`): lidar-style extinction profile on CRTM. Params are exactly `ObsRadianceCRTMParameters`; the obs space must be grouped into records (`obsgrouping: group variables: [sequenceNumber]`), one path per record, channels select wavelengths. Forward only.

**RTTOV** (`rttov/`): supports RTTOV v13 and v14, selected at build time. v14 lives under `rttov/CPP/v14/` (C++ via `rttovcpp_interface.h`) and `rttov/Fortran/v14/` (`ufo_radiancerttov_mod`, `ufo_radiancerttov_tlad_mod`, `ufo_radiancerttov_utils_mod`, `ufo_reconradop_mod`). The C++ operator `RTTOVCPP` supports all-sky: `use hydrometeors` (default false) plus `hydrometeor variables` (GeoVaLs names); hydrotable read from `<CoefPath>/rttov_hydrotable_<SensorID>.dat`. TL/AD includes Jacobians for active hydrometeors (`rttovcpp_activeHydrometeors`; cloud fraction is input only) and handles empty chunks and sparse profile IDs after rejections. Test: `amsua_rttovcpp_allsky_v14.yaml`. The Fortran v14 path skips (with a warning) non-sea profiles whose atlas emissivity lookup fails or gives values outside (0, 1] (`ufo_rttov_init_atlas_emissivity`); test `mtgirs_rttov_atlas_rejection_v14.yaml`.

**Radar**:
- **PPRO** (`radarpolarimetric/ppro/`, `ObsPPRO`): dual-pol variables (Zhh / ZDR / KDP / ρhv) from model microphysics. `polarimetric operator`: `Zhang21` (exponential PSD, T-matrix) or `TCWA2` (gamma PSD, Rayleigh); `microphysics option` (Thompson default) plus melting / Dm-tuning params. Shared microphysics config in `operators/radarshared/` (`MicrophysicsOptions.h`), also used by `radarreflectivity/directZDA`.
- **RadarDopplerWind** (`radardopplerwind/`): `terminal velocity` (m/s, default 0) is a constant fall speed subtracted from `w` before projecting onto the beam (drops out of TL/AD).

**PathSum** (`pathsum/`, `PathSumOper`): weighted sum of `geoval variable` along a path; with path-length weights it approximates a path integral (e.g. electron density to TEC via `scaling factor`). `path type: vertical` (default) or `slant`; slant geometry from GeoVaLs named by `path point latitude variable` / `path point longitude variable` / `path point height variable` (defaults `pathPointLatitude` / `pathPointLongitude` / `pathPointHeight`). Weights from `weight variable` (GeoVaLs), a YAML `weights` vector, or internal trapezoidal integration. Also `height range: [zmin, zmax]` and `use km for height`; interpolation to the exact height bounds is vertical-path only. Tests: `ufo_opr_pathsum_vertical`, `ufo_opr_pathsum_slant`.

**Marine**:
- **SeaIceFreeboard** (`marine/seaicefreeboard/`): linear `F = alpha*h_ice + beta*h_snow` from single-category `sea_ice_thickness` / `sea_ice_snow_thickness` (per unit ice area, no concentration weighting), with TL/AD. Required `instrument`: `lidar` / `radar Ka` (total freeboard) or `radar Ku` (ice-only freeboard). Required bounded densities (kg/m3): `sea ice density` [850, 950], `surface snow density` [50, 450], `sea water density` [990, 1035].
- **ADT** (`marine/adt/ObsADT.cc`): global mean-offset accumulation excludes QC-failed and non-finite obs.

**Other operator keys**:
- **ColumnRetrieval** (`columnretrieval/`, pure C++ `SatColumnAlgorithm`): `stretchVertices` (`none` default / `top` / `bottom` / `topbottom`) matches obs and background vertices.
- **Aerosols**: `AodMassFraction` has TL/AD for the UKCA dust model; `AodExt` takes `model extinction units coeff` (default 1, e.g. 1000 for km-1 to m-1).
- **SfcCorrected**: TL/AD covers 2 m temperature (`airTemperatureAt2M`).
- **GroundgnssMetOffice** (`groundgnss/ZenithTotalDelayMetOffice/`): FOV averaging via `num_fov` (1 = off, or 9) and `fov_radius` (km, default 25).
- **GnssroDiffPhaseROPP2D** (`gnssro/DiffPhaseROPP2D/`): polarimetric RO differential phase via ROPP 2D, with TL/AD. `obs options`: `use_compress` (0), `n_horiz` (31, odd), `top_2d` (km, 20), `dtheta` (rad), `spline_interp` (false), `i_spline` (2), `produce_hydro` (false; hydrometeor-contribution diagnostics). Compiled only with `-DROPP_PRO=ON` (stubs if ropp-ufo is absent); tests `opr_`/`linopr_gnssrodphaseropp2d` need both.
- **GnssroBndROPP1D / GnssroBndROPP2D**: also take `spline_interp` / `i_spline` when compiled with the `ropp_pro` cpp macro (`-Dropp_pro`; the `ROPP_PRO` CMake option does not set it).
- **BackgroundError operators** (`backgrounderroridentity/`, `backgrounderrorvertinterp/`): interpolate background-error GeoVaLs to obs locations. `ObsBackgroundErrorVertInterp` takes optional `error scaling field` / `error scaling field group` (scale by an obs-space variable); missing values propagate.

### Filters (`src/ufo/filters/`)

Common filter keys (`FilterParametersBase`):
- `identifier`: sub-config with `name` (required), `logging`, `diagnostic flag`, `diagnostic flag new`. With diagnostic flags on, the filter writes `DiagnosticFlags/<name><iteration>[_new]/<var>`, so per-filter rejections are traceable across outer loops (`ObsFilterBase::setIteration()`/`getIteration()`).
- `variable maps`: inline list of `VariableNameParameters`, an alternative or override to the file-based `observation alias file` (also on `ObsOperatorParametersBase`).
- `layers:` on `ufo::Variable`: same range syntax as `channels:` (e.g. `1-34`), aliased onto `channels_`; pairs with ioda's `ObsDimensionId::Layer`. Test: `ufo_qc_boundscheck_layers`.
- Actions (`actions/`): `apply to whole record` (`RecordActionUtils`) makes `accept`/`reject`/`set` act on whole records instead of single locations.

Filters (registered name in quotes where it differs from the class):
- General QC: `BackgroundCheck`, `BayesianBackgroundCheck`, `DifferenceCheck`, `Gaussian_Thinning`, `StuckCheck`, `TrackCheck`, `MetOfficeBuddyCheck`, `HistoryCheck`.
- **DuplicateThinning**: flags duplicates within tolerances on `variable names`; optional `analysis_time` + `analysis_time_tolerance` keep obs near analysis time, with a `min_spacing` (default PT6H) temporal pass and `equidistant_time_selection` (`after`/`before`) tie-breaker.
- **Percentile** (`QCflags::percentile`): flags obs outside a central percentile range per group; `lower percentiles`/`upper percentiles` in [0,100], `inclusive central range`; numpy-style linear interpolation.
- **EnsembleStatistics**: writes per-obs ensemble statistics to ObsSpace. `IGObsStdDev` writes an effective inverse-gamma obs std dev to `IGObsError` (via `relative variance`), consumed by `ObsErrorDiagonalInvGamma`.
- **"Step Check"** (`QCflags::step`): per-station step-magnitude check on `TrackCheckUtilsParameters` record grouping. Keys: `step threshold`, `inclusive step threshold`, mutually exclusive `number step tolerance` / `percentage step tolerance` / `use average step`, `circular period`, chunked averaging (`chunk size`, `ignore last chunk if incomplete`, `remove stuck chunks`, `chunk stuck tolerance`).
- **"Record Threshold Rejection"** (`QCflags::recordthreshold`): within each record, rejects all entries before or after the first that crosses a threshold. Keys: `threshold value` (scalar or variable), `threshold variable`, `rejection type` (`less than`/`less than or equal to`/`greater than`/`greater than or equal to`), `data order` (`ascending`/`descending`), `threshold from all locations in record` (default `false`; `true` searches outside the `where` clause too).
- **"Variable Assignment"** `type: bool`: `true`/`false` (any case) or numeric (0 = false); no `missing` token; accepts float/int ObsFunctions, not DateTime; cannot assign to `ObsValue` / `DerivedObsValue`.
- **"Find Nearest Neighbors"**: not QC (`qcFlag()` is `pass`); moves values from reference-point to query-point locations. Locations selected by non-missing `query point variable` / `reference point variable`; coords from `MetaData/latitude`/`longitude`. `output assignment` is the source; `output variables` and `distance output variables` (one entry per neighbor rank) receive values and distances. `algorithm: brute force`, `distance method: haversine`, `distance units` `m`/`km`/`mi`/`nmi`. Reference points are MPI-gathered and de-duplicated, so results are rank-independent.
- **"Use Nearest Neighbors"**: consumes Find Nearest Neighbors output via a polymorphic `algorithm` (factory in `src/ufo/usenearestneighbors/`): `gather and match timestamp`, `reference point variables mean`, `local plane fit`. Keys: `identifier variable`, `nearest neighbor identifier variables`.
- **SharedListCheck** (`QCflags::black`): rejects or keeps obs per an external list file (GSL aircraft rejectlist, mesonet uselist, provider lists). Keys: `shared list file`, `list to use`, either `variable to check` or `compound check` (list of `obs variable` / `sublist to use`), `flag mode: flag matched` (default) or `flag unmatched`. Parsed lists cached per rank in the `SharedListStore` singleton keyed by path. Examples in `resources/sharedListCheck/`.
- **SuperOb** (`SuperObParameters.h`, algorithms in `src/ufo/superob/` via `SuperObFactory`): collapses each record to one superob. `algorithm: {name: ...}`: `mean obs`, `mean OmB`, `radar`, `circular mean obs` (scipy `circmean`, `lower bound` / `exclusive upper bound` default 0..2π), `count obs`, `max obs`, `range obs` (max minus min).
  - All algorithms: `assign to all values in record` (default `false`; `true` writes the superob to every location and rejects none) and `grouping variable` (de-duplicates identical values in a record; throws if their values or QC flags disagree).
  - Filter-level optional vectors, one entry per filter variable: `set values outside where clause to missing` (default `true`), `increment if non-missing`, `variables to increment` (integer variables), `increment values`, `increment whole record`, `increment whole record respects where` (default `true`). Validated into `ValidatedSuperObParameters`; `computeSuperOb()` returns `bool` so a record can decline.
- 1D-Var sub-filters: `gnssroonedvarcheck/`, `refractivityonedvarcheck/`, `rttovonedvarcheck/`.

### ObsFunctions (`src/ufo/filters/obsfunctions/`)

~100 implementations. Categories: error models (ObsErrorBound*, ObsErrorFactor*, ObsErrorModel*), cloud detection (CLWRet*, CloudDetect*, CloudCostFunction), geometry (SolarZenith, TropopauseEstimate, ImpactHeight), wind (WindDirAngleDiff, SatWinds*), satellite (SymmCldImpact, NearSSTRetCheckIR), time (TimeBinner, LinearTimeInterpolate), general (DrawValueFromFile, Conditional, DateTimeOffset, CircularDifference, Statistic, ProfileVerticalSmoothing).

Notable keys and behaviors:
- `abort if invalid operation`: invalid arithmetic throws or yields missing via `warnOrThrow<ExceptionType>()`. `ElementMultiply` defaults `true` (throw); `Arithmetic` (registered `LinearCombination`) defaults `false`. In `Arithmetic`, log of a value <= 0 (`log bases` / `total log base`) also goes through `warnOrThrow`; `absolute value` / `truncate` apply before validity checks.
- `Statistic`: MPI-global arithmetic/harmonic/weighted mean, median, mode, stddev, variance, assigned to every location; usually paired with `Variable Assignment` + `where`.
- `LinearTimeInterpolate`: piecewise-linear time interpolation/extrapolation to a target datetime (variable or literal full/time-only timestamp), multi-point bracketing, `allow gap interpolation`.
- `ProfileVerticalSmoothing`: per-profile local polynomial regression with height-dependent widths.
- `SymmCldImpact`: Harnisch et al. (2016) when `btlim` is set, else Okamoto et al. (2014).
- `ObsErrorFactorTopoRad`: required `sensor: infrared | microwave`, optional `height groups` list of `{channels, height}`; channels in no group keep factor 1.
- `ObsErrorFactorConventional`: GSI `errormod` inflation for dense profiles, factor `sqrt(2*window/(dpAbove+dpBelow))` from pressure spacing to the nearest usable ob above/below (each capped at the window). Profiles must be grouped and sorted by descending pressure. Keys: required `inflate variables`; `test QCflag` (default filter flags), `test QCthreshold` (3, PreQC only), `distance threshold` (m, 0 = off), `height interval` (500 m), `reference temperature` (273 K), `pressure fraction` (0.02), `pressure` (`ObsValue/pressure`).
- `ObsErrorFactorDensity`: GSI-style inflation for dense aircraft obs, counting QC-passing obs in a space-time cylinder across ranks.
- `ModelLevelsBelowSurface`: GSI `rlow`. `ModelLevelIndex`: `select closest model index`, `invert model index`, `index model levels from one`.
- `LocationToObsSpace`: `label type: global location` (default) or `in-record location` (0-based).
- `PropagateOneValuePerRecord`: copies `variable to propagate` at `in-record location of value to propagate` (negative counts from end) to the whole record; optional `propagate to companion as well` with `propagation direction: from original | from extended`.
- `StableLayersCloudTopPressure`: keys `stable denominator`, `relative humidity denominator as a fraction`.
- All five `ModelHeightAdjusted*` functions (AirTemperature, SpecificHumidity, RelativeHumidity, MarineWind, WindVectorComponent) take `skip derived` (default false): read `ObsValue` even when a `DerivedObsValue` exists, so repeated adjustments don't compound.
- `ModelHeightAdjustedSpecificHumidity`: holds RH fixed while temperature is height-adjusted. Keys: `observed specific humidity variable`, `observed temperature variable`, `adjusted temperature variable`, `station pressure variable`, `model surface pressure variable` (fallback where station pressure is missing).
- `ModelHeightAdjustedAirTemperature`: `observed variable` (`name`, default `ObsValue/airTemperatureAt2M`), `model height` (`from: terrain | lowestModelLevel`, `offset in meters`), `temperature lapse rate in K/km` (`scheme: constant` with `value`, default 6.5; or `scheme: local` from model levels `level1`/`level2`, 1-based from surface, optional `bounds: {minvalue, maxvalue}`).

### Variable Transforms (`src/ufo/variabletransforms/`)

~30 transforms run via the `Variable Transforms` filter (`TransformBase` + factory); they write to `DerivedObsValue`. Categories: humidity (`RelativeHumidity`, `SpecificHumidity`), pressure/height (`PressureFromHeightForProfile`, `HeightFromPressure`, `PStar`, `AdjustedHeightCoordinate`), wind (`WindComponents`, `WindSpeedAndDirection`, `SurfaceWindScaling*`), satellite (`SatBrightnessTempFromRad`, `SatRadianceFromPCScores`), radar (`RadarBeamGeometry`), ocean (`OceanDensity`, `OceanTempToTheta`, ...).

Gotchas:
- RH units are explicit: `Cal_Humidity` requires `observation relative humidity units: percentage | fraction` (`RelativeHumidityUnits`) and throws if unset when RH is involved. Same required key on the `ModelHeightAdjustedRelativeHumidity` and `MetOfficeRelativeHumidityCorrection` ObsFunctions. vader's `relative_humidity` is a fraction.
- `SurfaceWindScalingHeight` / `SurfaceWindScalingPressure` request GeoVaL `ratio_of_wind_at_10m_to_wind_at_surface_adjacent_layer` (`var_sfc_fact10`); model interfaces must supply it. `SurfaceWindScalingHeight` subtracts `height_above_mean_sea_level_at_surface` before applying the GSI rules.
- `AdjustedHeightCoordinate` returns height above MSL: `height + (1 - f) * (model surface height - station elevation)`.

### Bias Correction (`src/ufo/predictors/`)

VarBC: `bias = Σ β_i p_i(x)`, β updated during minimization; persisted across windows via `ObsBias::write` (`output file` / `increment output file`).

Predictors (registered names): `constant`, `lapseRate`, `emissivityJacobian`, `cosineOfLatitudeTimesOrbitNode`, `sensorScanAngle`, `cloudWaterContent` (`CloudLiquidWater`), `satelliteOrbitalAngle`, `sineOfLatitude`, `interpolate_data_from_file`, `legendre`, `thickness`, `satelliteSelector`, `SymmCldImpact` (`SymmCldImpactPred`: Harnisch et al. 2016 GEOIR cloud predictor with `order`, `btlim`, sigmoid params), `obsMetadataPredictor`, `read_bias`. Mean lapse rates (`LapseRateHelper.h`, shared with CloudLiquidWater): exactly one of `tlapse` (file) or `calculated mean: true` (computed once then frozen); optional `save means` writes them in `tlapse` format.

**Cold start** (`ObsBiasColdStartParameters` in `ObsBiasParameters.h`), following step 1 of WRFDA `da_varbc_coldstart`:

```yaml
obs bias:
  cold start:
    enable: true               # default false
    force: false               # re-seed every (record, variable), not just all-zero ones
    histogram bins: 200
    histogram half width: 10.0
    minimum obs number: 10
```

`ObsBias::coldStart()` runs from `ObsOperator::simulateObs` on the first uncorrected H(x), so `simulateObs` takes a non-const `ObsBias &` (matching the non-const `ObsAuxControl_ &` in the oops template contract). For each (record, variable) whose coefficients are all zero (or all, under `force`), it sets only `constant` to the mode of the `y − H(x)` histogram and zeroes the rest. Channels with fewer than `minimum obs number` valid departures globally (ioda `Accumulator` + `commTime` reduction) are untouched. With cold start on, variables absent from `input file` are tolerated (as with `variables without bc`). Throws `eckit::BadParameter` with `bc by record`.

### Observation Error (`src/ufo/errors/`)

| Class | Notes |
|-------|-------|
| `ObsErrorDiagonal` | diagonal R |
| `ObsErrorWithinGroupCov` | correlations within profile/record groups (GC99/Markov/Gaussian); `applyBasicReconditioning` ridge-conditions the Gaussian profile |
| `ObsErrorCrossVarCov` | cross-variable correlations from file; R-localisation extracts a local block per location |
| `ObsErrorDiagonalInvGamma` | Bayesian inverse-gamma prior; reads stddev from `IGObsError` when present, else `ObsError`; writes the result back to `ObsError` |
| `ObsErrorDiffusion` | correlated R = D^{1/2} C D^{1/2}, C a Gaspari-Cohn correlation applied via `oops::Diffusion`, inverse via GMRESR |
| `ObsErrorReconditioner` | numerical conditioning helper |

`ObsErrorDiffusion` details:
- Mesh built on the first `update()` (post-QC; only obs with `obserr != missing` enter) and reused (`meshAndNormBuilt_`, `builtObsCount_` tripwire; `localObs2node_` maps obs to nodes, -1 = QC-failed).
- `correlation lengthscale` is a GC cutoff radius, divided by 3.67 to get the Daley lengthscale; `as gaussian: true` passes it through unconverted (mirrors the SABER diffusion block flag).
- `diagonal loading` (α in [0,1], default 0) blends α·D into R to speed GMRESR at wide L_R/Δx.
- Multi-PE supported; `allow any distribution` (default false) permits non-Atlas but geographically contiguous distributions on >1 PE.
- Optional `control grid` (`grid spacing`, `remove within`) builds a coarser mesh; `output diffusion mesh` dumps it.

### Localization (`src/ufo/obslocalization/`)

See [ensemble-da.md](ensemble-da.md#observation-localization).

### Supporting Components

- **`src/ufo/profile/`**: vertical profile checks (radiosonde). `ProfileCheckBase::runCheck` calls `doPrepareOutputColumns` before `doRunCheck`, so output columns exist on empty ranks or when the Basic check fails.
- **`src/ufo/utils/`**: interpolation, geometry, distance calculators, bin selectors, string and Met Office utilities; `ufo_hofxdiags_parse_mod.F90` (`ufo_parse_hofxdiags`) parses hofxdiags names for CRTM and RTTOV.

### C++/Fortran Interoperability

Fortran modules are wrapped with C interfaces in `*.interface.F90` / `*.interface.h` pairs. Example: `GeoVaLs.cc` ↔ `GeoVaLs.interface.h` ↔ `GeoVaLs.interface.F90` ↔ `ufo_geovals_mod.F90`.

### OOPS Integration

`ObsTraits` (`src/ufo/ObsTraits.h`) bundles types for oops templates:
- From **ioda**: `ObsSpace`, `ObsVector`, `ObsDataVector<T>`, `GeometryIterator` (= `ioda::ObsIterator`, used by sequential ensemble solvers)
- From **ufo**: `ObsOperator`, `LinearObsOperator`, `GeoVaLs`, `ObsFilters`, `ObsError`, `ObsBias`, `ObsDiagnostics`, `SampledLocations`

Model repos instantiate e.g. `oops::Variational<fv3jedi::Traits, ufo::ObsTraits>`. `GeoVaLs` are filled via oops `GetValues<MODEL, OBS>`. Configuration uses `oops::Parameters` (each class has a `Parameters_` typedef).

### Tests (`test/`)

- `test/mains/`: test executables. `test/ufo/`: test class headers (`ObsFilters.h`, `ObsOperatorShared.h`, ...).
- `test/testinput/unit_tests/`: unit-test YAMLs by component. `test/testinput/instrumentTests/`: per-instrument integration YAMLs.

## Adding New Components

- **Operator**: subclass `ObsOperatorBase` under `src/ufo/operators/<name>/`, register with `ObsOperatorMaker`; add a `LinearObsOperatorBase` subclass for TL/AD.
- **Filter**: subclass `FilterBase` (`src/ufo/filters/`), register via `FilterMaker` (walkthrough in `ufo-filter-lifecycle.md`).
- **ObsFunction**: subclass `ObsFunctionBase` in `src/ufo/filters/obsfunctions/`, register via `ObsFunctionMaker`.
- Add `CMakeLists.txt` entries and YAML unit tests.
