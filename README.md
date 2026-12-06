# RebarKit

**An open-source, traceable reinforcement BBS and bar-cutting optimization toolkit.**

RebarKit aims to help civil and structural engineering teams convert reinforcement requirements into auditable Bar Bending Schedules, diameter-separated cutting plans, stock allocations, reusable offcut reports, and weight summaries.

> **Project status:** Early-stage specification and skill package. The repository currently documents the product direction and engineering rules; it is not yet a completed or validated calculation engine.

## Planned capabilities

- BBS generation from structured reinforcement inputs
- Cutting plans optimized by bar diameter
- Fresh 12,000 mm stock allocation (configurable)
- Reuse of existing leftover stock
- Column-use, reusable-stock, and waste-only reports
- Weight calculations and wastage summaries
- Excel, CSV, JSON, CLI, and API interfaces
- Traceable outputs with assumptions and validation warnings

## Engineering profile defaults

The initial profile uses these configurable defaults:

| Setting | Default |
|---|---:|
| Fresh stock length | 12,000 mm |
| Lap allowance | 45d only when required bar length exceeds 12,000 mm |
| Cutting kerf | 0 mm |
| Diameter substitution | Not allowed |
| Unit weight | D² / 162 kg/m |
| Existing leftovers | Reusable when compatible |
| Optimization | Diameter-wise |

These are project defaults, not universal construction rules. Actual detailing, laps, hooks, bends, allowances, and code requirements must be verified against project drawings and applicable standards by a qualified engineer.

## Repository contents

- `SKILL.md` — Claude Code skill for working on RebarKit
- `ARCHITECTURE.md` — proposed modular architecture
- `ROADMAP.md` — staged development plan
- `CONTRIBUTING.md` — contribution workflow
- `docs/engineering-rules.md` — initial rule profile and invariants
- `docs/validation-and-testing.md` — verification strategy

## Intended technology

- Python 3.11+
- Pydantic for typed input/output models
- OR-Tools or a documented baseline heuristic for cutting optimization
- OpenPyXL for Excel import/export
- Typer for CLI
- FastAPI for an optional HTTP API
- Pytest and Hypothesis for testing
- MkDocs for documentation

Technology choices may change as the implementation evolves.

## Development principles

1. Correctness before optimization.
2. Explainable and deterministic results.
3. Full traceability from input requirement to cut piece and stock bar.
4. Explicit units and configurable engineering assumptions.
5. No silent diameter substitution or unreported stock imbalance.
6. Tests for boundary conditions and reconciliation.

## Disclaimer

RebarKit is intended as an engineering productivity tool. It does not replace approved structural drawings, applicable design/detailing standards, site procedures, or review by a qualified engineer. Users remain responsible for checking inputs and outputs before procurement, fabrication, or construction.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Early contributions around test cases, sample datasets, documentation, and input/output schemas are especially useful.

## License

Apache License 2.0. See [LICENSE](LICENSE).
