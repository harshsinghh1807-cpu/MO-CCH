# MO-CCH Guided BB-MO-CBS

This repository brings together two MO-CCH guided Binary Branching Multi-Objective Conflict-Based Search implementations for Multi-Objective Multi-Agent Path Finding (MO-MAPF):

1. **BB-MO-CBS-H1** — the C++ implementation from `BB-MO-CBS-H1`.
2. **BB-MO-CBS-pex-H1** — the PEX-H variant from `BB-MO-CBS-apex-H1`.

Each implementation remains in its own folder with its own build instructions, dependencies, examples, and documentation. The two variants use different build systems and requirements, so build them independently.

## Repository layout

```text
variants/
├── bb-mo-cbs-h1/
│   ├── README.md
│   └── cpp/                 # C++ headers, sources, tests, and CMake config
└── bb-mo-cbs-pex-h1/
    ├── README.md
    ├── src/ inc/             # Solver implementation
    ├── validation/           # Regression and output checks
    ├── scripts/              # Comparison runner
    ├── example/              # Small maps, scenarios, and cost grids
    └── docs/                 # Algorithm mapping and audit notes
```

## Which variant should I use?

- Start with [BB-MO-CBS-H1](variants/bb-mo-cbs-h1/README.md) for the H1 implementation and its C++ API/test example.
- Start with [BB-MO-CBS-pex-H1](variants/bb-mo-cbs-pex-h1/README.md) for the PEX-H solver, command-line interface, reproducible comparisons, and detailed algorithm/validation notes.

## Build the variants

### BB-MO-CBS-H1

Requires CMake and a C++ compiler with C++11 support.

```sh
cmake -S variants/bb-mo-cbs-h1/cpp -B build/h1
cmake --build build/h1 -j
```

See the variant README for its example executable and details.

### BB-MO-CBS-pex-H1

Requires CMake 3.16+, a C++14 compiler, and Boost `program_options`. Python 3 is optional for CLI validation.

```sh
cmake -S variants/bb-mo-cbs-pex-h1 -B build/pex-h1 -DCMAKE_BUILD_TYPE=Release
cmake --build build/pex-h1 -j
ctest --test-dir build/pex-h1 --output-on-failure
```

See the [PEX-H1 README](variants/bb-mo-cbs-pex-h1/README.md) for dependencies, usage, options, and validation scope.

## Licensing and attribution

The PEX-H1 variant is derived from [FangjiW/BBMOCBS-approx](https://github.com/FangjiW/BBMOCBS-approx) and retains its GPL-3.0 license; see its [LICENSE](variants/bb-mo-cbs-pex-h1/LICENSE) and [NOTICE](variants/bb-mo-cbs-pex-h1/NOTICE). The H1 variant's original repository describes its distribution as academic and non-commercial; consult its README and source notices for those terms. The variants keep their original notices and are documented separately here.

## Source repositories

- [harshsinghh1807-cpu/BB-MO-CBS-H1](https://github.com/harshsinghh1807-cpu/BB-MO-CBS-H1)
- [harshsinghh1807-cpu/BB-MO-CBS-apex-H1](https://github.com/harshsinghh1807-cpu/BB-MO-CBS-apex-H1)
