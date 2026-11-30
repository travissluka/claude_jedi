# MPI and Ensemble Distribution Patterns

> **Covers:** commTime, commEns, commSelf, ensemble × time 2D MPI decomposition, Geometry::getComm, GetValues allToAll, patchObs, ObsSpace distributions (RoundRobin/Halo/Inefficient), Observers MPI finalize, saber::ProcessPerts parallel components, coupled-DA communicator split.

How JEDI organizes MPI ranks, distributes ensemble members and time windows, and manages parallel communication.

## Communicator Hierarchy

JEDI uses a **two-dimensional MPI decomposition** with independent communicators:

```
Global MPI ranks
  ├── commTime : distributes time windows/sub-windows across ranks
  └── commEns  : distributes ensemble members across ranks
```

Each rank belongs to both communicators. Within each communicator, ranks share the same geometry (spatial domain decomposition is handled by the model via the geometry communicator).

### Rank Assignment

See [ensemble-da.md](ensemble-da.md#mpi-layout).

## IncrementSet / StateSet

Distributed containers for 4D ensemble data. Store `localtimes × localmembers` objects per rank:

```cpp
dataset_[im * localtimes_ + it]   // Memory layout
(*this)(it, im)                    // Access: (time_index, member_index)
```

### Common Operations

Ensemble mean, variance, and dot-product reductions over `commEns`/`commTime`: see [ensemble-da.md](ensemble-da.md#mpi-layout).

**Time boundary exchange**: point-to-point nearest-neighbor:
```cpp
// shift_forward: pass state from sub-window k to sub-window k+1
send(data[last_time], to=rank+1)
shift local times forward
receive(data[0], from=rank-1)
```

### Transpose

See [ensemble-da.md](ensemble-da.md#mpi-layout).

## Observation Distribution

### IODA Distributions

See [ioda.md](ioda.md#obs-distributions). Overlapping distributions (Halo) rely on `patchObs()` ownership so obs-space reductions use the obs comm without double-counting.

## GetValues MPI Exchange

See [cross-repo-interactions.md](cross-repo-interactions.md#how-getvalues-bridges-model-to-observations). Obs coordinates go to interpolating ranks via `allToAll` on the geometry comm; interpolated values return via non-blocking point-to-point.

## LocalEnsembleDA Workflow

See [ensemble-da.md](ensemble-da.md#mpi-layout).

## SABER and MPI

SABER blocks access the communicator via `GeometryData`:
```cpp
innerGeometryData().comm()   // MPI communicator for spatial parallelism
```

### Hybrid parallel components

`HybridBlockChain` with `run in parallel: true` splits MPI ranks across components:
```yaml
parallel covariance relative cpu weight:
  - 0.5   # Component 0 gets 50% of ranks
  - 0.5   # Component 1 gets 50%
```

Uses `redistributeToSubcommunicator()` / `gatherAndSumFromSubcommunicator()` for data exchange.

## MPI Utilities (`oops/src/oops/mpi/mpi.h`)

| Function | Purpose |
|----------|---------|
| `mpi::world()` | MPI_COMM_WORLD |
| `mpi::myself()` | Single-rank communicator |
| `mpi::clone(comm)` | Deep copy communicator |
| `mpi::allGatherv(comm, vec)` | Gather variable-size data |
| `mpi::allReduceInPlace(comm, fieldset)` | Reduce ATLAS FieldSet |
| `mpi::broadcast(comm, obj, root)` | Broadcast serializable object |
| `mpi::send/receive(comm, obj, rank, tag)` | Point-to-point |

## Key Patterns Summary

| Pattern | Where | Communicator |
|---------|-------|-------------|
| Ensemble mean | IncrementSet/StateSet | `commEns` |
| Time sync | DataSetBase | `commTime` |
| Obs distribution | GetValues | Geometry comm |
| Dot product | IncrementSet | `commTime` + `commEns` |
| Gridpoint update | LocalEnsembleDA | Geometry comm |
| Patch ownership | IODA Distribution | Obs comm |
| Hybrid B split | HybridBlockChain | Sub-communicators |
