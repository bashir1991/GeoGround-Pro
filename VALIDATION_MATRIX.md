# Engineering validation matrix

**Initial status for all modules: NOT INDEPENDENTLY VERIFIED.**

This matrix is a work plan. It is not a statement that the calculations are correct or incorrect.

| Module | Required review | Evidence to add |
|---|---|---|
| USCS | ASTM D2487 classification logic, gradation, Atterberg limits, dual symbols, organic soils, boundary cases | Reference examples and boundary tests |
| AASHTO | M 145 group assignment, sieve limits, plasticity and Group Index | Worked examples and edge-case tests |
| Phase relationships | Mass-volume relationships, saturation, void ratio, water content, unit consistency | Dimensional checks and benchmark examples |
| Compaction | Dry density, moisture content, degree of compaction and reference maximum dry density | Lab examples and unit tests |
| Effective stress | Total stress, pore pressure, water table and layer interfaces | Layered profiles and hydrostatic cases |
| Bearing capacity | Exact method, factors, shape/depth/inclination assumptions, groundwater, gross/net capacity and safety factor | Published benchmark cases for the selected method |
| Seepage / permeability | Darcy law assumptions, hydraulic gradient, flow direction and units | Analytical examples and dimensional tests |
| RQD | Core-piece measurement rules, threshold handling and recovery assumptions | Worked core-run examples |
| RMR | Selected RMR edition/version, rating tables, orientation adjustment and groundwater rating | Published examples and table verification |
| Q-System | Parameter definitions, rating ranges, reduction factors and support-chart limitations | Published examples and range tests |
| GSI / Hoek–Brown | Selected equations, parameter ranges, disturbance factor and derived outputs | Published examples and independent calculations |
| Point Load Index | Size correction, specimen geometry, loading direction and unit conversion | Lab benchmark data |
| Rock slope screening | Clearly state screening scope; verify geometry and failure-mode assumptions | Geometric test cases; explicitly exclude full kinematic analysis unless implemented |

## Required record for each verified method

- Module and software version
- Method name and reference edition
- Reviewer name and professional role (with permission)
- Test input and units
- Expected result and tolerance
- Actual result
- Date and review notes
- Known limitations

## Status labels

- `NOT REVIEWED`: no independent review completed.
- `IN REVIEW`: evidence is being checked.
- `VERIFIED AGAINST LISTED CASES`: results match the named cases within stated tolerances. This does not imply universal correctness or design approval.
