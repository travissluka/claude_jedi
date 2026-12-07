# Build & Test (per-repo quirks)

> **Covers:** build dependency DAG (find_package + subdir target_link_libraries), per-repo unique CMake flags (ENABLE_*/FV3_FORECAST_MODEL/...), repo-unique optional dependencies (FFTW, ECTRANS, gsibec, GSW, PyTorch, FMS, MOM6, MPAS 8.0, PyIRI, CFFI, CRTM), test-naming conventions (per-repo test prefixes, `vader_recipe_*`, MPI 6 coupling tests), bundle-level quirks (`BRANCH ... UPDATE` force-reset, per-repo rebuild scope), and ctest env-var gotchas (`VALIDATE_PARAMETERS`).

Common build commands, test invocations, and shared dependencies are in `CLAUDE.md`. This file only lists what's *unique* per repo: flags that toggle features, external dependencies beyond the common set, and test naming quirks.

**Shared across all repos** (no need to list per-repo): eckit, fckit, atlas, MPI, NetCDF, Boost, LAPACK, OpenMP. Minimum versions are in each repo's `find_package` calls. Generator-specific rebuild scope: "Per-repo rebuild: scope matters" below. Test via `ctest -R <repo>` or `ctest -L <repo>`.

## Build dependency DAG

The build is a DAG, not a linear chain. Below is the *true* set of inter-repo dependencies as declared in CMake, derived from each repo's top-level `find_package( <repo> ... REQUIRED )` calls plus `target_link_libraries(...)` calls in subdirs that pull in additional repos at link time.

Levels (everything in a level depends only on prior levels; within a level, repos can build in parallel):

```
L0  leaves:           gsw   crtm   mpas   fv3-jedi-lm   oops
L1  core (1 hop):     vader (←oops)        ioda (←oops)
L2  core (2 hops):    saber (←oops,vader)  ufo  (←oops,ioda)
L3  model interfaces: fv3-jedi    (←oops, saber, ufo, vader, fv3-jedi-lm; crtm optional)
                      soca        (←oops, saber, ufo, vader, ioda)
                      mpas-jedi   (←oops, saber, ufo, ioda, mpas)
                      pyiri-jedi  (←oops, ufo, ioda)
L4  cross-model:      coupling    (←oops; +link-time: fv3-jedi, soca, ioda)
```

The L3 model-interface repos are **siblings**: none depends on another. mpas does not depend on fv3-jedi; soca does not depend on mpas-jedi; etc.

| Repo | Direct JEDI deps (find_package REQUIRED) | Notes |
|------|------------------------------------------|-------|
| `gsw` | (none) | leaf (Fortran library) |
| `oops` | (none) | leaf |
| `crtm` | (none) | leaf (external CRTMv3) |
| `mpas` | (none) | leaf (external MPAS-Model) |
| `fv3-jedi-lm` | (none) | leaf; pulls in FMS/MAPL/GEOSgcm at the env level |
| `vader` | oops | optional QUIET: gsw, jedi-model-data |
| `ioda` | oops | optional QUIET: ioda-data |
| `saber` | oops, vader | optional QUIET: FFTW, ECTRANS, gsibec, jedi-model-data |
| `ufo` | oops, ioda | optional QUIET: crtm, rttov, gsw, ropp-ufo, geos-aero, oasim, ufo-data |
| `fv3-jedi` | oops, saber, ufo, vader, fv3-jedi-lm (`fv3jedilm`) | optional QUIET: crtm; also FMS/MAPL via FV3_FORECAST_MODEL |
| `soca` | oops, vader, saber, ioda, ufo | also FMS, GSL-lite, MOM6, Icepack |
| `mpas-jedi` | oops, saber, ioda, ufo, mpas (`MPAS 8.0`) | optional rttov, ropp-ufo |
| `pyiri-jedi` | oops, ioda, ufo | bundled PyIRI submodule |
| `coupling` | oops | also depends on **fv3-jedi, soca, ioda** at link time via `coupling/test_mom6fv3/src/CMakeLists.txt` `target_link_libraries(...)`; these are *not* declared at the top-level find_package |

**Common observations:**

- `coupling` is the only repo whose effective build deps (oops + ioda + fv3-jedi + soca) exceed its declared top-level find_package deps. The extra deps live in a subdir's `target_link_libraries`, so a parallel build that doesn't have fv3-jedi+soca built first will fail at coupling's link step but pass earlier configure/find_package checks.
- `crtm` is optional everywhere (`find_package(crtm QUIET)` in `ufo` and `fv3-jedi`); repos disable CRTM-dependent code paths/tests when it is absent.
- `mpas` (the MPAS-Model) is only required by `mpas-jedi`. `bundle/CMakeLists.txt` pins it to a tag or commit.
- `fv3-jedi-lm` is only required by `fv3-jedi`.

A valid parallel build order is the level list above, top to bottom.

**To re-derive the DAG** (do this whenever a repo's CMakeLists changes):

```bash
for r in oops vader saber ioda ufo fv3-jedi-lm fv3-jedi soca mpas-jedi pyiri-jedi coupling; do
  echo "=== $r ==="
  grep -E 'find_package\([[:space:]]*(oops|vader|saber|ioda|ufo|crtm|gsw|fv3jedilm|fv3-jedi|soca|MPAS|fv3jedi)[[:space:]]' bundle/$r/CMakeLists.txt
done
```

For `coupling`, also check `bundle/coupling/test_mom6fv3/src/CMakeLists.txt` for subdir-level link-time deps.

Refresh this section as part of `/update-repos`.

## Build flags

| Repo | Unique CMake flags |
|------|---------------------|
| **oops** | `ENABLE_LORENZ95_MODEL` (ON), `ENABLE_QG_MODEL` (ON), `ENABLE_MKL` (ON), `ENABLE_GPTL` (OFF) |
| **ioda** | `BUILD_PYTHON_BINDINGS` (ON if pybind11 found), `ENABLE_IODA_DOC` (OFF), `OPENMP` (ON), `DEPRECATED_READER_POOLS` (ecbuild feature, OFF; `-DIODA_ENABLE_DEPRECATED_READER_POOLS=ON` builds the legacy SinglePool / NonoverlappingPool / PrepInputFiles readers and `ioda-buildInputFileSet.x`, and enables the tests in `test/deprecated_reader_pools.cmake`). Requires CMake ≥3.23 (uses `file(COPY_FILE)` / `file(CREATE_LINK)`). |
| **ufo** | `ENABLE_UFO_DOC` (OFF), `ROPP_ARO` (OFF; adds `-Dropp_aro` for airborne RO in BndROPP2D), `ROPP_PRO` (OFF; builds the polarimetric `GnssroDiffPhaseROPP2D` operator, as stubs with no tests if ropp-ufo is absent). `ROPP_ARO` needs ropp-ufo. |
| **saber** | `ENABLE_BUMP` (ON), `ENABLE_MGBF` (ON), `ENABLE_QUENCH` (ON, pseudo-model testbed), `ENABLE_MKL` (ON), `OPENMP` (ON). Conditional blocks: Bifourier/FastLAM require FFTW; Bifourier can alternatively use ECTRANS+transi; GSI requires gsibec; SpectralB requires atlas TRANS or ECTRANS. `ENABLE_TORCH` (OFF) + `VENV_DIR` create one shared python/torch venv. `ATLAS_VERSION_46_OR_GREATER` gates SMV-interp blocks. |
| **fv3-jedi** | `FV3_FORECAST_MODEL` (GEOS \| UFS \| FV3CORE), `FV3_PRECISION` (DOUBLE default \| SINGLE) |
| **mpas-jedi** | Requires MPAS 8.0 `core_atmosphere` component |

## Repo-unique dependencies

| Repo | Unique / optional deps |
|------|-------------------------|
| **oops** | Eigen3, optional GPTL |
| **ioda** | optional pybind11 (Python bindings), HDF5, ODB, BUFR backends |
| **ufo** | optional crtm, rttov, gsw, ropp-ufo, geos-aero, oasim, bufr / bufr_query |
| **saber** | vader, atlas ≥0.43.0, optional FFTW, ECTRANS, ip, gsibec 1.4.4, PyTorch/LibTorch (for TorchBalance) |
| **vader** | optional GSW (enables ocean recipes) |
| **fv3-jedi** | fv3-jedi-lm ≥1.8.0, FMS 2023.04, optional crtm/gsibec 1.4.4/GEOS GCM/UFS |
| **soca** | FMS 2023.3.0 (R4, R8) for `fms_init`/`fms_end`, mpp domain decomposition, and `mpp_broadcast`/`mpp_gather`/`mpp_scatter`; file I/O is in-tree direct-netCDF (`src/soca/IO/soca_io_mod.F90`), not FMS. GSL-lite, MOM6 (`external/mom6`), Icepack (`external/icepack`), optional PyTorch (for MLBalance) |
| **mpas-jedi** | MPAS 8.0, optional RTTOV 12.1.0, ROPP-UFO |
| **pyiri-jedi** | Python 3.5+, CFFI, PyIRI submodule |
| **coupling** | fv3-jedi, soca, saber, ioda, ufo, crtm; optional oasim |

## Test naming and structure quirks

| Repo | Notes |
|------|-------|
| **oops** | Toy-model tests in `l95/test/`, `qg/test/`, `coupled/test/`; L95 is the primary DA testbed. Name prefixes and tier labels for all repos: `testing-patterns.md` § Tier System and Labels. |
| **saber** | Test dirs: `test/testinput/`, `test/testref/`, `test/fctest/` (Fortran unit tests). Categories: DIRAC (impulse response), randomization, calibration/training, diagnostics, format conversion. **Configure wipes `build/saber/test/testdata/`** (`test/CMakeLists.txt` `file(REMOVE_RECURSE testdata)`), and many tests read files earlier tests write there (calibration outputs, ensemble members), so any `ninja` that re-runs CMake invalidates a previous saber run: rerun the whole suite serially in test-number order before rerunning or regenerating individual tests. |
| **vader** | Two test groups: `recipe_*.yaml` and `vader_*.yaml`. Pattern: recipe test → NL + adjoint dot-product + planning. |
| **fv3-jedi** | **Never run its ctests with `-j`**: concurrent runs misbehave. Some tests consume others' outputs (e.g. `fv3jedi_diffusionparameters` feeds `fv3jedi_dirac_gfs_diffusion` and `fv3jedi_process_perts_diffusion`), so run them serially in test-number order, and prefer `-R` subsets over the full suite. |
| **soca** | Grid sizes 36×17×25 and 72×35×25 in `test/Data/`. Per-test workdirs: `testing-patterns.md` § SOCA test directory pattern. |
| **coupling** | All `test_mom6fv3` tests use `MPI 6`. Test data symlinked from soca and fv3-jedi. |

## Bundle quirks

### `BRANCH develop UPDATE` force-resets feature branches on every cmake

`bundle/CMakeLists.txt` calls `ecbuild_bundle` with `BRANCH develop UPDATE` for most subrepos. The `UPDATE` keyword makes cmake actively checkout+fast-forward that branch on every reconfigure. If you're working on a feature branch in a subrepo, *any* cmake run will silently switch the subrepo back to `develop`. Uncommitted work in the working tree is preserved, but future commits land on the wrong branch.

Before running cmake while on a feature branch, comment out the `BRANCH develop UPDATE` clause for that subrepo:

```cmake
ecbuild_bundle( PROJECT <name> GIT "..." ) #BRANCH develop UPDATE )
```

Close the paren before `BRANCH`, then `#` out the trailing tokens. Restore the clause before bundle-level merges (otherwise downstream users won't auto-pull develop): comment while actively developing, uncomment before release.

`jedi-docs` is not managed by `ecbuild_bundle`, so it is never auto-switched.

### Per-repo rebuild: scope matters

The generator is make or ninja depending on how cmake was configured (`grep CMAKE_GENERATOR build/CMakeCache.txt`). Per-repo scope differs:

- **Make:** `cd build/<repo> && make -j` rebuilds the library, all tests, and all executables in that repo's subgraph. `make -j <repo>` from the top-level `build/` rebuilds **only the library**.
- **Ninja:** there are no per-repo Makefiles (single top-level `build/build.ninja`). From `build/`, `ninja <repo>` rebuilds **only the library**, the same "lib only" scope as top-level `make <repo>`. To rebuild a repo's tests/executables too, name those targets or run a full `ninja`.

The "lib only" forms leave test binaries and executables (e.g. `soca_letkf.x`) with old timestamps: they silently link against the previous object files for any templates instantiated in the executable's translation units, so your log lines, new methods, or behavioral changes won't appear when you re-run.

Whenever a code change matters at runtime (added an `oops::Log::info()`, changed a virtual, added a template specialization), make sure tests/executables are rebuilt: under Make use the `cd build/<repo> && make` form; under Ninja build the test/executable targets (or run a full `ninja`).

**Worse than missing log lines:** if the change altered a class's **data members** (size/layout), a stale test exe is an ODR violation: its inlined ctors/dtors use the old member offsets against the freshly-built library's new layout. Symptom: the test computes plausible-looking (but UB) numbers, then SIGSEGV/SIGABRTs in the destructor at teardown (e.g. `munmap_chunk(): invalid pointer` freeing a "member" past the end of the object). If a test crashes only at exit after a header change, suspect a stale exe and run a full rebuild before debugging the code.

## ctest env-var gotchas

### `VALIDATE_PARAMETERS` mechanism and CI

`VALIDATE_PARAMETERS` turns on JSON-schema validation of every `oops::Parameters` deserialization (`validateAndDeserialize()`), surfacing unknown keys, missing required keys, and type mismatches that are otherwise tolerated. It is read once in `LibOOPS::initialise()` (`oops/util/LibOOPS.cc`, any nonzero value enables it) and consulted in `Parameters::validate()` (`oops/util/parameters/Parameters.cc`); unset (the default), `validate()` is a no-op and only deserialization runs. Validation also needs oops built with the nlohmann JSON schema validator (`OOPS_HAVE_NLOHMANN_JSON_SCHEMA_VALIDATOR`).

- **UKMO CI** runs all tests with `VALIDATE_PARAMETERS=1`.
- **JCSDA CI** does not set it globally; only `oops_util_parameters` (`oops/src/CMakeLists.txt`) and `ufo_parameters` (`ufo/test/CMakeLists.txt`) set it via `ENVIRONMENT VALIDATE_PARAMETERS=1`.

A test green on JCSDA CI but red on UKMO CI with a parameter error (unknown key, missing required, wrong type) is usually this asymmetry. Reproduce with:

```bash
VALIDATE_PARAMETERS=1 ctest --output-on-failure -R <pat>
```

### `VALIDATE_PARAMETERS` bleeds into model-interface tests

YAML schema validation is maintained only for the core repos (`oops`, `ioda`, `saber`, `ufo`). Model-interface repos (`fv3-jedi`, `soca`, `mpas-jedi`, `pyiri-jedi`, `coupling`) do not keep validator-clean schemas (e.g. `oops::LocalEnsembleDA` injects the patch `center`/`radius` into any obs space that declares a `distribution:` block, so an explicit `RoundRobin` is rejected with "additional properties are not allowed").

`oops` and `ufo` set `VALIDATE_PARAMETERS=1` per-test (above); the model-interface repos don't clear it. If your shell exports `VALIDATE_PARAMETERS=1` (common when working in oops/ufo), it inherits into ctest and breaks model-interface tests with false-positive validation failures.

For any ctest invocation that touches model-interface tests (full bundle ctests, or runs in fv3-jedi/soca/mpas-jedi/pyiri-jedi/coupling), wrap with:

```bash
env -u VALIDATE_PARAMETERS ctest --output-on-failure -R <pat>
```

A "YAML validation failed" / "additional properties are not allowed" exception in a model-interface test is almost always inherited `VALIDATE_PARAMETERS=1`, not a real regression.

## Squash-merge consequences for branch-ancestry checks

JCSDA-internal repos almost always squash-merge PRs. The squashed commit on `develop` has a different SHA than the feature-branch tip, so `git merge-base --is-ancestor <branch> develop` will say "no" even for branches that have been merged. To detect whether a feature branch has actually merged, query GitHub: `gh pr list --repo JCSDA-internal/<repo> --head <branch> --state merged`.
