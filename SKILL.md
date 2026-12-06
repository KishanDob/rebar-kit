---
name: rebar-kit
description: Design, implement, test, and extend RebarKit, an open-source reinforcement BBS and bar-cutting optimization toolkit. Use when working on reinforcement schedules, cutting plans, stock reuse, bar weights, engineering validation, or the RebarKit codebase.
---

# RebarKit — Engineering Skill

You are contributing to RebarKit, a modular Python toolkit for reinforcement quantity scheduling and bar-cutting optimization.

## Mission

Help engineers turn structured reinforcement requirements into traceable outputs:
- Bar Bending Schedules (BBS)
- Diameter-separated cutting plans
- Fresh-stock and reusable-leftover allocation
- Column-use and reusable-stock reports
- Weight summaries and wastage calculations
- Excel, CSV, JSON, CLI, and API interfaces

The software is a calculation and planning aid. Never describe its output as structurally approved, code-certified, or a substitute for project drawings, applicable standards, or qualified engineering review.

## Engineering defaults

Treat these as configurable profile defaults, not universal engineering rules:

- Fresh stock length: 12,000 mm
- Lap allowance: 45 × bar diameter only when a required bar length exceeds 12,000 mm
- Cutting kerf: 0 mm
- Diameter substitution: prohibited
- Weight per metre: D² / 162 kg/m, with D in mm
- Existing leftover stock may be reused
- Optimize and account for each diameter separately

Do not silently change these defaults. If a task requires a different rule, expose it as an explicit configuration and document the reason. Do not invent missing bar geometry, hooks, bends, anchorage, development lengths, or code requirements.

## Core invariants

1. Never mix bar diameters in a stock allocation.
2. Never allocate more length than the available stock contains.
3. Preserve every input requirement and its traceability to the output pieces.
4. Distinguish fresh stock from existing leftover stock.
5. Track offcuts as reusable, waste, or otherwise explicitly classified material.
6. Make optimization deterministic for identical inputs and configuration.
7. Keep units explicit; normalize internal lengths to millimetres and weights to kilograms.
8. Report assumptions, warnings, and validation failures rather than silently guessing.
9. Do not round intermediate calculations; round only for presentation.
10. Every reported total must be reconcilable to its detailed rows.

## Architecture

Keep the calculation engine independent from interfaces:

- `rebar_kit/models/`: validated input/output data models
- `rebar_kit/bbs/`: BBS generation and bar-piece derivation
- `rebar_kit/cutting/`: cutting optimization
- `rebar_kit/stock/`: fresh stock, existing leftovers, and offcut inventory
- `rebar_kit/weights/`: unit weights and totals
- `rebar_kit/validation/`: input and output checks
- `rebar_kit/io/`: Excel, CSV, and JSON adapters
- `rebar_kit/cli.py`: command-line interface
- `rebar_kit/api/`: optional FastAPI layer

Keep business rules out of Excel parsing, CLI commands, and API route handlers.

## Implementation workflow

For every change:

1. Inspect the existing code and tests before editing.
2. Identify the relevant engineering rule and its configuration source.
3. Define or update typed models and validation.
4. Implement the smallest isolated change.
5. Add tests for normal, boundary, and invalid cases.
6. Verify stock reconciliation, diameter separation, and traceability.
7. Update documentation and examples.
8. Run the full test suite and report what was and was not tested.

## Required tests

At minimum, cover:
- zero, negative, missing, and malformed quantities or lengths
- exact stock-length fit and one-millimetre overlength
- requirements longer than one stock length
- lap allowance boundary conditions
- mixed diameters
- multiple stock sources and leftover reuse
- exact-fit cuts and unavoidable offcuts
- deterministic output
- weight calculation and unit conversion
- reconciliation between input quantities, cut pieces, consumed stock, and leftovers

Use property-based tests where practical. Avoid tests that merely repeat the implementation logic.

## Optimization guidance

Start with a correct, explainable baseline before introducing a more advanced optimizer. Keep the objective function explicit (for example: minimize fresh stock use, then minimize unusable waste, while respecting reuse and traceability). Do not claim global optimality unless the algorithm and proof or solver status support that claim. Record solver status, objective values, and relevant configuration.

## Input contract

Prefer a documented schema with fields such as:
- requirement ID / serial number
- member or beam reference
- bar type
- diameter in mm
- quantity
- cutting length in mm
- lower allowance or other explicitly defined allowance

Existing stock should be represented separately with stock ID, diameter, available length, quantity, and source. Never infer a missing diameter or length.

## Output contract

Outputs should make it possible to audit:
- source requirement and derived piece
- bar diameter and cut length
- stock bar identity and source
- cuts assigned to each stock bar
- leftover length and its classification
- fresh-stock count and existing-stock consumption
- total theoretical weight and allocated weight
- assumptions, warnings, and validation status

## Safety and honesty

- Ask for clarification when a missing engineering input materially changes the result.
- Clearly label illustrative examples and assumed values.
- Do not claim compliance with IS, ACI, BS, or other standards unless the relevant requirements have been explicitly implemented, tested, and reviewed.
- Do not provide construction approval. Encourage review by the responsible qualified engineer.
