# MO-CCH Guided BB-MO-CBS Variants

This repository brings together two MO-CCH guided Binary Branching Multi-Objective Conflict-Based Search implementations for Multi-Objective Multi-Agent Path Finding (MO-MAPF):

1. **MO-CCH Guided BB-MO-CBS** — the H1 C++ implementation.
2. **MO-CCH Guided BB-MO-CBS-pex** — the PEX-H C++ implementation.

Each implementation remains in its own folder with its own build instructions, dependencies, examples, and documentation. The two variants use different build systems and requirements, so build them independently.

## Repository layout

```text
variants/
├── mo-cch-guided-bb-mo-cbs/
│   ├── README.md
│   └── cpp/                 # C++ headers, sources, tests, and CMake config
└── mo-cch-guided-bb-mo-cbs-pex/
    ├── README.md
    ├── src/ inc/             # Solver implementation
    ├── validation/           # Regression and output checks
    ├── scripts/              # Comparison runner
    ├── example/              # Small maps, scenarios, and cost grids
    └── docs/                 # Algorithm mapping and audit notes
```

## Which variant should I use?

- Start with [MO-CCH Guided BB-MO-CBS](variants/mo-cch-guided-bb-mo-cbs/README.md) for the H1 implementation and its C++ API/test example.
- Start with [MO-CCH Guided BB-MO-CBS-pex](variants/mo-cch-guided-bb-mo-cbs-pex/README.md) for the PEX-H solver, command-line interface, reproducible comparisons, and detailed algorithm/validation notes.

## Build the variants

### MO-CCH Guided BB-MO-CBS

Requires CMake and a C++ compiler with C++11 support.

```sh
cmake -S variants/mo-cch-guided-bb-mo-cbs/cpp -B build/h1
cmake --build build/h1 -j
```

See the variant README for its example executable and details.

### MO-CCH Guided BB-MO-CBS-pex

Requires CMake 3.16+, a C++14 compiler, and Boost `program_options`. Python 3 is optional for CLI validation.

```sh
cmake -S variants/mo-cch-guided-bb-mo-cbs-pex -B build/pex-h1 -DCMAKE_BUILD_TYPE=Release
cmake --build build/pex-h1 -j
ctest --test-dir build/pex-h1 --output-on-failure
```

See the [PEX README](variants/mo-cch-guided-bb-mo-cbs-pex/README.md) for dependencies, usage, options, and validation scope.

## Licensing and attribution

The PEX variant is derived from [FangjiW/BBMOCBS-approx](https://github.com/FangjiW/BBMOCBS-approx) and retains its GPL-3.0 license; see its [LICENSE](variants/mo-cch-guided-bb-mo-cbs-pex/LICENSE) and [NOTICE](variants/mo-cch-guided-bb-mo-cbs-pex/NOTICE). The original H1 repository describes its distribution as academic and non-commercial; consult its README and source notices for those terms. The variants keep their original notices and are documented separately here.

## Source repositories

- [harshsinghh1807-cpu/BB-MO-CBS-H1](https://github.com/harshsinghh1807-cpu/BB-MO-CBS-H1)
- [harshsinghh1807-cpu/BB-MO-CBS-apex-H1](https://github.com/harshsinghh1807-cpu/BB-MO-CBS-apex-H1)
