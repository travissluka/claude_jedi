# FV3-JEDI

> Last updated against commit `ef443c9e` (2026-12-07). Run `cd bundle/fv3-jedi && git log --oneline ef443c9e..HEAD` to see what changed since.
>
> **Covers:** fv3jedi::Traits, fv3jedi::{Geometry,State,Increment,Model,LinearModel,VariableChange,LinearVariableChange,ModelBias,ModelData}, FV3_FORECAST_MODEL backends (GEOS/UFS/FV3CORE), cubed-sphere geometry, LAM support, FV3LM linear model, GFS/GEOS I/O backends, FV3-JEDI/FMS interop, opaque-handle Fortran pattern, VertRemap (lapse-rate vertical remap after horizontal interpolation).

## Overview

Interface between JEDI and FV3-based models (GEOS, GFS, UFS). Supports global and LAM (Limited Area Model) domains on cubed-sphere geometry. Source at `bundle/fv3-jedi/`. Version 1.12.0. C++17/Fortran 2008.

Build/test quirks (FV3_FORECAST_MODEL, FV3_PRECISION, deps) in `claude/build-and-test.md`.

## OOPS Traits (`src/fv3jedi/Utilities/Traits.h`)

Maps all oops abstract types to fv3jedi implementations:

| oops Type | fv3jedi Class |
|-----------|--------------|
| Geometry | `fv3jedi::Geometry` |
| State | `fv3jedi::State` |
| Increment | `fv3jedi::Increment` |
| LinearModel | `fv3jedi::Tlm` |
| Covariance | `fv3jedi::ErrorCovariance` |
| VariableChange | `fv3jedi::VariableChange` |
| LinearVariableChange | `fv3jedi::LinearVariableChange` |
| LocalInterpolator | `oops::UnstructuredInterpolator` |
| ObsLocalization | `ufo::ObsLocalization` |

`Traits` also defines `static void registerNorms() {}` and `static void registerModels()` (`Utilities/Traits.cc`), which registers `interface::Model<Traits, ModelWrapper>` under `FV3LM`, `GEOS`, `PSEUDO`, `UFS`.

## Source Layout (`src/fv3jedi/`)

### Geometry (`Geometry/`)
Manages cubed-sphere grid: dimensions (npx, npy, npz), ntiles (6 for global), vertical hybrid coordinates (ak/bk), FMS initialization. Fortran modules handle FV3 grid generation (`fv3_control.F90`, `fv3_grid_tools.F90`, `fv3_eta.F90`, `fv3_mp_mod.F90`).

Key config: `akbk` file path, `layout` (MPI decomposition), `io_layout`, `field table`, `namelist`, `do vertical remapping` (bool, default false: enables lapse-rate vertical remap after horizontal interpolation in `State::changeResolution`; consumers query it via `Geometry::doVerticalRemapping()`).

### State / Increment (`State/`, `Increment/`)
Hold variables at a datetime via ATLAS FieldSet. State supports `read()`, `write()`, `analytic_init()` (DCMIP test cases). Increment provides linear algebra (`axpy`, `dot_product_with`, `schur_product_with`, `dirac`), serialization for MPI, and `getLocal`/`setLocal` for localization.

EnKF State/Increment methods (`addFields`, `removeFields`, `allReduceInPlace`, `schur_quotient_with`): see [cross-repo-interactions.md](cross-repo-interactions.md#state) and [ensemble-da.md](ensemble-da.md#model-side-contract). Implemented directly on State and Increment.

With vertical remapping on, `State::changeResolution()` runs `VertRemap` after horizontal interpolation; it asserts `surface_geopotential_height` is present in the target geometry's fields.

### Fields & FieldMetadata (`Fields/`, `FieldMetadata/`)
`FieldsMetadata` describes each field: long name, levels, data kind (R4/R8), tracer flag, units, mathematical space. `FieldsMetadataDefault.h` provides defaults for GEOS/GFS, including:
- `ln_air_pressure` (full levels; consumed by VertRemap via the Vader `LnAirPressure_A` recipe)
- soil-analysis fields `soilt1-4`, `soill1-3`, `soilw1-4`, plus a `soil14` entry (likely meant `soill4`). The `soil14` typo is an on-disk long-name string that YAML/obs-op code must match verbatim.
- 2 m humidity `water_vapor_mixing_ratio_wrt_moist_air_at_2m` (units `kgkg-1`)
- surface geopotential `geopotential_at_surface` (distinct from `surface_geopotential_height`, which VertRemap uses)
- near-surface winds: GEOS `u10m`/`v10m` are `eastward_wind_at_10m`/`northward_wind_at_10m`; GFS `u_srf`/`v_srf` (lowest model layer) are `eastward_wind_at_surface_adjacent_layer`/`northward_wind_at_surface_adjacent_layer`. Also `wind_speed_at_10m`, `wind_to_direction_at_10m`, and `ratio_of_wind_at_10m_to_wind_at_surface_adjacent_layer`.

`Utilities/Constants.cc` holds Vader-name aliases for physical constants (`standard_gravitational_acceleration`, `gas_constant_of_dry_air`, `ozone_mixing_ratio_conversion_factor`), same values as `grav`/`rdry`/`constoz`, just alternate lookup keys.

### Model (`Model/`)
`ModelWrapper` dispatches to concrete implementations via factory:
- **`ModelFV3LM`**: linearized FV3 dynamical core (from fv3-jedi-lm)
- **`ModelGEOS`**: GEOS GCM integration
- **`ModelUFS`**: UFS ATM coupling (ATM-only, ATMAERO, S2S)
- **`ModelPseudo`**: identity/no-op (testing)

Interface: `initialize(State&)`, `step(State&, ModelBias&)`, `finalize(State&)`.

### Tangent Linear Model (`Tlm/`)
`Tlm` wraps fv3-jedi-lm for TL/AD. Stores trajectory as `std::map<DateTime, F90traj>`. Methods: `setTrajectory()`, `stepTL()`, `stepAD()`.

### Variable Changes (`VariableChange/`, `LinearVariableChange/`)
`VariableChange` chains VADER with fv3jedi-specific transforms:
- **Control2Analysis**: control variables → analysis variables
- **Analysis2Control**: analysis variables → control variables (NL `VarChaA2C`, linear `LinVarChaA2C` in `LinearVariableChange/Control2Analysis/`)
- **Model2GeoVaLs**: model grid → observation locations

There are no `changeVarInverse*` methods: inverse transforms are separate named variable changes.

Fortran helper modules in `VariableChange/Utils/`: `pressure_variables_mod.f90`, `temperature_variables_mod.f90`, `moisture_variables_mod.f90`, `height_variables_mod.f90`, `wind_variables_mod.f90`, `surface_variables_mod.f90`.

`VaderCookbook.h` registers the fv3-jedi Vader extensions (incl. the `ln_air_pressure` recipe path used by VertRemap).

FEMPS (Finite Element Multigrid Pressure Solver) in `VariableChange/femps/` for geopotential calculation.

### Vertical Remapping (`Utilities/fv3jedi_vertical_remap.{h,cc}`)
`VertRemap` uses Vader to build `ln_air_pressure` from source and target orography, then remaps fields with lapse-rate extrapolation (β = −6.5e-3 K/m, ε = 1e-9). Invoked by `State::changeResolution` and by `IOStructuredGrid` to account for orography changes after horizontal interpolation.

### I/O System (`IO/`)
`IOBase` abstract factory with three backends:
- **FV3Restart** (`IOFms`): FMS restart files (native FV3 format)
- **CubeSphereHistory**: cube-sphere tile structure
- **StructuredGrid** (`IOStructuredGrid`, also registered as `auxgrid`): interpolated regular lat/lon via GlobalInterpolator

Config key: `filetype` in YAML (`fms restart`, `cube sphere history`, `structured grid`).

FV3Restart regional single-tile path: `use_fms_lib: false` (single tile only) bypasses FMS and uses native parallel NetCDF, with `m_TwoPhaseScatterGather.f90` doing slab scatter/gather and `module_fv3lam_stats.f90` scanning level/type info. Keys (regional path only): `write into existing files` (reuse existing file metadata), `default output resolution` (`native`/`32bit`/`64bit`), `lustre stripe size` (bytes), `max io batch size` (slabs in flight, 0 = one per node).

`IOStructuredGrid` supports vertical remapping on write via `do vertical remapping: true` + `orography filename: <nc>`; it reads the target orography via `readStructuredFields()` and applies `VertRemap` before writing.

`IOStructuredGrid` read mode reads GDAS Gaussian-grid files and interpolates to the FV3 grid: `mode` (`read`/`write`, default `write`), `input filename` (required for read), optional `lon_min`/`lon_max`/`lat_min`/`lat_max` subset.

### ErrorCovariance (`ErrorCovariance/`)
Delegates to SABER for background error covariance.

GSIbec configs (`gsi static covariance`) need `geopotential_at_surface` in the analysis/state variable lists and in the `Control2Analysis` linear-variable-change input/output lists, plus a `field io names: { geopotential_at_surface: phis }` entry, since the saber GSI block resolves `phis` from it. `adjoint test: true` (`adjoint tolerance: 1e-9`) is set on the SABER covariance in the GSI test YAMLs. Requires `gsibec` 1.4.4.

## Executables (`src/mains/`)

| Executable | Purpose |
|-----------|---------|
| `fv3jediVar` | 3D/4D variational DA |
| `fv3jediForecast` | Nonlinear forecast |
| `fv3jediHofX` / `fv3jediHofXNoModel` | Observation operator H(x) |
| `fv3jediEDA` | Ensemble Data Assimilation |
| `fv3jediLETKF` / `fv3jediEnsGETKF` | Local ensemble methods |
| `fv3jediAddIncrement` | Apply analysis increments |
| `fv3jediConvertState` | Variable transformations |
| `fv3jediConvertToStructuredGrid` | Cube sphere → lat/lon |
| `fv3jediDiffStates` | State difference |
| `fv3jediErrorCovarianceToolbox` | Covariance manipulation |
| `fv3jediAtoD.f90` / `fv3jediDtoA.f90` | A-grid/D-grid wind transform |

## Linear Model Package (fv3-jedi-lm)

Separate repo at `bundle/fv3-jedi-lm/`. Provides linearized FV3 dynamical core and physics:
- `src/dynamics/atmos_cubed_sphere/model_tlmadm/`: TL/AD of FV3 dynamics
- `src/physics/`: linearized moist, GWD, radiation, turbulence physics
- `src/utils/tapenade/`: automatic differentiation utilities

## Fortran vs C++ Split

- **Fortran**: I/O (FMS/NetCDF), geometry/grid setup (FV3 core), state/increment data containers, model integration, TLM/adjoint, field operations, variable change physics
- **C++**: OOPS interface layer (Traits, wrappers), configuration, variable change orchestration, factories, main executables
- **Bridge**: `*.interface.h` files with `extern "C"` functions, F90 registry pattern for object handles

## YAML Configuration Pattern

```yaml
geometry:
  akbk: Data/fv3files/akbk64.nc4
  npx: 13
  npy: 13
  npz: 64
  layout: [1, 1]
  field table: Data/fv3files/field_table_gfdl
  fms initialization:
    namelist filename: Data/fv3files/input_geos_c12.nml

background:
  datetime: 2020-12-15T00:00:00Z
  filetype: cube sphere history
  provider: geos
  datapath: Data/inputs/geos_c12
  state variables: [ua, va, t, ps, ...]

background error:
  covariance model: SABER
  saber central block: { ... }
```
