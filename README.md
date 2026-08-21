# Rocket Airframe — CAD Model and CFD Analysis

Practice airframe modelled in SolidWorks and analysed in SimScale, taken from
parametric part modelling through assembly, geometry preparation, meshing, and a
steady-state external CFD solve.

**[Read the full report →](https://xerette.github.io/rocket-airframe-cfd/)**

## Summary

- Four-part airframe (nose cone, body tube, fin ×3, bulkhead), 407.5 mm long, 43.02 mm diameter
- Parts modelled separately rather than as one solid, so fin-root joints can be
  represented as bonded contacts in later structural analysis
- Steady-state incompressible CFD at 30 m/s — M = 0.087, Re_L = 8.3 × 10⁵
- Converged solution; drag coefficient 1.55 on 1.454 × 10⁻³ m² body frontal area

The computed drag coefficient is roughly 3× the expected value. The report documents
the investigation into why: a suspected reversed freestream direction, non-physical
pressure extrema traced to geometry modifications made to satisfy a Boolean operation,
and an undersized flow domain.

## Status

Result unverified. Verification items V-03 through V-07 remain open — see Section 9.

## Tools

SolidWorks · SimScale · OpenRocket
