# Contributing to RebarKit

Thanks for considering a contribution.

## Good first contributions

- Add anonymized sample input datasets
- Write tests for boundary conditions
- Improve Excel import validation
- Add documentation and worked examples
- Report ambiguous engineering assumptions
- Benchmark cutting heuristics using reproducible datasets

## Before opening an issue

Include:
- RebarKit version or commit
- A minimal anonymized input example
- Expected behavior and actual behavior
- Relevant configuration profile
- Units for every length, diameter, and weight
- Whether the result is reproducible

Never upload confidential project drawings, client information, or private construction data.

## Pull request workflow

1. Open or reference an issue for substantial changes.
2. Keep changes focused.
3. Add or update tests.
4. Update documentation for behavior or configuration changes.
5. Run formatting, linting, and the full test suite.
6. Explain engineering assumptions and trade-offs in the pull request.

## Engineering review

A passing software test does not establish structural or code compliance. Changes to laps, anchorage, hooks, bends, shape geometry, or detailing rules require explicit domain review and references to the applicable project requirements or standards.

## Code quality expectations

- Use type hints.
- Keep functions small and deterministic.
- Avoid hidden global configuration.
- Keep units explicit.
- Raise clear validation errors.
- Preserve traceability in generated outputs.
- Do not silently coerce invalid engineering inputs.
