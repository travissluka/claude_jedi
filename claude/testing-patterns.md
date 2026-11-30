# Testing Patterns in JEDI

> **Covers:** ecbuild_add_test, MPI/OMP parameter combinations, SABER tier system (TIER 1/2), reference output comparison (testref/testoutput), adjoint/dot-product tests, dirac impulse-response tests, randomization tests, ctest regex patterns, test_depends chaining, adding a new test.

How tests are structured, registered, and run across JEDI repos.

## ecbuild_add_test Macro

All tests are registered via `ecbuild_add_test()`:

```cmake
ecbuild_add_test( TARGET  test_name
                  MPI     4
                  OMP     2
                  COMMAND executable
                  ARGS    testinput/config.yaml
                  DEPENDS executable_target
                  TEST_DEPENDS prerequisite_test
                  LABELS  tier2 )
```

| Parameter | Purpose |
|-----------|---------|
| `TARGET` | Test name (used with `ctest -R`) |
| `COMMAND` | Executable to run |
| `SOURCES` | Source files to compile (alternative to COMMAND) |
| `ARGS` | Arguments passed to executable (usually YAML config path) |
| `MPI` | Number of MPI processes |
| `OMP` | Number of OpenMP threads |
| `DEPENDS` | Build targets that must be built first |
| `TEST_DEPENDS` | Tests that must pass before this one runs |
| `LIBS` | Libraries to link against (when using SOURCES) |
| `LABELS` | Test labels for filtering |
| `WORKING_DIRECTORY` | Where to run the test |
| `ENVIRONMENT` | Environment variables (key=value) |

## Test Executable Pattern

Tests use the oops `Run` harness. A typical test executable:

```cpp
#include "oops/runs/Run.h"
#include "oops/runs/ConvertState.h"
#include "fv3jedi/Utilities/Traits.h"

int main(int argc, char ** argv) {
  oops::Run run(argc, argv);
  oops::ConvertState<fv3jedi::Traits> app;
  return run.execute(app);
}
```

`Run` handles MPI init, YAML config loading, and test environment setup. The application reads config from `TestEnvironment::config()`.

## oops Test Fixtures

Interface tests (Geometry, State, Increment, etc.) use a singleton fixture pattern:

```cpp
// oops/src/test/interface/Geometry.h
template <typename MODEL> class Geometry : public oops::Test {
  void register_tests() const override {
    std::vector<eckit::testing::Test>& ts = eckit::testing::specification();
    ts.emplace_back(CASE("interface/Geometry/testConstructor") {
      testConstructor<MODEL>();
    });
    ts.emplace_back(CASE("interface/Geometry/testAtlasInterface") {
      testAtlasInterface<MODEL>();
    });
  }
};
```

Model repos register these by creating an executable that instantiates the test with their Traits:

```cpp
oops::Test & testGeometry = oops::Geometry<soca::Traits>::instance();
```

## Reference Output Comparison

Tests compare the test channel of stdout against a reference file:

```yaml
test:
  reference filename: testoutput/3dvar.test
  float relative tolerance: 1.0e-6   # default
  float absolute tolerance: 0.0      # default
  integer tolerance: 0               # default (exact)
  test output filename: testoutput/3dvar.test.out   # optional
```

`util::TestReference` (`oops/src/oops/util/TestReference.cc`) parses numbers from both outputs and compares floats with relative/absolute tolerance and integers with `integer tolerance`. Regenerating references is covered in "Adding a New Test" below.

## Test Data Management

Test data repos (ioda-data, ufo-data, fv3-jedi-data, etc.) are registered in `bundle/CMakeLists.txt`:

```cmake
ecbuild_bundle( PROJECT ioda-data GIT "https://github.com/..." BRANCH develop )
```

With `ENABLE_IODA_DATA` / `ENABLE_UFO_DATA` OFF, the repos fall back to release tarballs (`test-data-release/`) or `$IODA_TESTFILES` / `$UFO_TESTFILES`. Test working directories reach the data through symlinks (`testinput_tier_1`).

### SOCA test directory pattern

SOCA wraps `ecbuild_add_test` in `soca_add_test()` which:
1. Creates `test_workdir/<name>/` per test
2. Symlinks `data_static/`, `data_generated/`, `testinput/`, `testref/`
3. Prevents parallel test output conflicts
4. Names the test `test_soca_<name>`

## Tier System and Labels

Tier is expressed with CTest labels, not test names or env vars:

| Tier | Marker | When it runs |
|------|--------|--------------|
| 1 (default) | no label | Every CI run; fast baseline |
| 2 | `LABELS tier2` | Nightly / extended: slow tests, coding norms, extra-detail checks |

```bash
ctest -L tier2              # tier2 only
ctest -LE tier2             # exclude tier2 (tier1 only)
```

Repos that tag tests `tier2`: oops (l95/qg/coupled), ufo, saber, fv3-jedi, mpas-jedi. ioda, vader, soca, pyiri-jedi, and coupling have no `tier2` tests; every test there runs in the default tier. Coding-norms/lint tests are `tier2` where the label is used.

Other labels:

| Label | Purpose |
|-------|---------|
| `ci_oneapi_disable` | Skip on the Intel oneAPI CI runner (fv3-jedi, mpas-jedi) |
| `ci_flake_disable` | Known-flaky tests skipped in CI (fv3-jedi) |
| `ufo_data_validate` | UFO data-validation-only tests |
| `<repo>` | Every repo sets `CMAKE_DIRECTORY_LABELS`, so `ctest -L soca` selects one repo |

### Test name prefixes

| Repo | Prefix |
|------|--------|
| oops | `oops_`, `l95_`, `qg_` |
| ioda | `ioda_` |
| ufo | `ufo_` |
| saber | `saber_` |
| vader | `vader_` |
| fv3-jedi | `fv3jedi_` |
| mpas-jedi | `mpasjedi_` |
| soca | `test_soca_` (plus `soca_coding_norms`) |
| pyiri-jedi | `test_pyirijedi_` (a few `pyirijedi_`) |
| coupling | `test_coupled_` (plus `coupling_coding_norms`) |

### SABER: component-gated `.cmake` include files

SABER registers tests via `saber_add_test(...)` (wrapper around `ecbuild_add_test`) in per-component files under `test/testlist/`, which `test/CMakeLists.txt` `include()`s conditionally on `SABER_TEST_<COMPONENT>` flags (auto-set from feature detection, overridable via env vars):

- `saber_base.cmake`, `saber_coupled.cmake`, `saber_variance.cmake`: always included (dirac, diffusion, interpolation, rescaling core tests)
- `saber_bump.cmake`: `SABER_TEST_BUMP`
- `saber_mgbf.cmake`: `SABER_TEST_MGBF` (from `ENABLE_MGBF`)
- `saber_spectralb.cmake`, `saber_spectralb-vader.cmake`: `SABER_TEST_SPECTRALB`
- `saber_bifourier.cmake`, `saber_bifourier-ectrans.cmake`: `SABER_TEST_BIFOURIER` (+ ECTRANS detection)
- `saber_fastlam.cmake`, `saber_fastlam-fftw.cmake`, `saber_fastlam-regional_interpolation.cmake`: `SABER_TEST_FASTLAM`
- `saber_gsi-geos.cmake`, `saber_gsi-gfs.cmake`: `SABER_TEST_GSI_GEOS` / `SABER_TEST_GSI_GFS`
- `saber_vader.cmake`, `saber_vader_with_trans.cmake`: `SABER_TEST_VADER`
- `saber_torchbalance.cmake`: `SABER_TEST_TORCHBALANCE`

Each test is generated for several MPI/OMP combinations (1/1, 2/1, 4/1, 1/2); the OMP-2 variants and tutorial tests get `LABELS tier2`.

## Runtime environment variables affecting tests

These modify what a running test does (they are not selectors), so results depend on the tester's shell.

| Variable | Effect | Default |
|----------|--------|---------|
| `VALIDATE_PARAMETERS` | JSON-schema validation of every `oops::Parameters` deserialization: surfaces unknown keys, missing required keys, type mismatches that are otherwise tolerated | unset (off). UKMO CI sets it globally; JCSDA CI does not. Only `oops_util_parameters` and `ufo_parameters` set it, via `ENVIRONMENT VALIDATE_PARAMETERS=1`. |
| `OOPS_DEBUG` / `OOPS_TRACE` | Verbose/trace logging in `LibOOPS` | unset |

A test green on JCSDA CI but red on UKMO CI with a parameter error is usually `VALIDATE_PARAMETERS`; reproduce with `VALIDATE_PARAMETERS=1 ctest -R <pattern> --output-on-failure`. The reverse problem (an exported value breaking model-interface tests) is in `build-and-test.md` § ctest env-var gotchas. Mechanism: `parameters-system.md` § JSON schema validation.

## Adjoint Tests (Dot-Product Test)

The standard TL/AD verification pattern:

```
1. Generate random dx (forward perturbation)
2. Run TL: dy = M · dx
3. Generate random dy' (adjoint input)
4. Run AD: dx' = Mᵀ · dy'
5. Verify: <dy, dy'> ≈ <dx, dx'>  (within tolerance)
```

Implementation in `oops/src/test/interface/LinearModel.h`:
```cpp
const double dot1 = dot_product(dx_initial, dx_adjoint);
const double dot2 = dot_product(dx_forward, dy_adjoint);
EXPECT(oops::is_close(dot1, dot2, tolerance));
```

Related linear model tests:
- `testLinearModelZeroLength`: identity for zero duration
- `testLinearModelZeroPert`: zero in → zero out
- `testLinearModelLinearity`: TL scales linearly with input
- `testLinearApproximation`: TL approximates NL for small perturbations

## Adding a New Test

### Step 1: Create YAML config

Place in `<repo>/test/testinput/<name>.yaml`:
```yaml
geometry:
  # ... grid config
background:
  # ... input file
test:
  reference filename: testoutput/<name>.test
```

### Step 2: Register in CMakeLists.txt

```cmake
ecbuild_add_test( TARGET  <repo>_<name>
                  MPI     4
                  COMMAND <executable>
                  ARGS    testinput/<name>.yaml
                  DEPENDS <executable>
                  TEST_DEPENDS <prerequisite> )
```

### Step 3: Generate reference output

Run `ctest -R <repo>_<name> -VV` (or set `test output filename`), copy the test-channel output into `testoutput/<name>.test`, keep only the relevant numerical lines, and commit it.

### Step 4: Add to file lists

```cmake
list(APPEND test_input testinput/<name>.yaml)
list(APPEND test_output testoutput/<name>.test)
```

## Test Directory Layout

```
<repo>/test/
├── CMakeLists.txt        # Test definitions
├── testinput/            # YAML configs
├── testoutput/           # Reference outputs (*.test)
├── testref/              # Alternative reference location
├── executables/          # Test source files (*.cc)
└── Data/                 # Static test data (grids, restarts)
```
