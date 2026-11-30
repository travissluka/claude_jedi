# IODA (JEDI Interface for Observation Data Access)

> Last updated against commit `5fcd3779` (2026-11-30). Run `cd bundle/ioda && git log --oneline 5fcd3779..HEAD` to see what changed since.
>
> **Covers:** ObsSpace, ObsVector, ObsDataVector, Distribution (RoundRobin/Halo/Inefficient), ObsIterator, DistributionUtils (dot_product, missing-value handling), ioda_engines two-layer design, ObsGroup, ObsStore, HDF5/in-memory/ODB/BUFR backends, OSDF containers, `observations:`/`observers:` YAML shape, ObsSpace Fortran and Python bindings.

## Overview

C++14 library providing unified observation data storage with multiple backends, MPI-parallel I/O, and ObsSpace interfaces for Fortran and Python. The ObsSpace Fortran bindings are always built (no `IODA_BUILD_*_FORTRAN` options); the ioda-engines layer has no C or Fortran API. The C-interop helpers `cxx_string` and `ioda_c_utils` live in `src/core/`. Source at `bundle/ioda/`.

Build/test quirks in `claude/build-and-test.md`. `make -j ioda ioda_engines` to build both layers.

## Code Style

- **C++**: Google style via clang-format, 100 char line limit, 2-space indent. `clang-format -i <file>`
- **Lint**: cpplint (100 char limit). Run via `ioda_coding_norms` CTest target.
- **Python**: pycodestyle, 120 char line limit. `pycodestyle <file.py>`
- **Exceptions**: there is no `ioda::Exception` or `ioda_Here()`; throw `eckit::Exception` subclasses with `Here()` from `eckit/exception/Exceptions.h`.
- **Includes**: include what you use; headers do not transitively pull in much (e.g. `ObsSpaceAssociated` has its own header, and `ObsSpace.h`/`ObsVector.h` use forward declarations).

## Architecture

### Two-layer library design

**`ioda_engines`** (`src/engines/`): low-level storage abstraction.
- `ioda::Group`: hierarchical container (analogous to HDF5 groups)
- `ioda::Variable`: typed multi-dimensional data arrays with attributes
- `ioda::Attribute`: metadata attached to Groups or Variables
- `ioda::ObsGroup`: observation-specific Group subclass with dimension management

Storage backends (engines, under `src/engines/ioda/{include,src}/ioda/Engines/`):
- **HH**: HDF5 backend (parallel HDF5 preferred)
- **ObsStore**: in-memory backend
- **ODC**: ODB (ODB API/ODC) backend; requires `odc` package
- **Bufr**: BUFR backend; requires `bufr_query`
- **Script**: Python-script reader (factory key `script`)
- **GenList / GenRandom**: in-memory obs generators for tests

Reader/Writer factory pattern: `ReaderBase`/`WriterBase` with `ReaderFactory`/`WriterFactory` for engine selection at runtime. `missing file action` (`"error"` default, or `"warn"`) lives on `ReaderParametersBase`, so every reader backend honors it, including the OSDF reader path (`reader/ObsReader.cpp`, `reader/load/loadObsFrom{Netcdf,Odb}.cpp`, which raise `eckit::ReadError`).

**`ioda`** (`src/`): higher-level JEDI/oops interface.
- `ioda::ObsSpace`: main class; derives from `util::Printable` only and provides `windowStart()`/`windowEnd()`, `getSeed()`, and `redistribute(config)` itself. Manages the full lifecycle of obs data in a DA run (read on construction, optional write on destruction). `begin()`/`end()` return `ioda::ObsIterator`. Supports continuous/cycling DA via `updateObsSpace(cdaConfig)`: shifts the time window forward, appends a new obs directory, and drops obs outside the shifted window via `reduce()`. Attached `ObsSpaceAssociated` consumers (`ObsVector`, `ObsDataVector<T>`) stay in sync through `attach()` plus the `reduce()`/`append()`/`syncAppend()` virtuals. `removeGroups(groups)` drops every variable in the named groups (e.g. ones written by `ObsVector::save`), freeing memory and excluding them from `save()`. `containerName()` reports the backing container (`FrameRows` / `FrameCols` / ObsGroup).
- `ioda::ObsIterator`: forward iterator over obs locations; dereferences to `eckit::geometry::Point3(lon, lat, z)`. `z` is `0` unless the obs space's `iterator vertical coordinate` YAML key names a `MetaData/<var>`, which enables 3D (vertical) localization for the sequential EnKF/EAKF solver via `GeometryIterator`. `ObsSpace::verticalCoordinate()` returns the configured name as `boost::optional<std::string>`. Aliased as `IodaTrait::GeometryIterator`. Copy-constructible but **not** copy-assignable (`operator=` deleted because of a reference member): rebind by copy-construction.
- `ioda::ObsVector`: observation vector for DA algorithms
- `ioda::ObsDataVector<T>`: templated obs data container
- `ioda::Distribution` (`src/distribution/`): MPI distribution strategies; see [Obs distributions](#obs-distributions).
- `src/ioPool/` (reader/writer pool factories) and `src/obsIoPool/ObsIoPool`: parallel I/O pool management; decouples MPI ranks from I/O tasks
- `src/containers/`: OSDF containers (see below)
- `src/reader/`: obs reading pipeline: load, filter, distribute
- `src/writer/`: obs writing pipeline: collect, save

### Obs distributions

`ioda::Distribution` subclasses (`src/distribution/`) assign each obs **record** (all locations sharing an `obsgrouping` key, else one location) to MPI ranks. Selected by `obs space.distribution.name` (`DistributionFactory`, registered with `DistributionMaker`); default `RoundRobin`.

| Factory key | Class | Assignment | Overlap | Use |
|---|---|---|---|---|
| `RoundRobin` | `RoundRobin` | `record % nranks == rank` | No | Default |
| `Halo` | `Halo` | every rank whose `center` lies within `radius` + `halo size` (m) of the record's first location | Yes | Local ensemble DA (`LocalEnsembleDA` injects the patch `center`/`radius`) |
| `Atlas` | `AtlasDistribution` | rank owning the Atlas mesh partition containing the record's first location (`grid:` sub-config) | No | Match an Atlas model decomposition |
| `InefficientDistribution` | `InefficientDistribution` | every rank holds every obs | Full | Testing, small problems |
| `Identity` | `IdentityDistribution` | whatever the parallel reader produced | No | Parallel input readers |
| `SelectedRanks` | `SelectedRanks` | only the listed `ranks:` receive data | No | Restrict obs to a subset of ranks |

- **Obs grouping:** whether `obsgrouping` applies is the `DistributionParametersBase::applyObsGrouping()` virtual (default `true`); Halo returns `false` (each location is its own record) unless `enable obs grouping for halo: true`.
- **Patch ownership:** `patchObs(std::vector<bool> &)` marks the obs a rank exclusively owns (for Halo, set in `computePatchLocs()` once all records are assigned). Accumulators, `dot_product`, and `nobs()` reductions count only patch obs, so overlapping distributions do not double-count.
- **Redistribution:** `ObsSpace::redistribute(config)` re-decomposes an existing obs space using a `redistribution:` sub-config.

### Data Layout and Group Conventions

Variables in ObsGroup are organized by a `DataLayoutPolicy`. The default layout stores variables as `Group/varname` (e.g., `ObsValue/brightnessTemperature`). The ODB layout (`Layout_ObsGroup_ODB`) maps ODB column names to IODA variable paths.

Standard groups in an ObsSpace:

| Group | Purpose |
|-------|---------|
| `ObsValue` | Original observed values |
| `MetaData` | Location metadata (latitude, longitude, datetime, station_id, etc.) |
| `ObsError` | Original observation error estimates |
| `HofX` | Model-simulated observation values H(x) |
| `EffectiveError` | Observation errors after QC adjustments (filters may inflate) |
| `EffectiveQC` | QC flags (0 = pass, non-zero = rejection reason) |
| `DerivedObsValue` | Values computed by variable transforms (can overshadow ObsValue) |
| `DerivedMetaData` | Metadata computed during processing |
| `GsiEffectiveQC` | GSI-compatible QC flags (optional) |
| `PreQC` | Pre-existing QC flags from data provider |

Missing value conventions: `util::missingValue<T>()`: `9.969209968e+36` for float, `2147483647` for int32.

Second dimensions: `ObsDimensionId` (`core/ObsDimInfo.h`) has `Nlocs`, `Channel`, and `Layer`. In the ObsGroup path `ObsSpace::loadVar` treats a variable's second dimension as Channel or Layer (Channel wins), and `fillChanNumToIndexMap()` synthesizes a 1-based index map for Layer so YAML `layers: 1-N` selects retrieval levels. OSDF handles arbitrary slice dimensions (below).

### Backend Details

**HDF5 (HH)**: Default file I/O backend. Supports parallel HDF5 for multi-rank writes. Files use `.nc4` or `.nc` extensions with HDF5 format underneath. The H5File reader (and the OSDF reader) accepts **multiple input files** via `obsfiles`; observations from all files are appended along Location. `Read{H5,Odb,Bufr}FileParameters::getFileName()` falls back to `obsfiles[0]` when `obsfile` is empty, so CDA / `updateObsSpace` workflows work against multi-file input.

**BUFR**: Reads BUFR files using `bufr_query`. Requires a **mapping file** (YAML) that defines how BUFR descriptors map to IODA variables/groups. Mapping files live alongside test data.

**ODB (ODC)**: Reads ODB-2 files via `odc`. Uses a **varno system** (variable number codes) to identify observation types; the ODB layout policy maps column names to IODA group/variable paths. On write, missing values are emitted as ODB `Null`: HDF5 fill, IODA missing-value constants, NaN, and (for dateTimes) ODB `missingInt64` are all recognized as missing. Non-finite floats are written as missing and logged as warnings.

**ObsStore**: In-memory backend; no file I/O. Used as an intermediate buffer in the reader pipeline.

**Script**: A Python script implements `create_obs_group()` returning an `ioda.ObsGroup`. Useful for wrapping custom readers or generating synthetic observations.
```yaml
obs space:
  obsdatain:
    engine:
      type: script
      script file: "make_obs.py"
      args:
        varname: "airTemperature"
```

### I/O Pool Modes

Reader pool factory keys: `SinglePool`, `SinglePoolAllTasks`, `PrepInputFiles`, `NonoverlappingPool`; writer pool: `SinglePool`.
- **SinglePool**: a subset of ranks handle I/O, others send/receive data via MPI
- **SinglePoolAllTasks**: like SinglePool but all ranks participate in the I/O pool
- **PrepInputFiles**: preprocessing mode that splits large input files for parallel reads
- **NonoverlappingPool**: I/O ranks each own a disjoint file/rank range. Gotcha: `NonoverlappingReaderPool` must all-reduce `globalNlocs_` *before* `ioReadGroup` (it drives Location chunk sizing in `readerCreateVariable`), while `sourceNlocs_` stays per-rank until after; getting the order wrong hangs nc4 file close on `obsdataout`.

`ObsIoPool::poolSize()` is valid on *all* ranks (`commPool().size()` is misleading off-pool).

### OSDF containers

OSDF (Observation Space Data Format, `namespace osdf`, `src/containers/`) is the default ObsSpace container (`use data frame container` defaults to `true`); ObsGroup is the alternative.

**Frames.** `IFrame` is the interface; `FrameCols` (column-oriented) and `FrameRows` (row-oriented) implement it. Each column carries `osdf::ColumnMetadatum` (name, type, permission, units via `getUnit()`/`setUnit()`, or `IFrame::getColumnUnits(name)`). `IFrame::sliceFrame()` returns a filtered copy (`std::unique_ptr<IFrame>`) by typed comparison on a named column; `IFrame::append()` concatenates frames. `containers/FrameUtils.h` provides missing-value-aware `coerce<T,S>` / `withCoercionType` type coercion for `getColumn`/`setColumn`.

**Slice dimensions.** `FrameMetadata` supports arbitrary named second dimensions (`"Channel"`, `"Level"`, `"nfactors"`, ...) via `setDimNums`/`getDimNums`/`hasDim`/`getDimNames`, plus per-dimension coordinate values via `setDimCoords`/`hasDimCoords`/`getDimCoords`. `varSliceDimName(var)` gives the first non-Location dim (`""` for 1D); `getMultiSliceVars()` lists all 2D vars. A 2D variable `X` is stored as columns `X_<n>`, one per slice value. ObsSpace counterparts: `sliceSelect`, `createSliceSelections`, `splitSliceSuffix`.

**Column naming (single source of truth, `core/IodaUtils.h`).** `osdfVarColumnNames(metadata, fullVarName)` returns the column names (never empty); `osdfVarColumns(frame, metadata, fullVarName)` returns the actual columns (empty means absent); `osdfSliceColumnName(name, idx)` builds a name with separator `osdfSliceSuffixSep` (`'_'`). `ObsSpace::has()`, `dtype()`, and `groupToUse()` all go through the private `osdfColumnsFor(group, name)`, as do `OsdfFrameFacade::hasVariable`/`variableType`/`removeVariable`. Gotchas:
- `has("MetaData/latitude_1")` is `false` (no base-name fallback on a numeric suffix), while `dtype()`/`get_db`/`splitSliceSuffix` strip the suffix.
- `saveVar` throws `eckit::UserError` when a 1D `X_1` would overwrite a slice of an existing 2D `X`; netCDF inputs whose names collide with another variable's slice columns are rejected on read.
- `groupToUse()` deliberately avoids `has()` (which reports everything present on an empty ObsSpace); for channelled vars it tests the first slice column when deciding whether to fall back `DerivedObsValue` to `ObsValue` / `DerivedMetaData` to `MetaData`.
- Channel-only variables (`dimNames == {"Channel"}`) are broadcast across rows on write and read from the first row; select them via a `dim_list` override.
- `put_db` with an empty data vector is a no-op.

**ContainerFacade.** Abstraction over both containers, implemented by `Engines::ObsGroupFacade` and `OsdfFrameFacade` (`src/OsdfFrameFacade.{hpp,cpp}`, used for read and write). Pure virtuals include `numberOfLocations()`, `numberOfChannels()`, `channelNumbers()`, `variableUnits(name)`. `ObsGroupFacade` takes an `Engines::FacadeMode` (`ReaderMode`/`WriterMode`; WriterMode populates from existing contents); `OsdfFrameFacade` takes an `allowNonEmptyFrame` flag. `numberOfChannels()` returns `0` (not `1`) for a channel-less container, so multipliers must use `hasChannelAxis ? numberOfChannels() : 1`; adding a channel-axis variable to a channel-less container throws. `OsdfFrameFacade::setTypedIodaVariableValues(..., sliceDimName)` maps non-finite floats to the IODA missing value.

**Schema consistency.** `core/OsdfSchemaCheck.h`: `osdfCheckSchemaAcrossRanks(frame, comm, context)` is a collective, hash-first check that all ranks have the same column names, order, and types; throws on all ranks on mismatch. Runs in `distributeObs`, the ObsSpace constructor, `save()`, and `updateObsSpace`; public wrapper `ObsSpace::checkSchemaConsistency(context)`.

**Reader.** Loaders under `reader/load/`: netCDF, ODB, and the `GenList`/`GenRandom` generator engines (`loadObsFromGenerators`, `storeGenDataInFrame`, sharing `Engines::GeneratedObsData` with the ObsGroup path). `loadOsdfFromOdb` takes a `util::TimeWindow` and passes its start to the ODC reader for datetime clamping; window filtering happens after load. When obs grouping is on and the distribution is non-overlapping, `distributeObs` calls `makeRecordsContiguous()` (`reader/distribute/osdfDistributeUtils`), a stable sort of each rank's locations by record number.

**Writer** (`src/writer/`). `collectObs()` (`collect/collectObs.hpp`) gathers obs onto I/O pool ranks (each record's locations onto a single rank, in original order, via `obsGroupVarList`); `obsWrite()` (`ObsWriter.hpp`) runs the output pipeline; `saveObs()` (`save/saveObs.cpp`) dispatches on engine:
- `H5File` → `saveOsdfToNetcdf()`: writes NetCDF directly via netcdf-cxx4 (not the HH engine), sets `_FillValue`/`units`, chunks Location at `min(10000, nlocs)` (`locationChunkMax`). An empty ObsSpace still produces a file with a size-0 Location dimension, which reads back as an empty ObsSpace.
- `ODB` → `saveOsdfToOdb()` (`save/saveObsToOdb.cpp`): builds an ODB-layout `OsdfFrameFacade` and calls `Engines::ODC::createFile(params, ContainerFacade&)`.
- `write multiple files: true`: one file per pool rank (`_NNNN` suffix). `false`: netCDF writes one shared file *without* parallel HDF5 (rank 0 creates the schema sized to the pool-wide total, then ranks write their slabs in order under a token handshake); ODB has rank 0 binary-concatenate per-rank files.
- `commTime` with more than one rank: each time rank writes its own output, with a time-rank `_NNNN` suffix appended after any pool suffix (`uniquifyFileName`).
- `saveObs()` logs `"<obs space>: save database to <file> (io pool size: N)"`.

**Non-destructive save.** `ObsSpace::save(bool preserveDistribution=false)` flows to `obsWrite(..., preserveInputs)`. When `true`, the writer leaves the caller's `Distribution`, `ObsSourceStats`, and source frame intact and writes from separate copies (extra memory for the duplicate frame). Use it when the ObsSpace must stay usable after `save()`, e.g. mid-cycle diagnostics.

**`extendObsSpace` on OSDF.** `IFrame` has no row-resize API, so the OSDF path builds a companion frame holding the extended rows and `append()`s it; fill logic is the shared `fillCompanionLocations()` template used by both backends.

## Tools

- `tools/ioda_compare_obs.py`: row-order-independent comparator for OSDF vs. ObsGroup output. Canonically sorts rows, normalizes `NC_CHAR`/`NC_UBYTE` booleans without widening integers, treats coordinate-variable and attribute diffs as non-fatal unless `--strict`, accepts `--tolerance`, handles `_0000`-suffixed multi-file sets; `--dump` writes both sorted tables as text. Self-test ctest: `ioda_compare_obs_selftest` (no test data).
- `tools/ioda_compare_odb.py`: ODB counterpart; matches rows by identity columns first. Self-test: `ioda_compare_odb_selftest.py`.
- `tools/ioda_check_container_pins.py` (ctest `ioda_check_container_pins`): fails if any test obs space relies on the `use data frame container` default (see Test Data).

## Test Data

Tests require the `ioda-data` repo checked out alongside the bundle, or test data downloaded from a tarball. In the bundle build, test data is at:
```
<build>/ioda/test/Data/testinput_tier_1/
```

The `IODA_TESTFILES` environment variable can point to a local test data directory to avoid downloading.

**Container pinning**: every test obs space must state its container, either in YAML (per space `use data frame container`, or file-wide `obs data container`) or via `IODA_TEST_CONTAINER` on the ctest registration, which is how one container-agnostic YAML is registered once per container. A YAML that names a container must not also be registered with `IODA_TEST_CONTAINER` (the YAML wins and collapses the pair). Enforced by `ioda_check_container_pins`.

`ioda_osdf_var_columns` (`test/mains/containers/TestOsdfVarColumns.cc`) covers the OSDF column-naming rule for 1D, channelled, and absent variables.

### YAML Configuration

The `observations:` node is a **mapping**, not a bare sequence: per-obs-space specs live under a required `observers:` list, and keys directly under `observations:` are section-wide defaults inherited by every obs space. The only such default is `obs data container: OSDF|ObsGroup`, which sets each space's `use data frame container` unless that space overrides it. A missing `observers` key throws `eckit::UserError` from `oops::ObsSpaces`.

```yaml
observations:
  obs data container: OSDF        # section-wide default; per-space setting wins
  observers:
    - obs operator: { ... }
      obs space:
        name: Aircraft
        # ... (see below)
```

The obs-space block itself:

```yaml
obs space:
  name: Aircraft
  obsdatain:
    engine:
      type: H5File       # or ODB, BUFR, script
      obsfile: aircraft.nc4
      # obsfiles: [file1.nc4, file2.nc4]  # multiple input files (appended along Location)
      # missing file action: warn          # or "error" (default); valid for any reader type
  obsdataout:
    engine:
      type: H5File
      obsfile: aircraft_out.nc4
    # empty obs space action: "skip output"  # or "create output" (default)
  simulated variables: [airTemperature, windEastward]
  observed variables: [airTemperature, windEastward]
  # iterator vertical coordinate: pressure   # optional: enables 3D obs-iterator localization
  obsgrouping:                    # Optional: group obs into records
    group variables: [stationIdentification]
    sort variable: pressure       # Sort within groups
    sort order: descending
```

### Fortran API

Key Fortran interfaces (used by UFO and model repos):
- `obsspace_get_db(obsspace, group, varname, data)`: read data from a group/variable
- `obsspace_put_db(obsspace, group, varname, data)`: write data to a group/variable
- `obsspace_get_nlocs(obsspace)`: number of locations
- `obsspace_get_gnlocs(obsspace)`: global number of locations

## Cross-Repo Role

IODA provides the data side of the `OBS` template parameter via `ufo::ObsTraits`:
- `ioda::ObsSpace`: observation data container
- `ioda::ObsVector`: observation value vectors used by oops cost functions
- `ioda::ObsDataVector<T>`: templated data containers used by UFO filters

UFO depends on IODA for all observation data access. Model repos never call IODA directly; they interact through oops/UFO.

## Key Dependencies

- **HDF5** (parallel): primary file format
- **eckit / fckit**: ECMWF toolkit (config, MPI, logging)
- **oops**: JEDI algorithmic framework (`Parameters`, `util::DateTime`/`TimeWindow`, etc.)
- **Eigen3 / gsl-lite / Boost**: math and utility headers
- **udunits**: unit conversion
- **odc** (optional): ODB file support
- **bufr_query** (optional): BUFR file support
- **pybind11** (optional): Python bindings; modules (`pyioda`, `pyiodautils`) install under `lib/pythonX.Y/site-packages/`
