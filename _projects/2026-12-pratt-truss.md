---
title: "Pedestrian Truss Bridge Design"
description: "Structural analysis and weight reduction of a steel pedestrian bridge."
technologies: [Statics, Mechanics of Materials]
featured: true
---

## Project Overview

The objective is to design a lightweight pedestrian bridge across a narrow gorge in Ithaca. The proposed bridge consists of two identical steel Pratt trusses supporting a 2 m wide deck. This configuration was chosen because the interior diagonal members are in tension under pedestrian loading, reducing the number of long members susceptible to buckling.

## Bridge Specifications

- Span: 12 m
- Truss height: 2.5 m
- Deck width: 2 m
- Six panels, each 2 m long
- Total pedestrian load: 30 kN
- Required factor of safety: 2.0
- Maximum allowable vertical deflection: 25 mm
- Final member size: 50 mm outer diameter, 3 mm wall thickness, round ASTM A500 Grade C steel tubing

Each truss has 21 members and 12 joints, with a pin support at A and a roller at G. The initial design uses 60 mm outer diameter tubes with the same 3 mm wall thickness. Steel was chosen for its strength and stiffness, and round hollow sections provide the same bending stiffness about every centroidal axis.

## Structural Analysis

### Loading and member forces

Each truss supports half of the pedestrian load (15 kN), or 1.25 kN/m across the span. Each 2 m panel transfers 1.25 kN to each of its end joints. The two end joints therefore receive 1.25 kN each, while the five interior deck joints receive 2.50 kN each. The symmetrical loading gives vertical support reactions of 7.50 kN at A and G before self-weight is included.

The member forces are determined using horizontal and vertical equilibrium at each joint. The bottom chord and interior diagonals are in tension, while the top chord and end diagonals are in compression. From the initial handwritten analysis:

| Members | Axial force (kN) |
|---|---:|
| CD and DE (maximum tension) | 8.00 |
| IJ and JK (maximum compression) | −9.00 |
| AH and LG (critical for buckling) | −8.004 |

### Stress and buckling

For the original 60 mm tubes, the maximum axial stress is 16,754 kPa, giving a factor of safety against yielding of 20.59. Buckling of the longer end diagonals AH and LG governs the design, with a factor of safety of 5.26 under pedestrian loading alone.

### Deflection

Using the unit-load method, the original design has a downward deflection of 1.606 mm at the center of the deck under pedestrian loading alone.

### Self-weight and revised design

Reducing the tube diameter to 50 mm decreases the weight of each truss from 2.139 kN to 1.764 kN. Including this weight, each support reaction is 8.382 kN and the compressive force in each end diagonal is 9.020 kN. The revised buckling factor of safety is 2.62.

## Design Comparison

The combined-load results below are from a supplemental computational check of the handwritten truss model. Joint equilibrium was solved with pedestrian loads and member self-weight, followed by yielding and Euler buckling checks for the members and unit-load deflection calculations for all joints.

| Parameter | Original design | Selected design |
|---|---:|---:|
| Outer diameter (mm) | 60 | 50 |
| Wall thickness (mm) | 3 | 3 |
| Mass of both trusses (kg) | 436.13 | 359.62 |
| Minimum factor of safety | 4.56 | 2.62 |
| Maximum vertical deflection (mm) | 1.87 | 2.21 |

Both sets of results include member self-weight. The revised design has a minimum yielding factor of safety of 15.04, so buckling governs. Maximum deflection occurs at the upper midspan joint J for both designs, with 2.20 mm at the deck midspan D in the revised design.

## Engineering Conclusion

The selected 50 mm tubes reduce the total steel mass of the two trusses by 17.54% while maintaining a factor of safety above 2.0 and a deflection below 25 mm. Buckling of the end diagonals is the governing failure mode. These results apply to the idealized trusses, with deck, connections and lateral bracing outside the scope of this analysis.

## Complete Calculations

[View the complete handwritten structural analysis and dimensioned drawing (PDF)]({{ '/assets/Pratt_Truss_Analysis.pdf' | relative_url }})
