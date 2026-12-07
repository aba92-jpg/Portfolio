---
layout: project
title: Automobile Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic redesign of 6.5 kW A/C system for R-1234yf
technologies:
  - Thermodynamics
  - Google Sheets
featured: true   # change to true to always show this project on your home page
image: /assets/images/Thermo PP Chart.png

---

## 1. Objective

An automobile's air conditioning system designed for R-134a is being redesigned for R-1234yf. The redesigned system has the same evaporator cooling capacity while operating at the same evaporator temperature. The purpose of this project is to determine what changes when the refrigerant is swapped, even though the required cooling stays constant.

## 2. System Description and Assumptions

The system is an ideal cycle with processes: compressor (1-2), condenser (2-3), expansion valve (3-4), evaporator (4-1).

The design requirements are as follows:

**Evaporator cooling capacity:** 6.50 kW

**Evaporator saturation temperature:** 5°C 

**Condenser saturation temperature:** 50°C 

**Compressor inlet superheat:** 0K

**Condenser outlet subcooling:** 0K

**Compressor isentropic efficiency:** 0.75

**Expansion valve:** Isenthalpic

Assumptions: Steady state, negligible kinetic and potential energy changes, negligable pressure losses in heat exchangers

## Part A: Operating Pressures

Both heat exchangers operate on the saturation dome. Each pressure is the saturation pressure at its operating temperature.

**Evaporator Pressure:** P1 = Psat(5℃) = 3.73 bar	(from saturated-temperature table)

**Condenser Pressure:** P2 = Psat(50℃) = 13.02 bar	(from saturated-temperature table)

**Pressure ratio:** r = P2/P1 = 13.02/3.73 = 3.49

**Comparison:** R-134a r = 3.64 so R-1234yf is about 4.1% lower 


## Part B: Thermodynamic States

**State 1:** saturated vapor at 5°C (read from saturated table) 

h1= 366.52 kJ/kg, s1=1.5987 kJ/kg, v1 = 0.0482 m^3/kg


**State 3:** saturated liquid at 50°C

h3=269.85 kJ/kg

**State 4:** Expansion valve outlet 

h4= 269.85 kJ/kg and x4= h4-hf/hg-hf so x4=0.396

**State 2s:** isentropic compressor outlet 

s2s = s1 = 1.5987 kJ/kg*K at P2 = 13.02 bar.
At 50°C, sg = 1.6092 kJ/kgK. Since s2s is between sg and sf state 2s is a mixture. Interpolate with hg and hf to find h2s = 388.59 kJ/kg

**State 2:** actual compressor outlet

Using the equation efficiency = h2s-h1/h2-h1... h2 = 395.94kJ/kg


**Thermodynamic State Table:**
![Thermo State Table]({{ "/assets/images/Thermo PP State Table.png" | relative_url }})

## Part C: Calculate R-1234yf system performance

Refrigeration effect: qe= h1-h4= **96.67 kJ/kg** 

Mass flow rate: m = Qe/qe = 6.5/96.67 = **0.0672 kg/s** 

Compressor power = mass flow rate(h2-h1) = **1.978 kW** 

Cooling COP = Qe/Wc = **3.286**
Condenser heat rejection rate = Qe + Wc = **8.478 kW**

Compressor inlet volumetric flow rate = mass flow rate * v = **11.66 m^3/hr** 


## Part D: Comparison 

R-1234yf vs R-134a result comarisons: 

![Thermo Comparison Table]({{ "/assets/images/Thermo PP Chart.png" | relative_url }})

Note: Questions 1,2 and 4-7 are answered by the percent changes in the table above. 
**3.** Compressor displacement: Compressor inlet volume flow is V1 = ηvVdN. Since speed and volumetric efficiency are the same for both refrigerants, they cancel and Vd,yf/Vd,134a=V1,yf/V1=1.144. This means there's a 14.4% increase required to maintain the same cooling capacity.

**8.** Engineering Discussion: 

R-1234yf absorbs less heat per kg than R-134a (25.2% less), partly because more if it becomes vapor across the expansion valve. To deliver the same 6.5 kW it needs 33.6% more mass flow. The compressor has to move move mass so it needs larger displacement and in turn uses more power. The expansion valve also has to pass 33.6% more mass, so it likely needs a larger opeening. 

