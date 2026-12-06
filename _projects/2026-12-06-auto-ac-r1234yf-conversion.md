---
layout: project
title: "Automobile A/C Refrigerant Conversion: R-134a to R-1234yf"
description: "Thermodynamic redesign and performance comparison of a 6.50 kW vapor-compression automotive air-conditioning cycle."
technologies: ["Thermodynamics", "Vapor-Compression Cycles", "ASHRAE Property Tables"]
image: "/assets/images/Screenshot%202026-12-06%20175750.png"
imagealt: "ENGRD 2210 HW"
featured: true
---

## Overview

This project evaluates converting an automobile vapor-compression air-conditioning system from R-134a to R-1234yf while holding the evaporator cooling capacity (**6.50 kW**), evaporator temperature (**5°C**), condenser temperature (**50°C**), and compressor isentropic efficiency (**75%**) constant.

![Cycle Schematic](/sp26-portfolio-yy2375/assets/images/Screenshot%202026-12-06%20173753.png)

---

## Pressures, States & Performance Calculations

![R-1234yf Calculations Parts A–C](/sp26-portfolio-yy2375/assets/images/parta-c.jpg)

![R-1234yf Calculations Part D](/sp26-portfolio-yy2375/assets/images/partd.jpg)

![R-1234yf State Table](/sp26-portfolio-yy2375/assets/images/Screenshot%202026-12-06%20172430.png)

---

## R-134a vs. R-1234yf Comparison

![Performance Comparison Table](/sp26-portfolio-yy2375/assets/images/Screenshot%202026-12-06%20172323.png)

---

## Engineering Discussion

* **Compressor:** Even with a 4.0% lower pressure ratio, R-1234yf's lower refrigeration effect requires **33.7% more mass flow** and **14.6% more suction volumetric flow**. At fixed speed and volumetric efficiency, compressor displacement must increase by **14.6%**, and shaft power rises by **10.5%** (reducing COP<sub>R</sub> by **9.5%**).
* **Expansion valve:** The valve must pass **33.7% more mass flow** across a slightly smaller pressure drop (9.29 bar vs. 9.56 bar) with a higher flash-gas quality (x<sub>4</sub> = 0.396 vs. 0.329), requiring orifice resizing or recalibration.
* **Condenser:** Heat rejection increases by **2.3%** (+0.19 kW) due to the added compressor work.
