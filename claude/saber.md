# SABER (System for Atmospheric and Boundary Layer Error Representation)

> Last updated against commit `7aa85d6b` (2026-12-07). Run `cd bundle/saber && git log --oneline 7aa85d6b..HEAD` to see what changed since.
>
> **Covers:** CentralBlockBase, CentralBlockWrapper, OuterBlockBase, BlockParametersBase, BlockChainBase/BlockChainFactory, ParametricBlockChain, Normalization, EnsembleBlockChain (incl. scale-dependent localization), HybridBlockChain, OuterBlockChain, BUMP_NICAS, Diffusion/DiffusionImpl/DiffusionFilter, FastLAM, Bifourier (incl. BifourierCovarianceImpl/BifourierSpectralConverter/BifourierAnalyticalFilter/BifourierCovarianceSqrt), SpectralCovariance/Correlation/AnalyticalCorrelation, MGBF_Covariance, StdDev, GeographicalMask, ShadowLevels, VertLoc, DuplicateVariables, ID, GaussToCS, VaderBlock, TorchBalance, GSIBlockChain, QUENCH testbed, ErrorCovariance<MODEL>, ErrorCovarianceToolbox, ProcessPerts, Localization, multiply/multiplyAD/leftInverseMultiply/multiplySqrt/variance, direct/iterative calibration, dirac tests, CoupledErrorCovariance.

## Overview

C++/Fortran framework for building modular, composable error covariance models in JEDI. Source at `bundle/saber/`.

Error covariance operators are built by composing **blocks** into **chains**. Central blocks are self-adjoint (B = U Uᵀ); outer blocks are transforms applied before/after the central block.

**B matrix decomposition**: `B = T V K Σ C Σ Kᵀ Vᵀ Tᵀ` where T = variable transform (VADER), V = vertical balance, K = vertical localization, Σ = standard deviation scaling, C = horizontal correlation (BUMP_NICAS, Diffusion, etc.). Each factor is a SABER block; outer blocks (T, V, K, Σ) wrap the central block (C).

**Naming gotcha**: C++ framework classes carry no `Saber` prefix (`CentralBlockBase`, `CentralBlockWrapper`, `OuterBlockBase`, `BlockParametersBase`, `*Factory`/`*Maker`, `*BlockChain`), but the YAML keys do (`saber central block`, `saber outer blocks`, `saber block name`).

Language split: Fortran-heavy: BUMP (`.fypp` → `.F90`, called via `type_bump.h`), MGBF, GSI, some spectralb/vader interfaces. Everything else (framework, generic, bifourier, fastlam, diffusion, interpolation, torchbalance, OOPS glue) is C++. Build/test quirks in `claude/build-and-test.md`.

## Core Architecture

### Block Abstraction

**`CentralBlockBase`** (`src/saber/blocks/`): self-adjoint covariance blocks.
- `randomize()`, `multiply()`: base defaults exist (not pure virtual); square-root blocks (e.g. FastLAM) implement `randomCtlVec(field, member)` instead, backed by `saber/util/Randomization`
- `multiplySqrt()` / `multiplySqrtAD()`: square-root formulation (optional)
- `directCalibration()` (full ensemble in memory) / `iterativeCalibration()` (stream members, lower memory); `read:` loads pre-computed files, force write always saves results
- `read()` / `write()`: I/O for pre-computed parameters
- `variance()`: diagonal of B (default `NotImplemented`, see below)
- `ctlVecHash()`: identifies the control-vector basis (BUMP NICAS via `getCvHash`, FastLAM per layer, Bifourier via the transform); the default logs a warning and returns `"notImplemented"`

**`OuterBlockBase`** (`src/saber/blocks/`): transform blocks.
- `multiply()` / `multiplyAD()`: forward and adjoint
- `leftInverseMultiply()` / `rightInverseMultiply()`: inverse transforms
- `innerGeometryData()` / `innerVars()`: geometry/variable mapping
- `variance(FieldSet3D&)`: transforms an input variance fieldset in place (default `NotImplemented`)

Configuration base: `BlockParametersBase`; every block specifies `saber block name` for factory lookup.

### Block Chains

`ErrorCovariance<MODEL>` picks the chain via `covariance type`: `parametric` (default), `ensemble`, `hybrid`, or `gsi hybrid covariance` (`GSIBlockChain`).

**`ParametricBlockChain`**: static covariance.
- Optional outer blocks + one central block. Keys: `saber central block`, `saber outer blocks`, `time covariance` (`univariate` | `duplicated`, default; with `duplicated` only time-comm rank 0 builds the central block)
- Injects `time communicator rank` / `time communicator size` (from `fset4dXb.commTime()`) into the block config for block I/O only. BUMP forwards them to its namelist; with time size >1, NetCDF files get a `_time_<size>-<rank>` suffix (per-time-slot files in 4D runs).
- Optional `normalization:` key builds `saber/blocks/Normalization`: either `mode: one factor per level and per variable` with a `dirac:` point (`lon`/`lat`), which sets each factor to `1/√(B at that point)`, or `read:` (file list, optional `parallel IO`); optional `write:`. The factor is applied in `multiply`, `randomize`, `multiplySqrt`/`multiplySqrtAD`, and `variance()`. Tests `dirac_normalization_1`/`_2`.

**`EnsembleBlockChain`**: ensemble-based covariance.
- Keys: `ensemble`, `localization`, `ensemble transform`, `inflation field`, `inflation value`, `denominator for normalizing ensemble covariance`
- Ensemble sources: `ensemble`, `ensemble pert`, `ensemble base` + `ensemble pairs`, `ensemble pert on other geometry` + `ensemble geometry`, or `scales:` with a perturbation source in every scale. A top-level `members` must be nested under one of them. `deserialize()` throws `eckit::UserError` when no source is configured. An empty ensemble is legal; a single member is an error.
- **Ensemble transform**: chain of outer blocks applied via `rightInverseMultiply()` to members before covariance computation (any outer block works)
- **Inflation**: multiplicative field and/or scalar value
- **Normalization**: default denominator `N-1`; `denominator for normalizing ensemble covariance` overrides it. Applied once at load time by `readAndScaleEnsemble` (`saber/oops/Utilities.h`), which pre-multiplies each member by `1/√denom`, so `multiply`/`randomize`/`multiplySqrt` never divide at apply time.
- **Scale-dependent localization**: internally a `std::vector<ScaleData>`, one per entry of the optional `scales:` list. Each scale may set `filter`, `interpolator`, `localization`, `output` (`generic write`/`model write`), `ensemble pert`, `ensemble pert on other geometry`, `use residual from filter`, `localization at full resolution`. Filters split each member into scale bands at construction (recursive subtraction, optional interpolator to/from reduced resolution), mirroring `ProcessPerts`. `multiscale strategy: separated | crossed`: `separated` sums `nens × locCtlVec` sizes over scales, `crossed` requires equal per-scale control-vector sizes. Chain-level keys `recursive perturbations processing` and `sub-ensembles size` (per-sub-ensemble mean removal). Without `scales:`, localization must be present.

**`HybridBlockChain`**: weighted sum of covariances.
- Outer blocks + `components` (array of `covariance` + `weight`). `run in parallel: true` splits MPI ranks across components; `comm redistribution method` (default `"straight"`) selects the ATLAS field redistribution algorithm between parent and sub-communicators (`util::redistributeToSubcommunicator` / `util::gatherAndSumFromSubcommunicator`, delegating to `oops::CommRedistributionRepository`, which caches plans across calls)

**`OuterBlockChain`**: sequences outer blocks, applies adjoints in reverse order. Also backs **filter blocks**: `NICASFilter`, `DiffusionFilter`, and `SpectralAnalyticalCorrelation` wrap an `OuterBlockChain` to apply localization/correlation as a self-contained filter.

**`CentralBlockWrapper`**: container for multivariate central blocks (one or many concrete blocks in `groupCentralBlocks_`).
- `multivariate strategy` (default `"single"`): `"single"` (one `saber block name`, no `groups:`), `"univariate"`, `"duplicated"` (replicate per variable group), `"duplicated and weighted"` (with off-diagonal weights), `"crossed"`. `"single"` and `groups:` are mutually exclusive.
- Per-group keys inside `groups:` entries are `group central block` and `group outer blocks` (not `saber central block`; the chain's top-level keys keep the `saber` names).
- `"crossed"` asserts all groups have equal `ctlVecSize()` and `ctlVecHash()` (`checkCrossedConsistency()`); blocks without a `ctlVecHash()` skip the basis check.

### Chain Multiply Order

`B = Outer_N · ... · Outer_1 · Central · Outer_1ᵀ · ... · Outer_Nᵀ`. Outer blocks are stored innermost→outermost.

**Parametric chain**:
1. Adjoint pass (outer→inner): for `i = 0..N-1`, `outerBlock[i].multiplyAD(fset)`
2. `centralBlock.multiply(fset)`
3. Forward pass (inner→outer): for `i = N-1..0`, `outerBlock[i].multiply(fset)`

**Ensemble chain** (step 2 becomes):
```
For each member ie:
  if localization:
    tmp = fset ⊙ ensemble[ie]           # Schur product
    locBlockChain.multiply(tmp)         # Apply localization
    tmp = tmp ⊙ ensemble[ie]            # Second Schur
  else:
    tmp = ensemble[ie] * dot_product(fset, ensemble[ie])
  result += tmp
# No explicit 1/denom: members are pre-scaled by 1/√denom at load time.
```

**Hybrid chain** (step 2 becomes): for each component j, apply `√wⱼ`, multiply by component B, apply `√wⱼ` again, accumulate: `B_hybrid = Σⱼ √wⱼ · Bⱼ · √wⱼ` (self-adjoint).

| Method | Direction | Use Case |
|--------|-----------|----------|
| `multiply` | Forward (inner→outer) | Normal B application |
| `multiplyAD` | Adjoint (outer→inner) | Normal B application |
| `leftInverseMultiply` | Inverse (outer→inner) | Calibration: transform ensemble to inner space |
| `rightInverseMultiply` | Right inverse (inner→outer) | Ensemble transform |
| `multiplySqrt(cv, fset)` | Apply U | Control vector → field (`B = U Uᵀ`) |
| `multiplySqrtAD(fset, cv)` | Apply Uᵀ | Field → control vector |

Control vector size: parametric = set by the central block; ensemble without localization = one scalar per member; ensemble with localization = `ens_size × loc_ctlVecSize()`.

### Variance (diagonal of B)

`BlockChainBase` declares pure-virtual `variance()` and `randomCtlVec()`. NICAS/Diffusion/`IDCentral` report unit variance; `StdDev` (generic and BUMP) multiplies by σ²; `Interpolation` gives an approximate diagonal (`T diag(C)`, not exact); hybrid chains sum weighted component variances (not the parallel-hybrid path); ensemble chains sum over scales (separated strategy only). `OuterBlockChain::applyBackgroundVariance()` propagates innermost-first. Exposed as `ErrorCovariance<MODEL>::variance()`. QUENCH test tool: `quenchTestVariance` (`src/saber/test/Variance.h`), keys `expected per-point variance` and optional `monte carlo: {samples, tolerance}`; tests in `test/testlist/saber_variance.cmake`.

### Validation Tests

Test kinds: Dirac impulse responses (spatial structure of B applied to a delta function), adjoint, inverse, and square-root checks, configurable under any block chain:
```yaml
adjoint test: true          # Verify <y, Ax> = <Aᵀy, x>
adjoint tolerance: 1.0e-10
square-root test: true      # Verify UUᵀ = B
square-root tolerance: 1.0e-10   # default
inverse test: true           # Verify B⁻¹B = I
```

### OOPS Integration

Key files in `src/saber/blocks/`: `BlockChainBase.h` (chain interface + `BlockChainFactory`/`BlockChainMaker`), `{Parametric,Ensemble,Hybrid}BlockChain.h`, `OuterBlockChain.h`, `{Central,Outer}BlockBase.h`, `CentralBlockWrapper.h`, `BlockParametersBase.h`, `instantiateBlockChainFactory.h` (chain-type registration). oops glue in `src/saber/oops/` (`ErrorCovariance.h`, `Utilities.h`).

`ErrorCovariance<MODEL>` (`src/saber/oops/`) inherits `oops::ModelSpaceCovarianceBase<MODEL>` and builds a chain via `BlockChainFactory<MODEL>::create()`. SABER operates on `atlas::FieldSet`, converting `MODEL::Increment` via the model's `toFieldSet()`/`fromFieldSet()`, so it works with any model without knowing model internals.

- **`Localization<MODEL>`**: wraps SABER blocks for ensemble localization
- **`ErrorCovarianceToolbox<MODEL>`**: diagnostics: Dirac impulse responses, covariance profiles vs separation distance, randomization (dx ~ B, ensemble variance)
- **`ProcessPerts<MODEL>`**: runs ensemble perturbations through band filters (block chains), optional `recursive perturbations processing`, multiple output modes

Factories: `CentralBlockFactory`/`CentralBlockMaker<T>`, `OuterBlockFactory`/`OuterBlockMaker<T>`, `BlockChainFactory<MODEL>`/`BlockChainMaker<MODEL,T>`; registration via `instantiateCovarFactory.h`, `instantiateLocalizationFactory.h`.

## QUENCH Testbed (`quench/`)

Pseudo-model (not a block) for testing SABER blocks on any ATLAS grid. Implements minimal OOPS model types (Geometry, State, Increment, VariableChange) so `ErrorCovarianceToolbox` and `ProcessPerts` run without a real model. Executables: `quenchErrorCovarianceToolbox`, `quenchProcessPerts`, `quenchCoupledErrorCovarianceToolbox` (`oops::TraitsCoupled<quench::Traits, quench::Traits>`), `quenchSubCommErrorCovarianceToolbox` (runs on a subset of ranks, leaving the rest idle: exercises parallel hybrid + `CommRedistributionRepository`, IO-server-style layout). Enabled via `ENABLE_QUENCH`.

## Block Directory Reference

### `generic/`: universal utility blocks (C++ only)

| Block | Purpose |
|-------|---------|
| `ID` | Identity (central `IDCentral` + outer `IDOuter`) |
| `StdDev` | Standard deviation scaling; iterative calibration. `read:`/`calibration:` take inputs `profile file`, `atlas file`, `model file`; variance filtering via `filter` (outer-block list, e.g. `BUMP_NICASFilter`), `number of iterations` (default 1), `gaussian approximation`; outputs `output {stddev,variance,filtered variance} {atlas,model} file`. Global multiplier `scale factor`. Per-variable `standard deviations` entries take `stddev` without `read`, or `scale factor` with `read` (also applied in `variance()`) |
| `GeographicalMask` | Splits each active variable into per-mask copies `<var><suffix>`; `multiply` sums them back weighted by each mask's weight field. Weights from `mask variable` + per-mask `relational operator`/`threshold`, or from file (`input weight atlas file`/`input weight model file`; masks `input mask atlas file`/`input mask model file`; output `output weight atlas file`/`output weight model file`). Optional `mask levels`, and `filter` (outer-block list smoothing the weights, e.g. `BUMP_NICASFilter`). `masks:` list under `read:`/`calibration:` |
| `DuplicateVariables` | Duplicates variables onto multiple vertical levels |
| `VertLoc` / `VertLocInterp` | Vertical localization (plain / with interpolation) |
| `OrographicInterp` | Orographic interpolation |
| `ShadowLevels` | Maps variables onto shadow levels (`<var><suffix>`). Required `groups:` list under `read:`/`calibration:`; each group: `variables`, `number of shadow levels` (required), optional `group name`, `suffix` (default `_shadowLevels`), `vertical length-scale`, `component weight` (default 1.0). Block-level `input weight file`/`output weight file`. Weights normalized by √(sum of weights); the GC99 `1/√1.92` factor applies to the weights only, not the length-scale |
| `WriteFields` | Debug output of intermediate fields ("Wrote file" messages go to the info stream, not the test stream) |
| `ResidualFields` | Reads a FieldSet from `input path` (optional `parallel IO`) for filtering; `multiply fset filename` debug output |

### `bump/`: BUMP (Background error on Unstructured Mesh Package), Fortran-heavy

Largest SABER component: ~58 `.fypp` Fortran templates + C++ wrappers (`BUMP.h`, `NICAS.h`, `type_bump.h`). Blocks: `BUMP_NICAS` (Normalized Interpolated Convolution from an Adaptive Subgrid; ensemble-based correlation/localization), `PsiChiToUV`, `VerticalBalance`, `StdDev` (BUMP variant), `NICASFilter`.

Configuration in `BUMPParameters.h`: general, I/O, drivers (correlation/localization/balance/moments/diagnostics), sampling, output. Top-level `verbose` (default true) silences BUMP logging when false. `drivers: write diagnostics in yaml` (default false) emits `<prefix>diag.yaml` with per-group ensemble correlation, localization, and hybrid-coefficient profiles. NICAS file names are split: `fname_nicas_in` (set by `overriding nicas file`, default `<prefix>nicas`) and `fname_nicas_out` (always `<prefix>nicas`). The `nicas` section's `explicit length-scales for sampling` forces sampling support radii from `horizontal length-scale for sampling` / `vertical length-scale for sampling` (requires `explicit length-scales`).

### `bifourier/`: spectral covariance via bidirectional Fourier (requires FFTW or ECTRANS)

- `BifourierCovariance`: main spectral covariance, thin wrapper around `BifourierCovarianceImpl` (shared `read`/`calibration`/`profiles`/`inflation`/`correlation`/`write` params incl. `sub-ensembles size`, `half life`, `cycle index`); `BifourierAromeCovariance` variant. `profiles:` entries (`variable`, `horizontal length-scales`, `vertical length-scale`, `standard-deviation`) define an analytic isotropic covariance, which cannot be written to file
- Balance: `BifourierBalance`, `BifourierAromeBalance`; transforms: `BifourierGridToSpectral`, `BifourierSpectralToGrid`, `BifourierSpectralVorDivToGridWind`; `BifourierID` (spectral identity)
- Outer `BifourierAnalyticalFilter` (waveband filter: `waveband min`/`waveband peak`/`waveband max`, `inverse mode`), `BifourierCovarianceSqrt` (covariance square root as a standalone transform), `BifourierSpectralConverter` (cross-resolution spectral alltoall: `nx`/`ny`/`partitioner`)

The last three back the multiscale tests (`dirac_bifourier_multiscale_*`, `dirac_multiscale_*`, `error_covariance_training_multiscale_*`, `randomization_multiscale_1`). Transform backends: `BifourierTransformFFTW`, `BifourierTransformECTRANS`. `BifourierTransformBase` takes an optional `biperiodization` sub-parameter, so AROME data can be biperiodized internally without a separate `Biperiodization` block. Biperiodization's `inner partitioner` is required only when the outer partitioner is `custom`; otherwise function space and partition are copied from the outer grid.

### `fastlam/`: Fast Limited Area Model correlation (requires FFTW)

`FastLAM` central block; layer types `LayerSpec` (spectral), `LayerHalo`, `LayerRC` (regional covariance). Iterative calibration; randomization via `randomCtlVec`. Multivariate strategies `"univariate"`, `"duplicated"`, `"duplicated and weighted"` (weighted cross-variable correlations: `default off-diagonal weight`, `specific off-diagonal weights`), `"crossed"`. Other keys: `sampling horizontal length-scale`, `sampling vertical length-scale`, `inner grid-point function space from background variable`. Sampling length-scales: `srh` normalizes via the average of `1/minCellSize + 1/maxCellSize`; a positive `srv` is rescaled through the same thickness normalization as `rv`. Vertical convolution/normalization in the layers is gated on `zKernelSize_ > 1`.

### `diffusion/`: diffusion correlation, explicit + implicit vertical (C++ only)

`Diffusion` central block (wraps `DiffusionImpl`, which holds the diffusion math); `DiffusionFilter` wraps it as an `OuterBlockChain`-based filter. Better than NICAS for small length-scales. Direct calibration from ensemble. Unit-variance `variance()`.

The vertical scheme is `vertical: {method: explicit | implicit, iterations: N}` (default explicit; `iterations` is implicit-only, a positive even integer, default 4). `DiffusionImpl::configureDiffusion()` forwards to `oops::Diffusion::setParameters(..., VerticalMethod::Implicit, N)` (implicit is Mirouze–Weaver). The input length scale is the Daley length scale of the output kernel for both schemes; the optional GC-half-width → Daley conversion (1/3.67, `as gaussian: false`) is applied first.

### `spectralb/`: spectral blocks for global models (requires atlas TRANS or ECTRANS)

- `SpectralCovariance` / `SpectralCorrelation` (+ square-root forms `SqrtOfSpectralCovariance` / `SqrtOfSpectralCorrelation`)
- `SpectralToGauss` / `SpectralToSpectral`: spectral → Gaussian grid / spectral resolution change
- `GaussUVToGP`: winds to geostrophic pressure; `HydrostaticPressurem1`: Met Office hydrostatic pressure levels-minus-one
- `SpectralAnalyticalCorrelation` (central, `OuterBlockChain` filter pattern) and `SpectralAnalyticalFilter` (outer) **both register as `spectral analytical filter`**; the central vs outer factory decides which you get

### `mgbf/`: Multigrid Beta Filter (NOAA Fortran library + C++ wrapper)

`MGBF_Covariance` central block (`MGBF_covariance`) wraps the bundled Fortran library (`mgbf_lib/`, builds `mgbflib`). Keys: `mgbf namelist file`, `mgbf sdl and vdl init namelist file`, `debug print`. `ENABLE_MGBF` (default ON) gates library, block, and tests. Only test: `saber_dirac_mgbf_1` (4 MPI, QUENCH toolbox, label `mgbf`).

### `vader/`: VADER and Met Office transform blocks

`VaderBlock` (`vader variable change`) wraps VADER recipes (default cookbook in `DefaultCookbook.h`). The `mo_*` blocks implement Met Office physical conversions: air temperature, dry air density, geopotential↔hydrostatic pressure, hydrostatic balance, moisture control. `DryMoistIncrOp` (`mo_dry_mio`) converts dry-air ↔ moist-air-and-condensed-water mixing ratios (vapor / cloud liquid / cloud ice), with full inverse and direct calibration. `WriteVariances` (`write variances`) accumulates ensemble statistics (variances, vertical and cross-variable covariances) with binning by global horizontal average, per grid point, or overlapping area-weighted latitude bands; outputs NetCDF.

### `gsi/`: GSI (Gridpoint Statistical Interpolation) covariance

`GSIBlockChain` (`covariance type: gsi hybrid covariance`) and the `gsi static covariance` central block wrap the GSI Fortran backend; require `gsibec` ≥ 1.4.4. `regional mode: true` (`GSIParameters.h`) supports regional fv3-jedi and mpas-jedi analyses (2D `lats2`/`lons2` in `gsi_grid_mod.f90` for non-separable grids). Name resolver in `gsi_covariance_mod.f90`: `prsl ↔ air_pressure`, `ts ↔ sst`, `phis ↔ geopotential_at_surface`, `ext1/2/3 ↔ volume_extinction_in_air_due_to_aerosol_particles_lambda{1,2,3}`.

**Temperature gotcha**: SABER does no JEDI-side `tv` → `t` conversion; it marks `tv` as filled and lets gsibec derive sensible temperature from `tv`/`q`. Callers must declare `tsen` as a real `met_guess`/`state_vector` entry in the GSI namelist.

### `interpolation/`: grid interpolation blocks

`Interpolation`, `GaussToCS` (Gaussian→cubed-sphere), `Rescaling`, `VertProj` (vertical projection), via ATLAS interpolation wrappers. SMV variants `GaussToCSWithSMV` (here) and `GaussUVToGPWithSMV` (`spectralb/`), via `SMVInterpWrapper`, use the ATLAS ≥0.46 spherical-mean-value interpolator (gated by `ATLAS_VERSION_46_OR_GREATER`) for better-conditioned Gauss↔cubed-sphere inverses.

`interpolation/GsiGrid.{cc,h}` (`setupGsiMatchingGrid`, `GsiGridKey`/`GsiPartitionerKey`, `computeS2NCheckerboardPartition` for a south-to-north GSI-matching checkerboard) is callable outside saber. Grid `type`: `gaussian`, `latlon`, or `rotated_lonlat` (needs `lat_start`/`lat_end`/`lon_start`/`lon_end`/`north_pole_lat`/`north_pole_lon`; builds a rotated-lonlat `StructuredGrid`), used to wire regional fv3/mpas analyses to gsibec.

### `torchbalance/`: ML balance operator (requires LibTorch)

`TorchBalance` outer block loads pre-trained TorchScript emulators that compute Jacobians between variables (e.g. ∂SST/∂air_temperature). At setup it calls each emulator's `jac_physical(inputs, mask)` on the trajectory; `multiply()` applies `Δoutput += Σ (∂output/∂input_j) × Δinput_j`, `multiplyAD()` the transpose. Optional masking (e.g. land/ice fraction). Generalizes soca's `MLBalance`. Emulators: `TorchBalanceSurfaceEmulator` and `TorchBalanceVerticalEmulator` (full-column inputs, compact vertical-block Jacobian; level counts inferred from Atlas field shapes, so the model needs no level attributes). Training is external; `create_test_emulator.py` shows the required model interface.

```yaml
saber outer blocks:
  - saber block name: TorchBalance
    surface emulators:            # optional
      - name: sea_water_potential_temperature
        path: ./model.ts
        jacobian wrt: [var1, var2]
        jacobian masking: { variable: land_ice_area_fraction, level: 0 }
    vertical emulators: [...]     # optional, same entry keys
```

### `coupled/`: block-diagonal coupled covariance (C++ only)

`CoupledErrorCovariance` implements block-diagonal B for coupled DA on `oops::TraitsCoupled<TRAIT_1, TRAIT_2>`. Each component has its own covariance; an optional **common outer block chain** applies to the combined state (cross-component localization or balance). Params in `CoupledErrorCovarianceParameters`; registration in `instantiateCoupledCovarFactory.h`. Tested via `quenchCoupledErrorCovarianceToolbox` (`coupled_dirac_id`, `test/testlist/saber_coupled.cmake`).

## YAML Configuration Pattern

```yaml
background error:
  covariance model: SABER
  saber central block:
    saber block name: BUMP_NICAS    # Factory lookup name
    calibration:                     # Training parameters
      general: { testing: true }
      io: { data directory: testdata }
      drivers: { compute correlation: true }
    read:                            # Pre-computed parameter I/O
      io: { files prefix: bump }
  saber outer blocks:                # Innermost first
    - saber block name: StdDev
      read:
        atlas file: { filepath: stddev.nc }
    - saber block name: mo_vertical_localization
```

## Block YAML Name Reference

Central blocks (`saber central block: { saber block name: "<name>" }`):

| YAML Name | Class | Directory |
|-----------|-------|-----------|
| `BUMP_NICAS` | NICAS | bump/ |
| `diffusion` | Diffusion | diffusion/ |
| `spectral analytical filter` | SpectralAnalyticalCorrelation | spectralb/ |
| `spectral covariance` | SpectralCovariance | spectralb/ |
| `spectral correlation` | SpectralCorrelation | spectralb/ |
| `BifourierCovariance`, `BifourierAromeCovariance`, `BifourierID` | (same as YAML name) | bifourier/ |
| `FastLAM` | FastLAM | fastlam/ |
| `gsi static covariance` | gsi::StaticCovariance | gsi/ |
| `MGBF_covariance` | MGBF_Covariance | mgbf/ |
| `ID` | IDCentral | generic/ |

Outer blocks (`saber outer blocks: [{ saber block name: "<name>" }]`):

| YAML Name | Class | Directory |
|-----------|-------|-----------|
| `BUMP_StdDev` | StdDev | bump/ |
| `BUMP_VerticalBalance` | VerticalBalance | bump/ |
| `BUMP_PsiChiToUV` | PsiChiToUV | bump/ |
| `BUMP_NICASFilter` | NICASFilter | bump/ |
| `StdDev` | StdDev | generic/ |
| `ID` | IDOuter | generic/ |
| `mo_vertical_localization` | VertLoc | generic/ |
| `mo vertical interpolation for localization` | VertLocInterp | generic/ |
| `ShadowLevels`, `GeographicalMask`, `OrographicInterp` | (same as YAML name) | generic/ |
| `duplicate variables` | DuplicateVariables | generic/ |
| `write fields` | WriteFields | generic/ |
| `residual fields` | ResidualFields | generic/ |
| `interpolation` | Interpolation | interpolation/ |
| `gauss to cubed-sphere-dual` | GaussToCS | interpolation/ |
| `gauss to cubed-sphere-dual with smv-interp` | GaussToCSWithSMV | interpolation/ |
| `simple vertical projection` | VertProj | interpolation/ |
| `diffusion filter` | DiffusionFilter | diffusion/ |
| `spectral to gauss` | SpectralToGauss | spectralb/ |
| `spectral to spectral` | SpectralToSpectral | spectralb/ |
| `spectral analytical filter` | SpectralAnalyticalFilter | spectralb/ |
| `square root of spectral covariance` | SqrtOfSpectralCovariance | spectralb/ |
| `square root of spectral correlation` | SqrtOfSpectralCorrelation | spectralb/ |
| `gauss winds to geostrophic pressure` | GaussUVToGP | spectralb/ |
| `gauss winds to geostrophic pressure with smv-interp` | GaussUVToGPWithSMV | spectralb/ |
| `mo_hydrostatic_pressure_levels_minus_one` | HydrostaticPressurem1 | spectralb/ |
| `vader variable change` | VaderBlock | vader/ |
| `mo_air_temperature` | AirTemperature | vader/ |
| `mo_dry_air_density_from_exnerm1` | DryAirDensityFromExnerm1 | vader/ |
| `mo_hydrostatic_pressure_levels_minus_one_from_geostrophic_pressure` | GpToHpm1 | vader/ |
| `mo_hydrostatic_pressure_to_hydrostatic_exner` | HpToHexner | vader/ |
| `mo_hp_lvlsm1_to_hexner_lvls` | Hpm1ToHexnerExnerm1 | vader/ |
| `mo_hydro_bal2` | HydroBalm1 | vader/ |
| `mo_moistincrop` | MoistIncrOp | vader/ |
| `mo_super_mio` | SuperMoistIncrOp | vader/ |
| `mo_moisture_control` | MoistureControl | vader/ |
| `mo_dry_mio` | DryMoistIncrOp | vader/ |
| `write variances` | WriteVariances | vader/ |
| `BifourierBalance`, `BifourierAromeBalance`, `BifourierSpectralToGrid`, `BifourierGridToSpectral`, `BifourierSpectralVorDivToGridWind`, `Biperiodization`, `BifourierAnalyticalFilter`, `BifourierCovarianceSqrt`, `BifourierSpectralConverter` | (same as YAML name) | bifourier/ |
| `TorchBalance` | TorchBalance | torchbalance/ |
