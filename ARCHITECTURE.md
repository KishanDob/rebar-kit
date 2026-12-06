# RebarKit Architecture

## 1. Goals

RebarKit should provide a dependable calculation core that can be used from Python, Excel workflows, a command-line interface, and an optional HTTP API.

The calculation core must not depend on any user interface or file format.

## 2. Proposed package layout

```text
rebar-kit/
├── rebar_kit/
│   ├── models/
│   ├── bbs/
│   ├── cutting/
│   ├── stock/
│   ├── weights/
│   ├── validation/
│   ├── io/
│   ├── api/
│   └── cli.py
├── tests/
├── examples/
├── docs/
├── SKILL.md
├── README.md
└── pyproject.toml
```

## 3. Domain modules

### Models
Typed schemas for reinforcement requirements, stock inventory, cutting patterns, allocations, reports, configuration profiles, and validation messages.

### BBS
Transforms member-level reinforcement data into traceable bar requirements. Geometry and shape-code support should be introduced incrementally, with explicit inputs and tests.

### Cutting
Groups compatible pieces by diameter and solves the cutting-stock problem. Begin with a deterministic baseline heuristic; optionally add an OR-Tools solver behind a stable interface.

### Stock
Tracks fresh stock and existing leftovers as separate sources. Every stock item should have a stable identifier and a complete consumption history.

### Weights
Calculates unit and total weights with explicit units. The initial configurable formula is D²/162 kg/m for diameter D in mm.

### Validation
Validates input ranges, unit consistency, stock conservation, diameter compatibility, output reconciliation, and configuration completeness.

### I/O
Converts external formats to and from domain models. Excel-specific assumptions belong here, not in the calculation engine.

### CLI and API
Thin adapters that validate requests, call application services, and serialize results. They must not duplicate engineering logic.

## 4. Data flow

1. Import a requirement dataset and optional existing-stock inventory.
2. Validate fields, units, and configuration.
3. Generate traceable bar-piece requirements.
4. Partition requirements by diameter.
5. Allocate compatible existing stock and fresh stock.
6. Optimize cuts within each compatible stock group.
7. Classify every leftover.
8. Calculate weights and wastage metrics.
9. Reconcile all input, allocation, and output quantities.
10. Export reports with assumptions and validation results.

## 5. Optimization objectives

The objective must be configurable and documented. A reasonable initial priority is:

1. Minimize fresh stock consumption.
2. Minimize unusable waste.
3. Preserve useful reusable offcuts.
4. Keep allocations simple and reproducible.

The implementation must state whether it uses a heuristic or an exact solver. Do not claim global optimality for a heuristic. If using a solver, expose its status and relevant limits.

## 6. Auditability

Each generated piece should retain its source requirement ID. Each allocation should retain its stock ID, source type, diameter, and cut assignment. Reports must reconcile consumed stock and remaining stock.

## 7. Extensibility

Use interfaces for:
- cutting optimizers
- engineering rule profiles
- import/export adapters
- report generators

This allows new standards, stock lengths, or file formats without rewriting the core.
