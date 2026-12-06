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

All designs are statically determinate and rigid, since each one satisfied m + r = 2j$$

![Pratt-4 sketch]({{ "/assets/images/Pratt4.jpeg" | relative_url }})

![Pratt-6 sketch]({{ "/assets/images/Pratt6.jpeg" | relative_url }})

![Warren-4 sketch]({{ "/assets/images/Warren4.jpeg" | relative_url }})

![Warren-6 sketch]({{ "/assets/images/Warren6.jpeg" | relative_url }})

**Pratt truss** In a Pratt truss, the diagonals are in tension and the short verticals are in compression. This works well because buckling strength drops with shorter members.

**P<sub>cr</sub> = px<sup>2</sup>EI/L^2**

The longer members in tension can't buckle, so their only limitation is yield FOS.

**Truss Comparison**
Some common truss designs include Warren, Pratt, K Truss, and Howe. I selected Pratt and Warren for this analysis. These are two of the most common truss bridge designs and have notable variance in geometry. This allows for the comparison of member orientation. Pratt has diagonals in tension and verticals in compression,so the longer members can’t buckle. Warren on the other hand, has no verticals and fewer members/joints total. This means there's less total material and weight is reduced. However, Warren has long diagonals in compression, which might cause buckling under less load. 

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

**Materials considered:**//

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

![Pratt-4 Force Calculations]({{ "/assets/images/MOJ-Table ex.png" | relative_url }})


## 5. Sizing Method

Using the stress and Euler's buckling equations, I was able to set limits on what each member's required area (A_req = 2F/yield stress) and I (I_req = 2FL^2/pi^2E) based on it's internal force.\

I then used an online catalog of round tubes to pick the lightest tube that satisfied our requirements for each type of member. This gave A_actual and I_actual values. I then calculated each members stress, yield FOS, critical buckling load, buckling FOS, and mass.\

By dictating the maximum area and I values needed for each member type, I filtered for the smallest allowable area and I in our table of sizes. This automatically selects the sizing option that saves the most weight while still maintaining the FOS=2 requirement.\

Member Chart Pratt-4:
![Member Chart Pratt-4]({{ "/assets/images/Member Chart P4.png" | relative_url }})
Member Chart Pratt-6:
![Member Chart Pratt-6]({{ "/assets/images/Member Chart P6.png" | relative_url }})
Member Chart Warren-4:
![Member Chart Warren-4]({{ "/assets/images/Member Chart W4.png" | relative_url }})
Member Chart Warren-6:
![Member Chart Warren-6]({{ "/assets/images/Member Chart W6.png" | relative_url }})

Sizing Chart Pratt-4:
![Sizing Chart Pratt-4]({{ "/assets/images/Sizing Chart P4.png" | relative_url }})


## 6. Height Study

Using one design (Pratt 4 Cell in steel), I examined the total mass, min yield FOS, min buckling FOS, and tube sizes when h is set to 2, 2.5, and 3.

Example Height Study Chart: Pratt-4 h=2.0
![Example Height Study Chart]({{ "/assets/images/P4 Height Study Steel.png" | relative_url }})

By comparing the results of 4 cell Pratt with h=2,2.5, and 3, I was able to determine that h=2 minimized truss weight while maintaining system requiements. I stuck with h=2 for the rest of the analysis. 


## 7. Design and Material Comparison

To compare the 4 design options (Pratt 4 cell, Pratt 6 cell, Warren 4 cell, Warren 6 cell), set h=2 since that minimizes total mass. Then compare 4 designs using each material. This allowed me to find the optimal configuration for both steel and aluminum, and evaluate the 2.\


Using steel, the Pratt 6 cell design was the best, with m=145.8 kg and buckling FOS = 2.48
![P-6 Steel Chart]({{ "/assets/images/P6 Steel.png" | relative_url }})

Using aluminum, the Pratt 4 cell design was the best, with m=61.7 kg and buckling FOS = 2.13
![P-4 Aluminum Chart]({{ "/assets/images/P4 Aluminum.png" | relative_url }})

Comparing all 8 of the material, design combinations, Pratt 4 cell with aluminum was the best.

## 8. Final verification: Self weight, Deflection 
**Incorperating Weight of Members**
Now that I decided on geometry, design, and material, I was able to account for the weight of members. The total mass of the system is 61.68 kg which contributes 0.303 kN weight to each truss. I then distributed the added weight over the members relatively to how much load they held. The previous total load was 15kN on each truss, so the 0.303 kN addition resulted in a 2% increase. To account for this I multiplied the internal force of each member by 1.02.

**Deflection**

I now had to ensure that the selected design had a midpoint deflection under 25mm using the formula deflection = FfL/AE. I redrew the FBD for the Pratt 4 cell configuration, this time adding a downward 1 kN force on joint C, and the corresponding 0.5 kN upward reactions. Then using the method of joints, I determined the f value for each member. I added these to the google sheets chart and calculated the total deflection at point C to be 14.47 mm. Because of the symmetry of the system, Point C deflects the most and is therefore the only point that needs verification. 

Meathod of Joints to determine f:
![Deflection MOJ]({{ "/assets/images/Deflection MOJ.jpeg" | relative_url }})
f and FfL/EA calculations: 
![FfL/AE Calcs]({{ "/assets/images/FfLAE Calcs.png" | relative_url }})


## 9. Final design Drawing

Final design is a 4 cell Pratt truss that spans 12m long x 2m wide. Member cross sections are circular and hollow. Bottom Chord, vertical, and diagonal members have diameters of 21.3 cm, and 2.3 cm thickness. Top chord and end post members have diameeters of 76.1 cm with 2.6 cm thickness.
Cross Section Design:
![Cross Section]({{ "/assets/images/Cross Section.png" | relative_url }})\

**Final Design Drawing:**
![Final Design]({{ "/assets/images/Final Design P4.png" | relative_url }})


## 10. Limitations and Future Work

One major limitation with my meathodology was that I didn't optimize every member's sizing. I categorized top chord, diagonals, etc and found sizing based on groups, however if instead I found the smallest allowable size for each member I could've decreased total mass. I also made a few critical assumptions like evenly distributed loads and no shear stress in pins. If I were to expand on this project I would further address these problems as well as test more truss designs and materials. 
