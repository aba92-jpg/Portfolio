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
Midspan defleection: 14.5 mm \\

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

## 3. Loads, Supports, and Assumptions
## 4. Free-Body Diagrams and Member Forces
## 5. Sizing Method
## 6. Height Study
## 7. Design and Material Comparison
## 8. Final verification: Self weight, FOS, Deflection 
## 9. Final design Drawing
## 10. Limitations and Future Work

