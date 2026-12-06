# Initial Engineering Rule Profile

This document records the initial RebarKit defaults. They are configurable project assumptions and must not be treated as universal detailing rules.

| Rule | Initial default | Notes |
|---|---:|---|
| Fresh stock length | 12,000 mm | Configurable |
| Lap allowance | 45d | Apply only when required bar length exceeds 12,000 mm under this initial profile |
| Cutting kerf | 0 mm | Manual cutting assumption |
| Diameter substitution | Disabled | Different diameters are incompatible |
| Unit weight | D²/162 kg/m | D in mm |
| Existing leftovers | Eligible for reuse | Must match diameter and available length |
| Optimization | Diameter-wise | No cross-diameter allocation |

## Required behavior

- Store all internal lengths in millimetres.
- Store diameters in millimetres.
- Convert millimetres to metres before calculating total mass from kg/m.
- Preserve original input values for traceability.
- Make every profile setting visible in the output report.
- Never add lap, hook, bend, anchorage, or development-length assumptions unless explicitly configured or supplied.

## Weight calculation

For diameter D in millimetres:

`unit_weight_kg_per_m = D * D / 162`

For a piece of length L millimetres and quantity N:

`total_weight_kg = (D * D / 162) * (L / 1000) * N`

Keep full precision internally and round only for display.

## Review requirement

Before use on a live project, the responsible engineer must confirm that the selected profile matches the approved drawings, project specifications, fabrication practices, and applicable standards.
