# MO-CCH

Fleets of robots and vehicles must avoid collisions while balancing competing objectives such as travel time, energy use, and risk. Multi-objective multi-agent path finding (MO-MAPF) captures these trade-offs through the Pareto frontier of cost vectors achievable by collision-free joint paths.

Conflict-based solvers branch on which agent must avoid a collision. MO-CCH (Multi-Objective Cardinal-Conflict Heuristic) estimates the cost increase required by each branch. Since the two branches can require incomparable increases across objectives, MO-CCH keeps a separate vector lower bound for each branch. It also combines bounds across conflicts involving disjoint pairs of agents.

The solver uses these bounds to prioritize search nodes, prune entire nodes, and rule out a child before running a multi-objective search for the affected agent. This repository contains exact and approximate MO-CCH-guided search implementations.

## Implementations

- [MO-CCH Guided BB-MO-CBS](variants/mo-cch-guided-bb-mo-cbs/README.md) applies the heuristic in exact search and includes a C++ API example.
- [MO-CCH Guided BB-MO-CBS-pex](variants/mo-cch-guided-bb-mo-cbs-pex/README.md) applies the heuristic in approximate search and includes a command-line solver, examples, comparison scripts, and validation notes.

Reported experiments found that, under a fixed runtime limit, MO-CCH increased the total number of instances solved in both exact and approximate search. At higher agent counts, it nearly doubled the exact method's success rate on one benchmark map and more than doubled the approximate method's success rate in several settings at matched approximation tolerances.

## Repository layout

```text
variants/
├── mo-cch-guided-bb-mo-cbs/
│   ├── README.md
│   └── cpp/                  # C++ headers, sources, tests, and CMake config
└── mo-cch-guided-bb-mo-cbs-pex/
    ├── README.md
    ├── src/ inc/              # Solver implementation
    ├── validation/            # Regression and output checks
    ├── scripts/               # Comparison runners
    ├── example/               # Maps, scenarios, and cost grids
    └── docs/                  # Algorithm mapping and audit notes
```

## Build

### Exact search

Requires CMake and a C++ compiler with C++11 support.

```sh
cmake -S variants/mo-cch-guided-bb-mo-cbs/cpp -B build/exact
cmake --build build/exact -j
```

See the [exact-search README](variants/mo-cch-guided-bb-mo-cbs/README.md) for the example executable and details.

### Approximate search

Requires CMake 3.16+, a C++14 compiler, and Boost `program_options`. Python 3 is optional for CLI validation.

```sh
cmake -S variants/mo-cch-guided-bb-mo-cbs-pex -B build/approximate -DCMAKE_BUILD_TYPE=Release
cmake --build build/approximate -j
ctest --test-dir build/approximate --output-on-failure
```

See the [approximate-search README](variants/mo-cch-guided-bb-mo-cbs-pex/README.md) for dependencies, usage, options, and validation scope.

## Licensing and attribution

The approximate-search implementation is derived from [FangjiW/BBMOCBS-approx](https://github.com/FangjiW/BBMOCBS-approx) and retains its GPL-3.0 license; see its [LICENSE](variants/mo-cch-guided-bb-mo-cbs-pex/LICENSE) and [NOTICE](variants/mo-cch-guided-bb-mo-cbs-pex/NOTICE). The exact-search source README describes the code as intended for academic and non-commercial use. No separate license file is included, so clarify its reuse terms with the original authors.
