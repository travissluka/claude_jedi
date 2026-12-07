# Factory Pattern in JEDI

> **Covers:** Factory<T> base template (`oops/util/Factory.h`), Maker<T> registration idiom, static-initialization registration, `instantiate*Factory.h` headers, variadic-arg maker signatures, chained factory registration across repos, adding a new factory entry, debugging "not in factory" errors.

All JEDI repos use a consistent factory pattern for runtime component selection from YAML configuration. Components are registered by string name and instantiated based on a YAML key (usually `name:`).

## Core Mechanism

Two-class design: **Factory** (registry + dispatch) and **Maker** (instantiation). Most factories are hand-written per base class (`ModelFactory`/`ModelMaker` in `oops/base/ModelBase.h`, `CovarianceFactory`/`CovarMaker`, `FilterFactory`/`FilterMaker`, ...), all following this shape:

```cpp
template <typename MODEL>
class ModelFactory {
  static std::map<std::string, ModelFactory<MODEL>*> & getMakers() {
    static std::map<std::string, ModelFactory<MODEL>*> makers_;  // function-local singleton
    return makers_;
  }
 protected:
  explicit ModelFactory(const std::string & name) : name_(name) { getMakers()[name] = this; }
 public:
  virtual ~ModelFactory() { getMakers().erase(name_); }  // a destroyed maker unregisters its name
  static ModelBase<MODEL> * create(const Geometry_ &, const eckit::Configuration & config);
  // create(): reads config.getString("name"), looks it up, calls make(); throws if absent
  virtual ModelBase<MODEL> * make(const Geometry_ &, const eckit::Configuration &) = 0;
 private:
  std::string name_;
};

template <class MODEL, class T>
class ModelMaker : public ModelFactory<MODEL> {
  ModelBase<MODEL> * make(const Geometry_ & geom, const eckit::Configuration & config) override {
    return new T(geom, config);
  }
 public:
  explicit ModelMaker(const std::string & name) : ModelFactory<MODEL>(name) {}
};
```

### Generic `util::Factory`

`oops/util/Factory.h` provides a reusable variadic version, `util::Factory<BaseClass, MakerArgs...>` with `FactoryMaker<BaseClass, Derived, MakerArgs...>` (aliased as `Factory::Maker<Derived>`). It aborts on duplicate registration and on unknown names. Used for newer factories (e.g. `oops/base/NormBase.h`):

```cpp
using StateFactory = util::Factory<State, const Geometry &, const Variables &>;
static StateFactory::Maker<MyDerivedState> maker_("my-derived");
std::unique_ptr<State> s(StateFactory::create("my-derived", geom, vars));
```

## Registration

A single static Maker object registers a type. The Maker constructor calls the Factory constructor, which inserts `this` into the static map under the given key. Example from `oops/generic/instantiateModelFactory.h`:

```cpp
static ModelMaker<MODEL, IdentityModel<MODEL>> makerIdentityModel_("Identity");
```

Model repos with several models keep a second, repo-internal factory behind one oops-level entry: `instantiateModelFactory` calls `MODEL::registerModels()`, in which each model repo registers its own `ModelMaker<MODEL, interface::Model<MODEL, IMPL>>` makers (fv3-jedi's `Traits.cc` registers `interface::Model<Traits, ModelWrapper>` under `FV3LM`, `GEOS`, `PSEUDO`, `UFS`), and fv3-jedi's `ModelWrapper` then dispatches through `fv3jedi::ModelFactory` (`static ModelMaker<ModelFV3LM> makerfv3jedilm_("FV3LM");` in `ModelFV3LM.cc`).

## YAML Dispatch

```yaml
model:
  name: FV3LM    # looked up in factory map
  tstep: PT1H
```

`ModelFactory::create(geom, config)` reads `"FV3LM"`, finds the Maker, calls `make()`, which constructs the concrete class.

## Parameters-Based Factories

Many factories (UFO obs operators and filters, SABER blocks) use strongly-typed Parameters instead of raw Configuration. The Maker casts to the concrete `T::Parameters_` and exposes `makeParameters()`:

```cpp
template <class T>
class ObsOperatorMaker : public ObsOperatorFactory {
  typedef typename T::Parameters_ Parameters_;
  ObsOperatorBase * make(const ioda::ObsSpace & odb,
                         const ObsOperatorParametersBase & params) override {
    return new T(odb, dynamic_cast<const Parameters_&>(params));
  }
  std::unique_ptr<ObsOperatorParametersBase> makeParameters() const override {
    return std::make_unique<Parameters_>();
  }
};
```

The factory's static `createParameters(name)` creates the right Parameters subclass, enabling polymorphic deserialization (see `parameters-system.md`, Factory Integration).

## instantiate\*Factory Pattern

**Problem**: C++ static initialization order is undefined across translation units, and static Makers in a library `.cc` may never be linked in.

**Solution**: `instantiate*Factory<MODEL>()` functions hold function-local `static` Makers, created exactly once at a well-defined time when the function is called:

```cpp
// oops/src/oops/base/instantiateCovarFactory.h
template <typename MODEL> void instantiateCovarFactory() {
  static CovarMaker<MODEL, EnsembleCovariance<MODEL>> makerEnsemble_("ensemble");
  static CovarMaker<MODEL, HybridCovariance<MODEL>>   makerHybrid_("hybrid");
  static CovarMaker<MODEL, ErrorCovariance<MODEL>>    makerModel_(MODEL::nameCovar());
}
```

Each instantiation is per MODEL type: `instantiateCovarFactory<fv3jedi::Traits>()` and `instantiateCovarFactory<soca::Traits>()` populate separate factory maps, so names never collide between models.

### Factory Chaining

Libraries chain registrations downward:

```cpp
// saber/src/saber/oops/instantiateCovarFactory.h
template <typename MODEL> void instantiateCovarFactory() {
  oops::instantiateCovarFactory<MODEL>();
  static oops::CovarMaker<MODEL, ErrorCovariance<MODEL>> makerSABER_("SABER");
  instantiateLocalizationFactory<MODEL>();
  instantiateBlockChainFactory<MODEL>();
}
```

### Executable Registration

Every model executable triggers the chains for the repos it uses before building the application, so model mains are ~10 lines (`fv3-jedi/src/mains/fv3jediVar.cc`):

```cpp
oops::Run run(argc, argv);
saber::instantiateCovarFactory<fv3jedi::Traits>();  // oops ensemble/hybrid/model covariances + SABER
ufo::instantiateObsFilterFactory();                 // UFO QC filters
oops::Variational<fv3jedi::Traits, ufo::ObsTraits> var;
return run.execute(var);
```

Other calls seen in mains:
- `saber::instantiateLocalizationFactory<MODEL>()` (e.g. `mpasVariational.cc`); also reached through `saber::instantiateCovarFactory`.
- Obs localization for local ensemble DA: `ufo::instantiateObsLocFactory<MODEL::GeometryIterator>()`, often wrapped by a model function that adds its own makers (`fv3jedi::instantiateObsLocFactory()` in `fv3jediLETKF.cc` adds `"Vertical Brasnett"`).

Some factories are populated by the oops application itself rather than the main: `oops::instantiateNormFactory<MODEL>` (`oops/generic/instantiateNormFactory.h`, called from the `Variational` and `ControlPert` ctors) registers `"Scalar"` (`NormScalar`), then calls `MODEL::registerNorms()`. Model norms register `NormFactory<MODEL>` makers (ctor args `(Variables, Configuration, State)`) for `interface::Norm<MODEL, IMPL>`; `CostJcDFI` uses them via its `norm:` sub-config.

## Factories Across Repos

### oops

| Factory | Registered Types | YAML Key |
|---------|-----------------|----------|
| `CovarianceFactory<MODEL>` | `"ensemble"`, `"hybrid"`, `MODEL::nameCovar()`, `"SABER"` (from saber) | `covariance model:` |
| `ModelFactory<MODEL>` | `"Identity"`, `"PseudoModel"`, whatever `MODEL::registerModels()` registers | `name:` |
| `LinearModelFactory<MODEL>` | `"Identity"`, `"HTLM"`, model-specific | `name:` |
| `LocalizationFactory<MODEL>` | model-specific (e.g. `"QG"`), `"SABER"` (from saber) | `localization method:` |

### SABER

| Factory | Registered Types | YAML Key |
|---------|-----------------|----------|
| `OuterBlockFactory` | `"StdDev"`, `"diffusion filter"`, `"SOCABkgErrFilt"` (soca), etc. | `saber block name:` |
| `CentralBlockFactory` | `"BUMP_NICAS"`, `"diffusion"`, `"spectral covariance"`, `"ID"`, etc. | `saber block name:` |
| `BlockChainFactory<MODEL>` | `"ensemble"`, `"hybrid"`, `"parametric"`, `"gsi hybrid covariance"` (with GSIBEC) | `covariance model:` |

### UFO

| Factory | Registered Types | YAML Key |
|---------|-----------------|----------|
| `ObsOperatorFactory` | `"CRTM"`, `"Identity"`, `"Composite"`, `"VertInterp"`, etc. | `name:` |
| `FilterFactory` | `"Background Check"`, `"Bounds Check"`, `"Domain Check"`, etc. (~70) | `filter:` |
| `ObsLocalizationFactory<ITERATOR>` | `"Horizontal Gaspari-Cohn"`, `"Horizontal SOAR"`, `"Horizontal Box car"`, `"Vertical localization"`, `"3D Gaspari-Cohn"`; `"Rossby"` (soca) | `localization method:` |

### Model repos

| Repo | Factory | Registered Types |
|------|---------|-----------------|
| fv3-jedi | `VariableChangeFactory` | `"Model2GeoVaLs"`, `"default"`, `"Control2Analysis"`, `"Analysis2Control"` |
| fv3-jedi | `LinearVariableChangeFactory` | `"Model2GeoVaLs"`, `"default"`, `"Control2Analysis"`, `"Analysis2Control"` |
| soca | `VariableChangeFactory` | `"Model2GeoVaLs"`, `"Model2Ana"`, `"Soca2Cice"` |
| soca | `LinearVariableChangeFactory` | `"Balance"`, `"LinearModel2GeoVaLs"` |

## Adding a New Component

1. **Parameters** (Parameters-based factories):
   ```cpp
   class MyFilterParameters : public FilterParametersBase {
     OOPS_CONCRETE_PARAMETERS(MyFilterParameters, FilterParametersBase)
    public:
     oops::Parameter<double> threshold{"threshold", 3.0, this};
   };
   ```
2. **Class**: derive from the factory's base (`FilterBase`), add `typedef MyFilterParameters Parameters_;` and a constructor taking the typed Parameters, implement the virtuals (`applyFilter`, `qcFlag`).
3. **Register**: `static FilterMaker<MyFilter> maker_("My Filter");` in the class `.cc` or in the repo's `instantiate*Factory.h` (UFO filters register in `instantiateObsFilterFactory.h`).
4. **Use** in YAML:
   ```yaml
   obs filters:
     - filter: My Filter
       threshold: 5.0
   ```

## Debugging Factory Errors

**"X does not exist in ... factory"**: the Maker for `X` was never registered. Check:
1. Is the `.cc` file with the `static *Maker` linked into the executable?
2. Is the right `instantiate*Factory()` called (for the right MODEL) before the factory is used?
3. Is the string spelled correctly (case-sensitive)?

Some factories (e.g. oops `LocalizationFactory`) log the registered names before throwing:
```
SomeType does not exist in localization factory.
Obs Localization Factory has 2 elements:
A QG Localization
A SABER Localization
```

## Key Files

| File | Content |
|------|---------|
| `oops/util/Factory.h` | Generic `util::Factory` / `FactoryMaker` |
| `oops/base/ModelBase.h` | Model factory + maker |
| `oops/generic/instantiateModelFactory.h` | Model registration |
| `oops/base/ModelSpaceCovarianceBase.h` | Covariance factory |
| `oops/base/instantiateCovarFactory.h` | Covariance registration |
| `oops/generic/LocalizationBase.h` | Localization factory |
| `ufo/ObsOperatorBase.h` | Obs operator factory |
| `ufo/ObsFilterBase.h` | Filter factory |
| `ufo/instantiateObsFilterFactory.h` | ~70 filter registrations |
| `ufo/instantiateObsLocFactory.h` | Obs localization registrations |
| `saber/blocks/OuterBlockBase.h` | SABER outer block factory |
| `saber/blocks/CentralBlockBase.h` | SABER central block factory |
| `saber/blocks/instantiateBlockChainFactory.h` | SABER block chain registrations |
| `saber/oops/instantiateCovarFactory.h` | SABER covariance chaining |
