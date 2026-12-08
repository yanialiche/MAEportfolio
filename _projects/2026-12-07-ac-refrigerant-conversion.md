---
layout: project
title: Automobile Air Conditioning
description: R-134a to R-1234yf conversion
technologies: [Thermodynamics, Refrigeration]
image: /assets/images/thermo/page-1.png
imagealt: First page of the automotive air conditioning calculations
featured: true
hide_project_hero: true
---

This analysis evaluates how replacing R-134a with R-1234yf affects system performance at the same cooling capacity and evaporator and condenser temperatures.

**Given:** Q̇ₑ = 6.50 kW, Tₑ = 5 °C, T<sub>c</sub> = 50 °C, η<sub>c</sub> = 0.75.

## A. Operating pressures

From the R-1234yf saturation temperature table:

- P₁ = P₄ = P<sub>sat</sub>(5 °C) = **3.73075 bar absolute**
- P₂ = P₃ = P<sub>sat</sub>(50 °C) = **13.023 bar absolute**
- Pressure ratio = P₂ / P₁ = 13.023 / 3.73075 = **3.491**
- Change from R-134a = [(3.491 − 3.64) / 3.64] × 100 = **−4.1%**

## B. Thermodynamic states

**State 1 — Compressor inlet, saturated vapor at 5 °C**

- h₁ = h<sub>g</sub>(5 °C) = **366.52 kJ/kg**
- s₁ = s<sub>g</sub>(5 °C) = **1.5987 kJ/(kg·K)**
- v₁ = v<sub>g</sub>(5 °C) = **0.048235 m³/kg**

**State 3 — Condenser outlet, saturated liquid at 50 °C**

- h₃ = h<sub>f</sub>(50 °C) = **269.85 kJ/kg**

**State 4 — Expansion valve outlet**

- The valve is isenthalpic, so h₄ = h₃ = **269.85 kJ/kg**.
- At 5 °C, h<sub>f</sub> = 206.51 kJ/kg and h<sub>g</sub> = 366.52 kJ/kg. Since h<sub>f</sub> < h₄ < h<sub>g</sub>, the outlet is a liquid–vapor mixture.
- x₄ = (h₄ − h<sub>f</sub>) / (h<sub>g</sub> − h<sub>f</sub>) = (269.85 − 206.51) / (366.52 − 206.51) ≈ **0.3959**, or **39.6% vapor by mass**.

**State 2s — Isentropic compressor outlet**

- s<sub>2s</sub> = s₁ = 1.5987 kJ/(kg·K) and P<sub>2s</sub> = P₂ = 13.023 bar absolute.
- At 50 °C, s<sub>f</sub> = 1.2312 and s<sub>g</sub> = 1.6092 kJ/(kg·K). Since 1.2312 < 1.5987 < 1.6092, the state is a liquid–vapor mixture.
- x<sub>2s</sub> = (s<sub>2s</sub> − s<sub>f</sub>) / (s<sub>g</sub> − s<sub>f</sub>) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.9722**.
- h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub>(h<sub>g</sub> − h<sub>f</sub>) = 269.85 + 0.9722(391.98 − 269.85) = **388.59 kJ/kg**.

**State 2 — Actual compressor outlet**

- η<sub>c</sub> = (h<sub>2s</sub> − h₁) / (h₂ − h₁).
- h₂ = h₁ + (h<sub>2s</sub> − h₁) / η<sub>c</sub> = 366.52 + (388.59 − 366.52) / 0.75 = **395.94 kJ/kg**.
- At the condenser pressure, h₂ > h<sub>g</sub> = 391.98 kJ/kg, so the outlet is superheated vapor.

| State | Pressure (bar abs) | Temperature (°C) | Phase | h (kJ/kg) | s (kJ/(kg·K)) | v (m³/kg) | Quality |
|---|---:|---:|---|---:|---:|---:|---:|
| 1 | 3.73075 | 5 | Saturated vapor | 366.52 | 1.5987 | 0.048235 | 1 |
| 2s | 13.023 | 50 | Liquid–vapor mixture | 388.59 | 1.5987 | — | 0.9722 |
| 2 | 13.023 | Above 50 | Superheated vapor | 395.94 | — | — | — |
| 3 | 13.023 | 50 | Saturated liquid | 269.85 | — | — | 0 |
| 4 | 3.73075 | 5 | Liquid–vapor mixture | 269.85 | — | — | 0.3959 |

## C. R-1234yf performance

- **Refrigeration effect:** qₑ = h₁ − h₄ = 366.52 − 269.85 = **96.67 kJ/kg**.
- **Mass flow rate:** ṁ = Q̇ₑ / qₑ = 6.50 / 96.67 = **0.06724 kg/s**.
- **Compressor power:** Ẇ<sub>c</sub> = ṁ(h₂ − h₁) = (6.50 / 96.67)(395.94 − 366.52) ≈ **1.978 kW**.
- **Cooling COP:** COP<sub>R</sub> = Q̇ₑ / Ẇ<sub>c</sub> = 6.50 / 1.9784 ≈ **3.285**.
- **Condenser heat rejection:** Q̇<sub>c</sub> = Q̇ₑ + Ẇ<sub>c</sub> = 6.50 + 1.9784 ≈ **8.478 kW**.
- **Compressor inlet volume flow:** V̇₁ = ṁv₁ = (6.50 / 96.67)(0.048235) = **0.003243 m³/s**, or **11.676 m³/h**.

## D. Refrigerant comparison

Percent change = [(R-1234yf value − R-134a value) / R-134a value] × 100.

1. **Required mass flow rate:** [(0.06724 − 0.05031) / 0.05031] × 100 = **+33.7%**.
2. **Compressor inlet volume flow:** [(11.676 − 10.19) / 10.19] × 100 = **+14.6%**.
3. **Required compressor displacement:** V<sub>d,yf</sub> / V<sub>d,134a</sub> = 11.676 / 10.19 = **1.146**, or a **14.6% increase** at the same speed and volumetric efficiency.
4. **Compressor power:** [(1.978 − 1.79) / 1.79] × 100 = **+10.5%**.
5. **Cooling COP:** [(3.285 − 3.63) / 3.63] × 100 = **−9.5%**.
6. **Condenser heat rejection:** [(8.478 − 8.29) / 8.29] × 100 = **+2.3%**.
7. **Operating pressures**
   - Evaporator: 3.73075 − 3.626 = **+0.10475 bar**. Percent change = (0.10475 / 3.626) × 100 = **+2.89%**.
   - Condenser: 13.023 − 13.189 = **−0.166 bar**. Percent change = (−0.166 / 13.189) × 100 = **−1.26%**.
8. **Compressor and expansion valve:** R-1234yf takes in less heat per kilogram so maintaining the same cooling capacity calls for 33.7% more mass flow. Its compressor inlet volume flow is also 14.6% higher thus requiring greater compressor displacement if speed and volumetric efficiency remain constant. The expansion valve might even need resizing or adjustment to get around the higher mass flow and different refrigerant properties and pressures.

| Quantity | Unit | R-134a | R-1234yf | Change |
|---|---|---:|---:|---:|
| Cooling capacity | kW | 6.50 | 6.50 | 0% |
| Evaporator pressure | bar abs | 3.626 | 3.73075 | +2.89% |
| Condenser pressure | bar abs | 13.189 | 13.023 | −1.26% |
| Pressure ratio | — | 3.64 | 3.491 | −4.1% |
| Refrigeration effect | kJ/kg | 129.20 | 96.67 | −25.2% |
| Mass flow rate | kg/s | 0.05031 | 0.06724 | +33.7% |
| Compressor discharge enthalpy | kJ/kg | 286.22 | 395.94 | — |
| Compressor power | kW | 1.79 | 1.978 | +10.5% |
| Cooling COP | — | 3.63 | 3.285 | −9.5% |
| Condenser heat rejection | kW | 8.29 | 8.478 | +2.3% |
| Compressor inlet volume flow | m³/h | 10.19 | 11.676 | +14.6% |

[Download the original PDF]({{ '/assets/thermo-final-project.pdf' | relative_url }})
