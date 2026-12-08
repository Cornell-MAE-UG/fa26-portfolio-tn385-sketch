---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies: [thermo, githubpages]
image: assets/images/automobile_ac_system_diagram.jpg
---

## Here are my assumptions

It's a Steady-state operation, so the mass flow rate is the same through every component. Then also there are no pressure losses in the evaporator, condenser, or lines, so P1 = P4 and P2 = P3. And then Saturated vapor leaves the evaporator (state 1) and saturated liquid leaves the condenser (state 3). Isenthalpic, so h₄ = h₃ for the expansion valve. Also adiabatic with an isentropic efficiency of 0.75.
Delta KE and Delta PE are negligible. Compressor speed and volumetric efficiency are the same for both refrigerants (used for the displacement comparison).

## Student assignment

Values from the R-1234yf saturated-temperature table (f = saturated liquid, g = saturated vapor):

| T (°C) | P (bar) | v_g (m³/kg) | h_f (kJ/kg) | h_g (kJ/kg) | s_f (kJ/kg·K) | s_g (kJ/kg·K) |
|---|---|---|---|---|---|---|
| 5 | 3.731 | 0.048235 | 206.51 | 366.52 | 1.0234 | 1.5987 |
| 50 | 13.023 | 0.01318 | 269.85 | 391.98 | 1.2312 | 1.6092 |

### Part A

#### 1.

The refrigerant is saturated in the evaporator, so we use the temperature and do it like so: 

- P₁ = P₄ = Psat(5 °C) = **3.731 bar absolute**

#### 2.

- P<sub>2<sub> = P<sub>3<sub> = Psat(50 °C) = **13.023 bar absolute**

#### 3.

- r<sub>p<sub> = P<sub>2<sub> / P<sub>1<sub>
- r<sub>p<sub> = 13.023 bar / 3.731 bar = **3.49**

Compared with R-134a (r<sub>p<sub> = 3.64):

- (3.49 − 3.64) / 3.64 × 100% = **−4.1%**

### Part B:

#### 1. State 1

Saturated vapor, so I used the g values at 5 °C:

- h<sub>1<sub> = h_g = **366.52 kJ/kg**
- s<sub>1<sub> = s_g = **1.5987 kJ/(kg·K)**
- v<sub>1<sub> = v_g = **0.048235 m³/kg**

#### 2. State 3

Saturated liquid, so I used the f value at 50 °C:

- h<sub>3<sub> = h_f = **269.85 kJ/kg**

#### 3. State 4
- h<sub>4<sub> = h<sub>3<sub> = **269.85 kJ/kg**

This is between h_f and h_g at 5 °C, so state 4 is a two-phase mixture:

- x<sub>4<sub> = (h<sub>4<sub> − h_f) / (h_g − h_f)
- x<sub>4<sub> = (269.85 − 206.51) / (366.52 − 206.51)
- x<sub>4<sub> = 63.34 / 160.01 = **0.396**

#### 4. State 2s

First I checked the phase at 13.023 bar:

- s<sub>2s<sub> = s<sub>1<sub> = 1.5987 kJ/(kg·K)
- s_f = 1.2312 and s_g = 1.6092 kJ/(kg·K) at 50 °C

Since s_f < s<sub>2s<sub> < s_g, state 2s is **inside the saturation dome**. I interpolated between saturated liquid and vapor instead of using the superheated table:

- x<sub>2s<sub> = (s<sub>2s<sub> − s_f) / (s_g − s_f)
- x<sub>2s<sub> = (1.5987 − 1.2312) / (1.6092 − 1.2312)
- x<sub>2s<sub> = 0.3675 / 0.3780 = **0.9722**

Then I used the quality to find the enthalpy:

- h<sub>2s<sub> = h_f + x<sub>2s<sub> (h_g − h_f)
- h<sub>2s<sub> = 269.85 + 0.9722 (391.98 − 269.85) = 388.587 ≈ **388.59 kJ/kg**

#### 5. State 2
- η<sub>c<sub> = (h₂ₛ − h₁) / (h₂ − h₁)
- h₂ = h₁ + (h₂ₛ − h₁) / η꜀
- h₂ = 366.52 + (388.587 − 366.52) / 0.75
- h₂ = 366.52 + 29.42 = **395.94 kJ/kg**

Since h₂ is greater than h_g = 391.98 kJ/kg at 13.023 bar, the actual outlet is **superheated**. To find its temperature, I interpolated in the 13 bar superheated table:

| T (°C) | h (kJ/kg) |
|---|---|
| 50 | 392.0 |
| **T₂** | **395.94** |
| 55 | 398.3 |

- T₂ = 50 + (55 − 50) (395.94 − 392.0) / (398.3 − 392.0)
- T₂ = 50 + 5 (3.94 / 6.3) = **53.1 °C**

### Part C:

#### 1.

- qₑ = h₁ − h₄
- qₑ = 366.52 − 269.85 = **96.67 kJ/kg**

#### 2.

- ṁ = Q̇ₑ / qₑ
- ṁ = 6.50 kW / 96.67 kJ/kg = **0.06724 kg/s**

#### 3.

- Ẇ꜀ = ṁ (h₂ − h₁)
- Ẇ꜀ = 0.06724 kg/s × (395.94 − 366.52) kJ/kg
- Ẇ꜀ = 0.06724 × 29.42 = 1.978 kW ≈ **1.98 kW**

#### 4.

- COP = Q̇ₑ / Ẇ꜀
- COP = 6.50 kW / 1.978 kW = **3.29**

#### 5.
- Q̇꜀ = Q̇ₑ + Ẇ꜀
- Q̇꜀ = 6.50 + 1.98 = **8.48 kW**

#### 6.

- V̇₁ = ṁ v₁
- V̇₁ = 0.06724 kg/s × 0.048235 m³/kg = 0.003243 m³/s
- V̇₁ = 0.003243 m³/s × 3600 s/h = **11.68 m³/h**

### Part D:

Every percent change is (R-1234yf − R-134a) / R-134a × 100%.

#### 1.

- (0.06724 − 0.05031) / 0.05031 × 100% = **+33.7%**

Each kilogram of R-1234yf absorbs about 25% less heat (96.67 vs. 129.20 kJ/kg), so more of it has to circulate.

#### 2.

- (11.68 − 10.19) / 10.19 × 100% = **+14.6%**

This is less than the mass flow increase because R-1234yf vapor is denser (v₁ = 0.048235 vs. 0.05625 m³/kg).

#### 3.

Since V̇₁ = ηᵥ V_d N, and ηᵥ and N are the same for both refrigerants, they cancel:

- V_d (R-1234yf) / V_d (R-134a) = V̇₁ (R-1234yf) / V̇₁ (R-134a)
- V_d (R-1234yf) / V_d (R-134a) = 11.68 / 10.19 = **1.146**

The compressor needs **14.6% more displacement**.

#### 4.

- (1.98 − 1.79) / 1.79 × 100% = **+10.6%**

Each kilogram takes less work to compress (29.42 vs. 35.56 kJ/kg), but the higher mass flow outweighs that.

#### 5.

- (3.29 − 3.63) / 3.63 × 100% = **−9.4%**

The cooling is the same, but the compressor uses more power.

#### 6.

- (8.48 − 8.29) / 8.29 × 100% = **+2.3%**

The extra 0.19 kW is the added compressor power.

#### 7.

Both change slightly:

- Evaporator: 3.731 − 3.626 = +0.105 bar, and 0.105 / 3.626 × 100% = **+2.9%**
- Condenser: 13.023 − 13.189 = −0.166 bar, and −0.166 / 13.189 × 100% = **−1.3%**

#### 8.

Keeping the same cooling capacity and temperatures doesn't keep the same flow. The flow depends on each refrigerant's properties.

**Compressor:** It moves a fixed volume per revolution. With the original compressor, the R-1234yf system would only produce:

- 6.50 kW / 1.146 = **5.67 kW**

That falls short of 6.50 kW, so it needs more displacement or a higher speed.

**Expansion valve:** It has to pass 33.7% more mass, but the pressure drop pushing it through is slightly smaller:

- R-134a: 13.189 − 3.626 = 9.56 bar
- R-1234yf: 13.023 − 3.731 = 9.29 bar

The original valve would be too restrictive, so it needs a larger opening.

## 5.

### 1.
Evaporator: **3.731 bar**. Condenser: **13.023 bar**. Pressure ratio: **3.49**. The work is in Part A above.

### 2.

| State | Description | P (bar) | T (°C) | h (kJ/kg) | Other properties |
|---|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.731 | 5 | 366.52 | s = 1.5987 kJ/(kg·K), v = 0.048235 m³/kg |
| 2s | Two-phase, ideal compressor outlet | 13.023 | 50 | 388.59 | s = 1.5987 kJ/(kg·K), x = 0.972 |
| 2 | Superheated vapor, actual compressor outlet | 13.023 | 53.1 | 395.94 | |
| 3 | Saturated liquid, condenser outlet | 13.023 | 50 | 269.85 | |
| 4 | Two-phase, valve outlet | 3.731 | 5 | 269.85 | x = 0.396 |

![R-1234yf pressure-enthalpy diagram]({{ "/assets/images/r1234yf-ph-diagram.png" | relative_url }}){: style="width: 100%; max-width: 700px"}

### 3.

The work is in Part C above, and the results are in the comparison table below.

### 4.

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

\*The two refrigerants' tables use different zero points for enthalpy, so only differences in h can be compared.

### 5.

Converting to R-1234yf is a lot of work even though the pressures are almost the same. To keep 6.50 kW of cooling, I would change the **Compressor** and increase displacement by 14.6%, the **Expansion valve** and resize it for 33.7% more mass flow, and the **Condenser** too so that I can check that it can reject 2.3% more heat.

The main cost is efficiency, since the system needs 10.6% more compressor power for the same cooling. This has a lot of assumptions though, because a real system would also have pressure losses, superheat, subcooling, and a condenser temperature that changes with airflow and outside temperature.
