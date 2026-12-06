# Validation and Testing Strategy

## Input validation

Reject or explicitly flag:
- missing diameter, quantity, or length
- non-positive dimensions or quantities
- unsupported units
- malformed stock records
- negative allowances
- duplicate identifiers where uniqueness is required
- unsupported or ambiguous bar geometry

Do not silently repair invalid inputs.

## Allocation invariants

For every cutting plan:
- a stock bar can only supply cuts of its own diameter
- total assigned cut length cannot exceed usable stock length
- each required piece is allocated exactly once
- each stock item is consumed no more than its available quantity
- every leftover is classified
- fresh stock and pre-existing stock remain distinguishable

## Reconciliation checks

The report should reconcile:
- required pieces versus allocated pieces
- stock input versus consumed length plus remaining length
- fresh stock count versus fresh bars allocated
- existing stock count versus existing bars consumed and remaining
- total piece weight versus reported weight totals

## Boundary test matrix

Include at least:
- piece length equal to stock length
- piece length one millimetre greater than stock length
- exact-fit combination of multiple pieces
- one-millimetre residual
- no usable existing leftovers
- multiple leftover lengths for one diameter
- same lengths across different diameters
- quantity greater than one
- zero and negative values
- lap threshold at, below, and above the configured condition

## Property-based tests

Useful properties include:
- allocation never exceeds available stock
- all generated pieces preserve their source requirement
- changing input order does not change normalized deterministic output
- no allocation crosses diameter groups
- total required piece count is conserved
- stock conservation holds within the chosen length precision

## Test data

Use synthetic or anonymized data. Never commit customer drawings, confidential schedules, personal information, or project-sensitive quantities without permission.
