---
layout: project
title: Pedestrian Truss Bridge Design
description: Lightweight 12m pin-jointed truss bridge
technologies:
  - Statics
  - Google Sheets
featured: true   # change to true to always show this project on your home page
image: /assets/images/spaceship-design.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---


## 1. Executive Summary and Objectives

This project for my statics course asks for the design of a lightweight pedestrian truss bridge across a narrow gorge. The goal is a pin jointed truss that safely carries the required pedestrian load while using as little material as possible.

| Parameter | Requirement |
| --- | --- | 
| Span | 12 m |
| Truss height | 2.0 - 3.0 m |
|Bridge width | 2.0 m (two identical side trusses) |
| Minimum factor of safety | 2.0 |
|Maximum vertical deflection | 25mm |
| Supports | Pin and roller |
| Other| Rigid, symmetric, straight members, self-weight included |

**Approach**

I compared four truss layouts (Pratt and Warren, each with 4 and 6 pannels), solved for the member forces using the meathod of joints, and sized each member group with the lightest standard round tube that met a factor of safety of 2 against both yield and buckling. I then ran a height study for both A36 steel and 6061-T6 aluminum, and checked the vertical defleection of the final design while factoring the self weight of the bridge.

**Final Design**

A 4-panel Pratt truss with inclined end posts, 2.0 m tall, built from 6061-T6 aluminum round tubes.


Material:	6061-T6 aluminum \\
Total Mass:	61.683 \\
Minimum yield FOS:	3.820 \\
Minimum buckling FOS:	2.086 \\
Midspan defleection: 14.5 mm 

This was the lightest of the 8 design and material combinations I considered, at less than half the steel design (145.8 kg).

## 2. Truss Options Considered

I compared two common bridge truss types, Pratt and Warren, each with two panel counts. This gave me 4 canidate designs.

| Design | Panels | Panel length | Members | Joints |
|---|---|---|---|---|
| Pratt-4 | 4 | 3 m | 13 | 8 |
| Pratt-6 | 6 | 2 m | 21 | 12 |
| Warren-4 | 4 | 3 m | 15 | 9 |
| Warren-6 | 6 | 2 m | 23 | 13 |

All designs are statically determinate and rigid, since each one satisfied $$m + r = 2j$$

![Pratt-4 sketch]({{ "/assets/images/Pratt4.jpeg" | relative_url }})

![Pratt-6 sketch]({{ "/assets/images/Pratt6.jpeg" | relative_url }})

![Warren-4 sketch]({{ "/assets/images/Warren4.jpeg" | relative_url }})

![Warren-6 sketch]({{ "/assets/images/Warren6.jpeg" | relative_url }})

**Pratt truss** In a Pratt truss, the diagonals are in tension and the short verticals are in compression. This works well because buckling strength drops with shorter members.

**P<sub>cr</sub> = pi^2EI/L^2**

The longer members in tension can't buckle, so their only limitation is yield FOS.

**Truss Comparison**
Some common truss designs include Warren, Pratt, K Truss, and Howe. I selected Pratt and Warren for this analysis. These are two of the most common truss bridge designs and have notable variance in geometry. This allows for the comparison of member orientation. Pratt has diagonals in tension and verticals in compression. The longer members can’t buckle. Warren on the other hand, has no verticals and fewer members/joints total. This means there's less total material and weight is reduced. However, warren has long diagonals in compression, which might cause buckling under less load. 

**Designs not considered:**
- **Warren with verticals:** Extremely similar geometry to Pratt.
- **Howe truss:** Long diagonals in compression are a poor fit for desiging against buckling.

## 3. Loads, Supports, and Assumptions

**Loads.** The 30kN pedestrian load is shared equally by each side of the bridge. Therefor, both trusses carry 15kN. This is distributed, so inner pins carry 2x the weight compared to outer ones.

| Design | Interior joint load | End joint load |
| --- | --- | ---|
| 4 panels | 3.75 kN | 1.875 kN | 
| 6 panels | 2.5 kN | 1.225 kN |

**Supports.** Pin support on the left and roller support on the right. Using equilibrium equations I found that each reaction carries a vertical 7.5 kN. The horizontal reaction at the pin is 0.

**Materials considered:**
| Material | Yield strength | Elastic modules | Density |
|---|---|---|---|
| A36 steel | 250 Mpa | 200 Gpa | 7860 kg/m^3  |
|6061-T6 aluminum | 240 Mpa | 70 Gpa | 2710 kg/m^3 |
## 4. Free-Body Diagrams and Member Forces

I solved the designs using the meathod of joints. I wrote member forces in terms of variables like truss height, cell number, and member length for the later analysis. 

![Method of Joints Pratt-4]({{ "/assets/images/MOJ-P4.jpeg" | relative_url }})
![Method of Joints Pratt-6]({{ "/assets/images/MOJ-P6.jpeg" | relative_url }})
![Method of Joints Warren-4]({{ "/assets/images/MOJ-W4.jpeg" | relative_url }})
![Method of Joints Warren-6]({{ "/assets/images/MOJ-W6.jpeg" | relative_url }})


## 5. Sizing Method
## 6. Height Study
## 7. Design and Material Comparison
## 8. Final verification: Self weight, FOS, Deflection 
## 9. Final design Drawing
## 10. Limitations and Future Work

