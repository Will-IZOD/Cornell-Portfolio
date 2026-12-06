---
title: "Pedestrian Truss Bridge Design"
description: "Structural analysis and weight reduction of a steel pedestrian bridge."
technologies: [Statics, Mechanics of Materials]
featured: true
---

## Bridge Design

The proposed pedestrian bridge spans 12 m and has a 2 m wide deck. A steel Pratt truss runs along each side of the deck. Each truss is 2.5 m tall and has six 2 m panels. Its interior diagonals slope down toward the center of the span so that they carry tension under pedestrian loading.

**The selected design uses round ASTM A500 Grade C steel tubes with a 50 mm outside diameter and a 3 mm wall thickness for all 21 members of each truss.** The original design used 60 mm tubes with the same wall thickness. The purpose of comparing the two sizes was to see how much steel could be removed while keeping the factor of safety at or above 2.0 and vertical deflection below 25 mm.

## Truss Model and Loading

The analysis covers one side of the bridge. The deck transfers its 30 kN pedestrian load equally to the two trusses, giving 15 kN per truss. In the drawing, A through G are the seven joints along the deck. H through L are the five upper joints. Each truss is modeled with a pin support at A and a roller at G.

Each 2 m deck panel contributes 2.50 kN to one truss, split equally between the panel’s two ends. An end joint therefore receives 1.25 kN from one panel, while each interior deck joint receives 2.50 kN from two panels. Member weight is added separately, with half of each tube’s weight assigned to each of its end joints.

## Structural Analysis

For the revised tube, A = π(0.050² − 0.044²)/4 = 4.4296 × 10⁻⁴ m² and I = π(0.050⁴ − 0.044⁴)/64 = 1.2281 × 10⁻⁷ m⁴.

The total member length per truss is 51.71 m. Using W = ρAgL/1000 gives a self-weight of 1.764 kN and reactions of (15 + 1.764)/2 = 8.382 kN each. At joint A, the weight assigned from AB and AH is ρAg(2 + 3.20156)/2000 = 0.08872 kN.

Using vertical equilibrium at joint A:

F_AH = (1.25 + 0.08872 − 8.382)/sin(51.34°) = −9.020 kN

The critical buckling load is Pcr = π²EI/L² = 23.65 kN for AH and LG, giving a factor of safety of 23.65/9.020 = 2.62.

The reported vertical deflection at joint J is 2.21 mm for the 50 mm tubes, below the 25 mm limit.

## Design Comparison

| Parameter | Original design | Selected design |
|---|---:|---:|
| Outer diameter (mm) | 60 | 50 |
| Wall thickness (mm) | 3 | 3 |
| Total truss mass (kg) | 436.13 | 359.62 |
| Minimum factor of safety | 4.56 | 2.62 |
| Maximum deflection (mm) | 1.87 | 2.21 |

Both designs include the self-weight of the truss members. Total mass refers to the two trusses, excluding the deck and connections.

## Engineering Conclusion

The 50 mm tubes save 76.51 kg across the two trusses, a 17.54% reduction. Their buckling factor of safety is 2.62, above the required 2.0. Buckling of the end diagonals is the limiting factor.

The analysis assumes ideal pin-jointed planar trusses. Connections, deck design and lateral bracing would require further analysis before construction.

## Complete Calculations

[View the complete handwritten structural analysis and dimensioned drawing (PDF)]({{ '/assets/Pratt_Truss_Analysis.pdf' | relative_url }})
