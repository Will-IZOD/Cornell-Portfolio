---
title: "Automobile Air-Conditioning System Redesign"
description: "Analysis of an automotive refrigeration system converting from R-134a to R-1234yf."
technologies: [Thermodynamics, Refrigeration]
featured: true
---

## Project Overview

This project evaluates the thermodynamic effects of replacing R-134a with R-1234yf in an automobile air-conditioning system while maintaining the same cooling capacity and operating temperatures.

## Operating Conditions

- Cooling capacity: 6.50 kW
- Evaporator temperature: 5°C
- Condenser temperature: 50°C
- Compressor isentropic efficiency: 75%

## Performance Comparison

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Evaporator pressure (bar abs.) | 3.626 | 3.73 | +2.87% |
| Condenser pressure (bar abs.) | 13.189 | 13.02 | -1.28% |
| Pressure ratio | 3.64 | 3.49 | -4.12% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor power (kW) | 1.79 | 2.0158 | +12.61% |
| Cooling COP | 3.63 | 3.2244 | -11.17% |
| Condenser heat rejection (kW) | 8.29 | 8.516 | +2.73% |
| Volumetric flow rate (m³/h) | 10.19 | 11.667 | +14.49% |

## Engineering Conclusion

R-1234yf requires a higher mass flow rate to maintain the same cooling capacity. Compressor displacement must increase by 14.49% at constant rotational speed and volumetric efficiency, and the expansion valve may require resizing to accommodate the increased mass flow rate and different operating pressures.

## Complete Calculations

[View the complete thermodynamic analysis (PDF)]({{ '/assets/MAE2210%20Thermo%20Portfolio%20Project.pdf' | relative_url }})
