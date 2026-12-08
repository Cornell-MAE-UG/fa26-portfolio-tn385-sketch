---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies: [MATLAB, python]
image: assets/images/automobile_ac_system_diagram.jpg
---


## Objective

I had to redesign a car air-conditioning system to run on R-1234yf instead of R-134a. The new system has to give the same 6.50 kW of cooling at the same evaporator and condenser temperatures. I needed to find the new operating conditions and performance, then figure out which parts of the system would have to change.

## 1. System description and assumptions

The system is a vapor-compression refrigeration cycle:

- **1 → 2, Compressor:** raises the vapor to the condenser pressure (work input)
- **2 → 3, Condenser:** rejects heat and condenses the refrigerant to saturated liquid
- **3 → 4, Expansion valve:** drops the pressure at constant enthalpy
- **4 → 1, Evaporator:** absorbs heat from the cabin and boils the refrigerant to saturated vapor

Assumptions for both refrigerants:

- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated liquid leaves the condenser (zero liquid subcooling).
- The expansion valve is isenthalpic: h₄ = h₃.
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

## 2. Fixed design requirements

| Parameter | Specified value |
|---|---|
| Evaporator cooling capacity (Q̇ₑ) | **6.50 kW** |
| Evaporator saturation temperature (Tₑ) | **5 °C** |
| Condenser saturation temperature (T꜀) | **50 °C** |
| Compressor inlet superheat | **0 K** (saturated vapor) |
| Condenser outlet subcooling | **0 K** (saturated liquid) |
| Compressor isentropic efficiency (η꜀) | **0.75** |
| Expansion valve | **Isenthalpic** (h₄ = h₃) |

## 3. R-134a baseline: supplied operating conditions and results

These values were given in the project handout.

### Saturation pressures

- P₁ = P₄ = Psat(5 °C) = **3.626 bar absolute**
- P₂ = P₃ = Psat(50 °C) = **13.189 bar absolute**

### R-134a state properties

| State | Description | P (bar) | h (kJ/kg) |
|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.626 | 250.665 |
| 2s | Ideal compressor outlet | 13.189 | 277.33 |
| 2 | Actual compressor outlet | 13.189 | 286.22 |
| 3 | Saturated liquid, condenser outlet | 13.189 | 121.465 |
| 4 | Expansion valve outlet (x₄ = 0.329) | 3.626 | 121.465 |

At state 1, s₁ = 0.91595 kJ/(kg·K) and v₁ = 0.05625 m³/kg.

### R-134a performance calculations

- qₑ = h₁ − h₄ = 250.665 − 121.465 = **129.20 kJ/kg**
- ṁ = Q̇ₑ / qₑ = 6.50 / 129.20 = **0.05031 kg/s**
- h₂ = h₁ + (h₂ₛ − h₁) / η꜀ = 250.665 + (277.33 − 250.665) / 0.75 = **286.22 kJ/kg**
- Ẇ꜀ = ṁ (h₂ − h₁) = **1.79 kW**
- COP = Q̇ₑ / Ẇ꜀ = **3.63**
- Q̇꜀ = Q̇ₑ + Ẇ꜀ = **8.29 kW**
- V̇₁ = ṁ v₁ = (0.05031)(0.05625) = 0.002830 m³/s = **10.19 m³/h**
- rₚ = P₂ / P₁ = 13.189 / 3.626 = **3.64**

### R-134a baseline summary

| Quantity | R-134a result |
|---|---|
| Evaporator pressure (bar absolute) | 3.626 |
| Condenser pressure (bar absolute) | 13.189 |
| Refrigeration effect (kJ/kg) | 129.20 |
| Refrigerant mass flow rate (kg/s) | 0.05031 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 |
| Compressor power (kW) | 1.79 |
| Cooling COP | 3.63 |
| Condenser heat rejection (kW) | 8.29 |
| Compressor inlet volume flow (m³/h) | 10.19 |
| Compressor pressure ratio | 3.64 |

## 4. Student assignment: redesign using R-1234yf

These are the rows I used from the supplied R-1234yf saturated-temperature table. Both temperatures are listed directly, so no interpolation was needed for them:

| T (°C) | P (bar) | h liquid (kJ/kg) | h vapor (kJ/kg) | s liquid (kJ/kg·K) | s vapor (kJ/kg·K) |
|---|---|---|---|---|---|
| 5 | 3.731 | 206.51 | 366.52 | 1.0234 | 1.5987 |
| 50 | 13.023 | 269.85 | 391.98 | 1.2312 | 1.6092 |

### Part A: Determine the R-1234yf operating pressures

#### 1. From the R-1234yf saturated-temperature table, determine the evaporator pressure at 5 °C.

- P₁ = P₄ = Psat(5 °C) = **3.731 bar absolute**

#### 2. Determine the condenser pressure at 50 °C.

- P₂ = P₃ = Psat(50 °C) = **13.023 bar absolute**

#### 3. Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio.

- rₚ = P₂ / P₁ = 13.023 / 3.731 = **3.49**

The R-134a pressure ratio was 3.64, so R-1234yf is **4.1% lower**.

### Part B: Determine the four thermodynamic states

#### 1. State 1: Determine h₁, s₁, and v₁ for saturated R-1234yf vapor at 5 °C.

- h₁ = **366.52 kJ/kg**
- s₁ = **1.5987 kJ/(kg·K)**
- v₁ = **0.048235 m³/kg**

#### 2. State 3: Determine h₃ for saturated R-1234yf liquid at 50 °C.

- h₃ = **269.85 kJ/kg**

#### 3. State 4: Apply the isenthalpic expansion-valve relation, h₄ = h₃. Determine the quality x₄ at the evaporator pressure.

- h₄ = h₃ = **269.85 kJ/kg**
- x₄ = (h₄ − h liquid) / (h vapor − h liquid) = (269.85 − 206.51) / (366.52 − 206.51) = **0.396**

#### 4. State 2s: At the condenser pressure, use s₂ₛ = s₁ to determine the isentropic compressor discharge enthalpy h₂ₛ. Check whether this state is in the superheated region or inside the saturation dome.

Here s₂ₛ = s₁ = 1.5987 kJ/kg·K. That is less than the saturated vapor entropy at 50 °C (1.6092), so state 2s is **inside the saturation dome**. I interpolated using quality instead of the superheated table:

- x₂ₛ = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.972**
- h₂ₛ = 269.85 + 0.9722 (391.98 − 269.85) = **388.59 kJ/kg**

#### 5. State 2: Use the specified compressor isentropic efficiency of 0.75 to determine the actual discharge enthalpy h₂.

Solving η꜀ = (h₂ₛ − h₁) / (h₂ − h₁) for h₂:

- h₂ = h₁ + (h₂ₛ − h₁) / η꜀ = 366.52 + (388.59 − 366.52) / 0.75 = **395.94 kJ/kg**

This is above 391.98 kJ/kg, so the actual outlet is superheated. In the 13 bar superheated table (close enough to 13.023 bar), h = 392.0 kJ/kg at 50 °C and 398.3 kJ/kg at 55 °C. Interpolating for temperature:

- T₂ = 50 + 5 (395.94 − 392.0) / (398.3 − 392.0) = **53.1 °C**

### Part C: Calculate R-1234yf system performance

#### 1. Refrigeration effect

- qₑ = h₁ − h₄ = 366.52 − 269.85 = **96.67 kJ/kg**

#### 2. Required refrigerant mass flow rate

- ṁ = Q̇ₑ / qₑ = 6.50 / 96.67 = **0.06724 kg/s**

#### 3. Compressor power

- Ẇ꜀ = ṁ (h₂ − h₁) = 0.06724 (395.94 − 366.52) = 1.978 kW ≈ **1.98 kW**

#### 4. Cooling COP

- COP = Q̇ₑ / Ẇ꜀ = 6.50 / 1.978 = **3.29**

#### 5. Condenser heat-rejection rate

- Q̇꜀ = Q̇ₑ + Ẇ꜀ = 6.50 + 1.98 = **8.48 kW**

#### 6. Compressor inlet volumetric flow rate

- V̇₁ = ṁ v₁ = (0.06724)(0.048235) = 0.003243 m³/s = **11.68 m³/h**

### Part D: Evaluate the conversion

#### 1. How much does the required refrigerant mass flow rate change (in percent)?

It increases **33.7%**, from 0.05031 to 0.06724 kg/s. Each kilogram of R-1234yf absorbs about 25% less heat (96.67 vs. 129.20 kJ/kg), so more of it has to circulate.

#### 2. How much does the compressor inlet volumetric flow rate change (in percent)?

It increases **14.6%**, from 10.19 to 11.68 m³/h. This is less than the mass flow increase because R-1234yf vapor is denser (v₁ = 0.048235 vs. 0.05625 m³/kg).

#### 3. If compressor speed and volumetric efficiency remain unchanged, what change in compressor displacement would be required to maintain the same cooling capacity?

At the same speed and volumetric efficiency, displacement scales with volume flow:

- V(d,yf) / V(d,134a) = V̇₁(yf) / V̇₁(134a) = 11.68 / 10.19 = **1.146**

The compressor needs **14.6% more displacement**.

#### 4. How does compressor power change?

It increases **10.6%**, from 1.79 to 1.98 kW. Each kilogram takes less work to compress (29.42 vs. 35.56 kJ/kg), but the higher mass flow outweighs that.

#### 5. How does the cooling COP change?

It drops **9.4%**, from 3.63 to 3.29, because the cooling is the same but the compressor uses more power.

#### 6. How does the condenser heat-rejection requirement change?

It increases **2.3%**, from 8.29 to 8.48 kW. The extra 0.19 kW is the added compressor power.

#### 7. Which operating pressures change, and by how much?

Both change slightly. The evaporator pressure rises **0.105 bar (+2.9%)** and the condenser pressure drops **0.166 bar (−1.3%)**.

#### 8. Based on your calculations, explain why changing refrigerant may require changes to the compressor and expansion valve even when the cooling capacity and evaporator temperature are unchanged.

Keeping the same cooling capacity and temperatures doesn't keep the same flow. The flow depends on each refrigerant's properties.

- **Compressor:** It moves a fixed volume per revolution. The original one would only move enough R-1234yf for about 5.7 kW of cooling (6.50 / 1.146), so it needs more displacement or a higher speed.
- **Expansion valve:** It has to pass 33.7% more mass with a slightly smaller pressure drop pushing it through (9.29 bar instead of 9.56 bar). The original valve would be too restrictive, so it needs a larger opening.

## 5. Required submission

### 1. The R-1234yf pressure calculations

| Quantity | Result |
|---|---|
| Evaporator pressure | 3.731 bar absolute |
| Condenser pressure | 13.023 bar absolute |
| Pressure ratio | 3.49 |

The work is in Section 4, Part A.

### 2. A complete R-1234yf state table

| State | Description | P (bar) | T (°C) | h (kJ/kg) | Other properties |
|---|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.731 | 5 | 366.52 | s = 1.5987 kJ/kg·K, v = 0.048235 m³/kg |
| 2s | Two-phase, ideal compressor outlet | 13.023 | 50 | 388.59 | s = 1.5987 kJ/kg·K, x = 0.972 |
| 2 | Superheated vapor, actual compressor outlet | 13.023 | 53.1 | 395.94 | |
| 3 | Saturated liquid, condenser outlet | 13.023 | 50 | 269.85 | |
| 4 | Two-phase, valve outlet | 3.731 | 5 | 269.85 | x = 0.396 |

![R-1234yf pressure-enthalpy diagram]({{ "/assets/images/r1234yf-ph-diagram.png" | relative_url }}){: style="width: 100%; max-width: 700px"}

### 3. The R-1234yf mass-flow, compressor-power, COP, condenser-heat-rejection, and compressor-inlet-volume-flow calculations

| Quantity | Result |
|---|---|
| Mass flow rate | 0.06724 kg/s |
| Compressor power | 1.98 kW |
| Cooling COP | 3.29 |
| Condenser heat rejection | 8.48 kW |
| Compressor inlet volume flow | 11.68 m³/h |

The work is in Section 4, Part C.

### 4. A comparison table containing all R-134a and R-1234yf performance quantities

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | **+33.7%** |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | not comparable* |
| Compressor power (kW) | 1.79 | 1.98 | **+10.6%** |
| Cooling COP | 3.63 | 3.29 | **−9.4%** |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | **+14.6%** |

\*The two refrigerants' tables use different zero points for enthalpy, so only differences in h can be compared.

### 5. A brief engineering discussion of the changes required to convert the system

Converting to R-1234yf isn't a drop-in swap, even though the pressures are almost the same. To keep 6.50 kW of cooling, I would change:

- **Compressor:** increase displacement by 14.6%
- **Expansion valve:** resize it for 33.7% more mass flow
- **Condenser:** check that it can reject 2.3% more heat, which is probably within its existing margin

The main cost is efficiency, since the system needs 10.6% more compressor power for the same cooling. This is a simplified comparison: a real system would also have pressure losses, superheat, subcooling, and a condenser temperature that changes with airflow and outside temperature.

## 6. Equations summary

- qₑ = h₁ − h₄ = h₁ − h₃
- ṁ = Q̇ₑ / qₑ
- s₂ₛ = s₁, P₂ₛ = P₂
- η꜀ = (h₂ₛ − h₁) / (h₂ − h₁)
- Ẇ꜀ = ṁ (h₂ − h₁)
- COP = Q̇ₑ / Ẇ꜀
- Q̇꜀ = Q̇ₑ + Ẇ꜀
- V̇₁ = ṁ v₁
- rₚ = P₂ / P₁
- h₄ = h₃

## Where I got my numbers from

- R-134a baseline and design requirements: MAE 2210 Automobile Air-Conditioning System project handout.
- R-1234yf properties: supplied MAE 2210 R-1234yf property tables (saturation data from the 2025 ASHRAE Handbook—Fundamentals, superheated data from Chemours Opteon YF).
- Saturation dome in the diagram: plotted with [CoolProp](http://www.coolprop.org/).
