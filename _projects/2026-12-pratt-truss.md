---
title: "Pedestrian Truss Bridge Design"
description: "Structural analysis and weight reduction of a steel pedestrian bridge."
technologies: [Statics, Mechanics of Materials]
featured: true
---

## Project Overview

This project investigates a lightweight pedestrian bridge consisting of two identical Pratt trusses. The goal is to reduce the amount of steel required while meeting the prescribed loading, strength and deflection requirements.

A Pratt truss was chosen because most of its interior diagonal members experience tension under gravity loading, reducing the risk of buckling.

## Design Specifications

- Span: 12 m
- Height: 2.5 m
- Width: 2 m
- Six panels of 2 m each
- Total pedestrian load: 30 kN
- Required factor of safety: 2.0
- Maximum allowable deflection: 25 mm
- Material: ASTM A500 Grade C steel

Each truss has 21 members and 12 joints, with a pin and roller support. Circular hollow steel tubes were selected for their strength and resistance to buckling.

## Structural Analysis

Each truss carries 15 kN of pedestrian load. Member self-weight is distributed equally between both ends of each member.

The original design used steel tubes with an outer diameter of 60 mm and a wall thickness of 3 mm. Because the initial factor of safety exceeded the requirement, a smaller diameter of 50 mm was tested.

For the revised design, each truss weighs 1.764 kN and the vertical support reactions are 8.382 kN each. The self-weight assigned to joint A is ρAg(L_AB + L_AH)/2000 = 0.08872 kN.

Using vertical equilibrium at joint A:

F_AH = (1.25 + 0.08872 − 8.382)/sin(51.34°) = −9.020 kN

The critical buckling load is 23.65 kN using Pcr = π²EI/L², giving a factor of safety of 2.62.

The revised member forces and deflections were calculated computationally using joint equilibrium and the unit-load method. The maximum deflection is 2.21 mm at joint J.

## Design Comparison

| Parameter | Original | Revised |
|---|---:|---:|
| Outer diameter (mm) | 60 | 50 |
| Wall thickness (mm) | 3 | 3 |
| Total truss mass (kg) | 436.13 | 359.62 |
| Minimum factor of safety | 4.56 | 2.62 |
| Maximum deflection (mm) | 1.87 | 2.21 |

Both designs include the self-weight of the truss members. Total mass refers to the two trusses, excluding the deck and connections.

## Engineering Conclusion

The revised design reduces the combined mass of the two trusses by 17.54% while satisfying the required factor of safety and maximum deflection. Buckling of the end diagonals is the limiting factor.

The analysis assumes ideal pin-jointed planar trusses. Connections, deck design and lateral bracing would require further analysis before construction.

## Complete Calculations

[View the complete handwritten structural analysis and dimensioned drawing (PDF)]({{ '/assets/Pratt_Truss_Analysis.pdf' | relative_url }})
