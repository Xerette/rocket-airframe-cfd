# Rocket Airframe — CAD Model and CFD Analysis

Practice airframe modelled in SolidWorks and analysed in SimScale, taken from
parametric part modelling through assembly, geometry preparation, meshing, and a
steady-state external CFD solve.

**[Read the full report →](https://xerette.github.io/rocket-airframe-cfd/)**

## Summary

- Four-part airframe (tangent ogive nose, body tube, fin ×3, bulkhead),
  407.5 mm long, 43.02 mm diameter
- Parts modelled separately rather than as one solid, so fin-root joints can be
  represented as bonded contacts in later structural analysis
- Three-run steady-state incompressible CFD study at 30 m/s — M = 0.087,
  Re_L = 8.0 × 10⁵
- Best estimate Cd = 1.276 on 1.454 × 10⁻³ m² body frontal area

A reversed freestream direction was confirmed by controlled experiment and
accounted for 29% of the original error. Enlarging the flow domain moved the
result in the opposite direction to prediction, for reasons documented in the
report. An independent OpenRocket cross-check agrees on friction drag to within
9% and disagrees on pressure drag by a factor of 3.1, isolating the remaining
error to one component.

## Status

Revision B, superseding Revision A. Verification items V-04, V-05 and V-06
remain open; V-07 is closed with an unresolved discrepancy documented in §8.
