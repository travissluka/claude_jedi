# Variable Naming and Units

> Last updated 2026-11-30. Based on the same repo commits as the individual `claude/*.md` files.
>
> **Covers:** JEDI model/GeoVaL variable-name convention (CF-style long snake_case names), height and level suffixes (`_at_surface`, `_at_surface_adjacent_layer`, `_at_2m`, `_at_10m`, `_levels`, `_at_interface`), `wrt_moist_air` / `wrt_dry_air`, obs-side camelCase names and IODA groups, `ufo::VariableNameMap` (`observation alias file`, `variable maps`), `ufo_variables_mod.F90` `var_*` constants, ioda `validation/ObsSpace.yaml`, units conventions (SI, RH as ratio, kg/kg, m-3), `model units coeff`, `mpas io scaling factor`, rename checklist across ufo/vader/model interfaces/saber/coupling/data repos/jedi-docs, near-surface wind worked example.

Two naming worlds meet at the GeoVaLs boundary: **model/GeoVaL names** (long snake_case, CF/ESM-inspired) and **observation names** (IODA camelCase inside groups). No repo holds a single machine-checked dictionary of model names; the de facto registries are listed below. oops itself carries no variable-name or unit knowledge (`oops::Variable` is a name plus `VariableMetaData` such as vertical stagger).

## Model / GeoVaL names

Long, descriptive, lower snake_case, built from a CF-style quantity name plus qualifiers:

| Pattern | Meaning | Examples |
|---|---|---|
| plain quantity | 3D field on model mid-levels | `air_temperature`, `eastward_wind`, `air_pressure`, `relative_humidity` |
| `_wrt_moist_air` / `_wrt_dry_air` | mixing-ratio denominator: total moist-air mass (specific humidity) vs dry-air mass | `water_vapor_mixing_ratio_wrt_moist_air`, `water_vapor_mixing_ratio_wrt_dry_air` |
| `_wrt_moist_air_and_condensed_water` | denominator includes hydrometeors | `cloud_liquid_water_mixing_ratio_wrt_moist_air_and_condensed_water` |
| `_at_surface` | value at the lower boundary (a 2D field, not a model level) | `air_pressure_at_surface`, `skin_temperature_at_surface`, `geopotential_at_surface` |
| `_at_surface_adjacent_layer` | the lowest model layer (a 2D slice of a 3D field) | `eastward_wind_at_surface_adjacent_layer` |
| `_at_2m` / `_at_10m` | diagnosed screen-level / anemometer-level quantity | `air_temperature_at_2m`, `water_vapor_mixing_ratio_wrt_moist_air_at_2m`, `wind_speed_at_10m` |
| `_levels` | interfaces (nlev+1) | `air_pressure_levels`, `geopotential_height_levels` |
| `_levels_minus_one` | interfaces excluding one end (nlev) | `air_pressure_levels_minus_one` |
| `_at_interface` | interface values (vader recipes) | `air_temperature_at_interface`, `ln_air_pressure_at_interface` |
| `_where_sea` / `_where_land` / ... | value conditioned on surface type | `skin_temperature_at_surface_where_sea` |
| `_in_air`, `_in_atmosphere_layer` | species and layer-integrated quantities | `mole_fraction_of_ozone_in_air`, `mass_content_of_cloud_ice_in_atmosphere_layer` |
| `_to_direction` vs `_from_direction` | direction the wind blows toward vs comes from | `wind_to_direction_at_10m` (CRTM convention) |
| `ratio_of_A_to_B` | dimensionless ratio of two named quantities | `ratio_of_wind_at_10m_to_wind_at_surface_adjacent_layer` |

Ocean names follow the same CF style (`sea_water_potential_temperature`, `sea_water_salinity`, `sea_surface_temperature`, `eastward_sea_water_velocity`); ionosphere names too (`electron_density`, `ion_temperature`).

Exceptions exist and must be matched verbatim: short legacy names (`qrain`, `qt` in vader's `DefaultCookbook.h`; `cloud_liquid_water`, `cloud_liquid_ice`, `rain_water`, `graupel` in ufo), camelCase model names in some fv3-jedi YAMLs (`soilMoistureVolumetric`, `totalSnowDepth`), and fv3-jedi's `soil14` long-name typo (see `fv3-jedi.md`).

### Where the model-side names are defined

- **ufo** `src/ufo/ufo_variables_mod.F90`: the `var_*` Fortran constants (`var_ts = "air_temperature"`, `var_q`, `var_ps`, `var_prsi`, `var_sfc_u10`, `var_sfc_wspeed`, `var_sfc_fact10`, `var_rh` ...). Fortran operators request GeoVaLs through these; mpas-jedi `use ufo_vars_mod` and dispatches on the same constants in `Model2GeoVars`. C++ operators and ObsFunctions use string literals (`Variable("GeoVaLs/wind_speed_at_10m")`).
- **vader** recipe `.cc` files: `product()` and the `Ingredients` list are string literals; `src/vader/DefaultCookbook.h` maps product names to recipe names.
- **fv3-jedi** `src/fv3jedi/FieldMetadata/FieldsMetadataDefault.h`: `md.longName` for every field (plus units, levels, kind). Long names are bound to file variable names per run by the `field io names:` YAML block (read in `IO/StructuredGrid/IOStructuredGrid.cc` and `IO/FV3Restart/fv3jedi_io_fms2_mod.f90`), e.g. `eastward_wind_at_surface_adjacent_layer: u_srf`.
- **mpas-jedi** `test/testinput/namelists/geovars.yaml` (`field name`, `mpas template field`, `mpas identity field`, `mpas io name`, `mpas io scaling factor`) and `keptvars.yaml`; loaded via `template fields file` / `kept fields file` in `src/mpasjedi/Geometry/GeometryParameters.h`.
- **soca** `test/Data/fields_metadata.yml` (`name`, `name surface`, `io name`, ...), loaded from the geometry key `fields metadata`; parsed in `src/soca/Fields/soca_fields_metadata_mod.F90` and `FieldsMetadata.{h,cc}`.
- **pyiri-jedi** `src/pyiri-jedi/Model/GeometryPyiri.h`: `geovals_io_varname_map` bimap (`electron_density` <-> `dene`, `ion_density` <-> `deni`, `electron_temperature` <-> `te`, ...).

### Choosing a new model name

- Search the registries above first (`ufo_variables_mod.F90`, `FieldsMetadataDefault.h`, `geovars.yaml`, `fields_metadata.yml`, vader `DefaultCookbook.h`); reuse an existing name whenever the quantity matches.
- Build from the CF standard name of the quantity, then append qualifiers in the order quantity, denominator (`_wrt_...`), location (`_at_2m`, `_at_surface`, `_at_surface_adjacent_layer`), condition (`_where_sea`).
- Keep the unit out of the name; a non-standard-unit input gets a suffixed name (`_percentage`) plus a conversion recipe, not a second canonical name.
- The name must be identical in every model interface that provides it and in the ufo code that requests it; GetValues matches GeoVaLs by exact string.

## Observation names

IODA variables are camelCase, placed in groups. Filters and ObsFunctions address any source as `<Group>/<name>`, including `GeoVaLs/<model name>`.

| Group | Holds |
|---|---|
| `ObsValue` | observed value as ingested |
| `MetaData` | location, time, station and instrument descriptors (`latitude`, `stationElevation`) |
| `ObsError` | upstream observation error (standard deviation) |
| `DerivedObsValue` | values written by ufo variable transforms |
| `HofX`, `ObsBias` | operator output and bias correction |
| `EffectiveError`, `EffectiveQC`, `EffectiveObsValue` | ufo's final error, QC flag, and adjusted value |
| `GeoVaLs` (ufo only) | model values at obs locations, by model name |

- Height qualifiers on the obs side are camelCase with a capital `M`: `windEastwardAt10M`, `windSpeedAt10M`, `airTemperatureAt2M`, `specificHumidityAt2M`.
- Registry and enforcement: ioda `share/ioda/yaml/validation/ObsSpace.yaml` lists every known group and variable with allowed aliases, dimensions and `units` attribute; `ioda-validate.x <yaml> <file>` (`src/mains/validator/`) checks a file against it. The human-facing tables live in jedi-docs `docs/inside/conventions/` (`objects_and_layouts.md` for group meanings and unit rules; `tbls.md` links the conventions spreadsheet).
- ODB ingest maps ODB columns to IODA names in ioda `share/ioda/yaml/odb_*_name_map.yaml` (e.g. `odb_default_name_map.yaml` has `windEastwardAt10M`).

### Obs-to-GeoVaL name mapping (ufo)

Operators that simulate a variable by reading the "same" GeoVaL (Identity, VertInterp, ...) convert the obs name to a model name through `ufo::VariableNameMap` (`src/ufo/utils/VariableNameMap.{h,cc}`):

1. Hard-wired defaults in the constructor: `airTemperature` -> `air_temperature`, `windEastward` -> `eastward_wind`, `specificHumidity` -> `water_vapor_mixing_ratio_wrt_moist_air`, `stationPressure`/`surfacePressure` -> `air_pressure_at_surface`, `waterTemperature` -> `ocean_temperature`, `salinity` -> `sea_water_salinity`, `airTemperatureAt2M` -> `air_temperature_at_2m`, ...
2. `observation alias file:` YAML (`variable maps: [{name, alias}]`), e.g. ufo `resources/namemap/test_name_map.yaml`, overrides defaults.
3. Inline `variable maps:` on the operator or filter overrides both.

Both keys exist on `ObsOperatorParametersBase.h` and `filters/FilterParametersBase.h`. Unmapped names pass through unchanged, so an obs variable whose name already equals a GeoVaL name needs no entry.

## Units

- **SI everywhere** unless a field convention says otherwise (jedi-docs `objects_and_layouts.md`, "Attributes and Units"). IODA files carry a `units` attribute on every variable; `ObsSpace.yaml` pins it (`airTemperature` `K`, `specificHumidity` `kg kg-1`, `relativeHumidity` `1`).
- **Relative humidity is a ratio (0-1)**, never percent: ufo `var_rh` is documented `dimensionless (0 <= RH <= 1)`, vader's `relative_humidity*` products are fractions. Percent sources are converted at the boundary: vader `RelativeHumidityAt2m_A` (`relative_humidity_at_2m_percentage` -> `relative_humidity_at_2m`), mpas-jedi `mpas io scaling factor: 0.01` on `relative_humidity` and `vegetation_area_fraction`. Obs-side RH units are declared explicitly with `observation relative humidity units: percentage | fraction` (`Cal_Humidity`, `ModelHeightAdjustedRelativeHumidity`, `MetOfficeRelativeHumidityCorrection`, `ObsFunctionVisibilityDiagnostic`, `ConventionalProfileProcessing`).
- **Mixing ratios and mass fractions are kg/kg**; ufo marks `var_q`, `var_mixr`, `var_sfc_q2m` as kg/kg. The unit string differs by registry: ioda `kg kg-1`, fv3-jedi `FieldsMetadataDefault.h` `kgkg-1`; fv3-jedi uses `1` or `none` for dimensionless fields.
- **Number densities are m-3**: pyiri-jedi converts `dene`/`deni` from the file's `units` attribute (`m-3` or `cm-3`) to m-3 on read (see `pyiri-jedi.md`).
- **Model-to-operator scale factors** live in operator YAML, not in the name:
  - `model units coeff` (default 1.0) multiplies tracer/aerosol GeoVaLs before use: on CRTM `obs options` (`ObsRadianceCRTMParameters.h`; `ufo_crtm_utils_mod.F90` applies `conf%unit_coef` to aerosol concentrations), on `AodLUTs` (`ObsAodLUTs.h`), and on `ColumnRetrieval` (`ObsColumnRetrievalParameters.h`, applied in NL and TL/AD). Test values: `1e-6 # ppmv to 1/1` (`tropomi_co.yaml`, `mopitt_co.yaml`), `1.e-9` (`aod_luts.yaml`), `1e9` (`extcoeffprof_crtm.yaml`).
  - `model extinction units coeff` on `AodExt` (`ObsAodExtParameters.h`).
  - mpas-jedi `mpas io scaling factor` converts MPAS file units to the generic-name units at I/O.

## Where a variable rename must land

Find every occurrence first (repeat per repo, always against `origin/develop`):

```bash
for r in ufo vader fv3-jedi mpas-jedi soca pyiri-jedi coupling saber ioda jedi-docs; do
  git -C bundle/$r grep -n -w '<old_name>' origin/develop
done
```

`-w` matters: names nest (`eastward_wind` is a prefix of `eastward_wind_at_10m`), so a plain substring search over-matches and a careless `sed` corrupts longer names.


Grep every repo for the old string on `origin/develop`; names are bare string literals, so the compiler will not find stragglers. Checklist:

**ufo**
- `src/ufo/ufo_variables_mod.F90` (`var_*` constant), plus every C++ literal `Variable("GeoVaLs/<name>")` and `oops::Variable{"<name>"}` in `src/ufo/operators/`, `filters/obsfunctions/`, `variabletransforms/`.
- `VariableNameMap.cc` defaults and `resources/namemap/*.yaml` (`bayesian_name_map.yaml`, `test_name_map.yaml`), `test/testinput/unit_tests/utils/variable_name_map.yaml`.
- Operator parameter docstrings (e.g. `SurfaceWindGeoVars` in `ObsRadianceCRTMParameters.h`).
- `test/testinput/**.yaml` (GeoVaL lists, `geovals to scale hofx by:`, `hofx scaling field:`), `test/testref/`.

**ufo-data** (`testinput_tier_1/`, LFS NetCDF): GeoVaL files store variables under their model names, so the files must be regenerated or renamed (`ncrename`) in step.

**vader**
- Recipe `src/vader/recipes/<Recipe>_X.cc`: `product()`, `Ingredients`, field lookups (`afieldset.field("<name>")`), and the recipe class/file name when it encodes the variable.
- `src/vader/DefaultCookbook.h` key; `test/testinput/recipe_*.yaml`, `recipe_inline_*.yaml`, `vader_*.yaml`; ctest names in `test/CMakeLists.txt`.
- YAML-supplied cookbooks (`cookbook:` key, `src/vader/vader.h` `configCookbookKey`) in downstream repos.

**fv3-jedi**: `FieldsMetadataDefault.h` long name; `VariableChange/Model2GeoVaLs/fv3jedi_vc_model2geovals_mod.f90` and `LinearVariableChange/Model2GeoVaLs/fv3jedi_lvc_model2geovals_mod.f90`; GEOS model wrapper `Model/geos/fv3jedi_geos_mod.F90`; FMS I/O special cases (`fv3jedi_io_fms2_mod.f90`); `field io names:` blocks in `test/testinput/*.yaml`; `test/testoutput/`.

**mpas-jedi**: `test/testinput/namelists/geovars.yaml` / `keptvars.yaml`; `src/mpasjedi/VariableChange/Model2GeoVars/mpasjedi_vc_model2geovars_mod.F90` and `LinearVariableChange/Model2GeoVars/mpasjedi_lvc_model2geovars_mod.F90` (inherits ufo `var_*` constants, but `xm%get('<name>')` literals are local); `test/testinput/*.yaml`; `test/testoutput/`.

**soca**: `test/Data/fields_metadata.yml` (`name` / `name surface`); `src/soca/VariableChange/Model2GeoVaLs/`; `test/testinput/`, `test/testref/`.

**pyiri-jedi**: `GeometryPyiri.h` (`geovals_io_varname_map`, variable sets), interpolator special cases (`InterpolatorTracegrid*Pyiri.cc`), `test/testinput/`, `test/testref/`.

**coupling**: `test_mom6fv3/testinput/` (fv3 `field io names:` blocks in `coupledmodel.yaml`, `forecast_*.yaml`; soca-side `fields_metadata_coupled.yml`) and `test_mom6fv3/testref/`.

**saber**: block variable lists are YAML (`test/testinput/`, `test/testref/`), but some blocks hard-code names: `src/saber/gsi/covariance/gsi_covariance_mod.f90`, `src/saber/bump/type_gsi.fypp`, `src/saber/interpolation/VectorFieldMetadata.cc` (u/v pairing incl. `eastward_wind_at_10m`), `src/saber/bifourier/BifourierArome*.cc`.

**ioda** (obs names only): `share/ioda/yaml/validation/ObsSpace.yaml`, `odb_*_name_map.yaml`; data in `ioda-data`.

**Model data repos** (`fv3-jedi-data`, `mpas-jedi-data`, `jedi-model-data`): usually unaffected (files use native io names), but check any file that stores long names directly.

**jedi-docs**: `docs/inside/jedi-components/ufo/` (`obsops.rst`, `qcfilters/obsfunctions/*.rst`, `variabletransforms/transforms/*.rst`), `docs/inside/jedi-components/vader/VariableChanges/recipes/*.rst`, saber block pages (`docs/inside/jedi-components/saber/blocks/*.rst`), and the conventions spreadsheet for obs names.

## Worked example: near-surface wind

| Name | Meaning | Units |
|---|---|---|
| `eastward_wind_at_10m`, `northward_wind_at_10m` | 10 m wind components | m s-1 |
| `wind_speed_at_10m`, `wind_to_direction_at_10m` | 10 m speed; direction blown toward (degrees) | m s-1, degree |
| `eastward_wind_at_surface_adjacent_layer`, `northward_wind_at_surface_adjacent_layer` | wind in the lowest model layer | m s-1 |
| `ratio_of_wind_at_10m_to_wind_at_surface_adjacent_layer` | 10 m wind speed over lowest-layer wind speed | 1 (fv3-jedi `none`) |

Where each piece lives:

- **ufo constants** (`ufo_variables_mod.F90`): `var_sfc_u10`, `var_sfc_v10`, `var_sfc_wspeed`, `var_sfc_wdir`, `var_sfc_fact10`.
- **ufo consumers**: CRTM requests `var_sfc_wspeed` + `var_sfc_wdir` or, with `SurfaceWindGeoVars: uv`, `var_sfc_u10` + `var_sfc_v10` (`ufo_radiancecrtm_mod.F90`); RTTOV and the RTTOV 1D-Var check use `var_sfc_u10`/`var_sfc_v10`; `ObsErrorFactorSituDependMW` and OASIM read `wind_speed_at_10m`; `Cal_SurfaceWindScalingHeight.cc` / `Cal_SurfaceWindScalingPressure.cc` request `GeoVaLs/ratio_of_wind_at_10m_to_wind_at_surface_adjacent_layer`; the `Product` operator test scales H(x) by it (`test/testinput/unit_tests/operators/product.yaml`, `geovals to scale hofx by:`).
- **Obs side**: `windEastwardAt10M`, `windNorthwardAt10M`, `windSpeedAt10M`, `windDirectionAt10M` in ioda `ObsSpace.yaml`.
- **vader** (`src/vader/recipes/`): `RatioOfWind10mToSurfaceAdjacent_A` (ingredients `{eastward,northward}_wind_at_10m`, `{eastward,northward}_wind`); `EastwardWindAt10m_A`/`_B`, `NorthwardWindAt10m_A`/`_B` (ratio times lowest-level wind; `_B` holds the TL/AD), both registered in `DefaultCookbook.h`; `WindSpeedAt10m_{A,B,C}`, `WindToDirectionAt10m_A`; `*AtSurfaceAdjacentLayer_A` recipes. "Lowest level" respects `levels_are_top_down`.
- **fv3-jedi**: `FieldsMetadataDefault.h` defines all of the above; GEOS supplies `u10m`/`v10m` as the 10 m components, GFS supplies `u_srf`/`v_srf` (`fv_srf_wnd.res`) as the surface-adjacent-layer components and `f10m` as the ratio via `field io names:`. `fv3jedi_vc_model2geovals_mod.f90` builds the 10 m components as ratio times lowest-layer wind when the ratio is present, otherwise reads the model 10 m components, then derives speed, direction and (if absent) the ratio from them.
- **mpas-jedi**: `geovars.yaml` maps `u10`/`v10` to the 10 m components; `mpasjedi_vc_model2geovars_mod.F90` derives `var_sfc_wspeed` and `var_sfc_fact10` (10 m speed over level-1 `eastward_wind`/`northward_wind` speed).
- **soca / coupling**: `wind_speed_at_10m` entry in `test/Data/fields_metadata.yml` and `coupling/test_mom6fv3/testinput/fields_metadata_coupled.yml`; coupled fv3 configs bind `u_srf`/`v_srf`.
- **saber**: `VectorFieldMetadata.cc` tags `{eastward,northward}_wind_at_10m` as components of the atlas vector field `wind_at_10m` for interpolation.
