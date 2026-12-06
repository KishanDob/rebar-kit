# RebarKit Roadmap

This roadmap is directional. Milestones should be considered complete only when implementation, tests, and documentation are merged.

## Phase 0 — Specification
- [x] Define project purpose and scope
- [x] Record initial configurable engineering profile
- [x] Define architecture and validation principles
- [ ] Review requirements with practicing engineers
- [ ] Publish representative, non-confidential sample datasets

## Phase 1 — Reliable calculation core
- [ ] Create Python package and typed domain models
- [ ] Validate reinforcement requirements and stock inventory
- [ ] Generate traceable cut-piece requirements
- [ ] Implement diameter-wise deterministic cutting baseline
- [ ] Track fresh stock and existing leftovers separately
- [ ] Classify reusable offcuts and waste
- [ ] Implement weight and wastage summaries
- [ ] Add reconciliation and property-based tests

## Phase 2 — Practical workflows
- [ ] Excel import templates and validation report
- [ ] Excel and CSV output reports
- [ ] JSON input/output schema
- [ ] CLI for repeatable batch processing
- [ ] Example projects and user documentation

## Phase 3 — Optimization and integrations
- [ ] Evaluate OR-Tools solver integration
- [ ] Benchmark against the baseline heuristic
- [ ] Add optional FastAPI service
- [ ] Add a simple interactive demonstration
- [ ] Add versioned engineering rule profiles

## Phase 4 — Community and reliability
- [ ] Add continuous integration and release automation
- [ ] Publish package to PyPI after release checks
- [ ] Add issue templates and contribution guide
- [ ] Gather independent test cases and engineering feedback
- [ ] Document known limitations and supported workflows

## Quality gates

A release should not be made until:
- automated tests pass
- stock and weight totals reconcile
- diameter separation is verified
- example outputs are reproducible
- assumptions and limitations are documented
- changes receive review
