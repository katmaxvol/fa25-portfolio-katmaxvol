---
layout: project
title: Wind Turbine Blade Design
semester: senior fall
course: MAE 4300
description: Design Project for MAE 4300, designing a 6" turbine blade for a 3-blade turbine in a wind tunnel
technologies: [Python, 3D Printing, Elbow Grease]
image: /assets/images/turb.png
---

## Overview & Design Iteration

For my senior Fluid Mechanics and Heat Transfer Laboratory (**MAE 4272**) capstone design project, my team designed, modeled, 3D-printed, and experimentally tested a custom three-bladed horizontal-axis wind turbine rotor constrained to a **3000 RPM** structural limit. Using a MATLAB-based Blade Element Momentum (BEM) optimization script paired with CAD modeling, we developed spanwise chord and twist distributions to maximize aerodynamic power extraction across low-to-moderate tunnel wind speeds.

After an initial prototype proved overly drag-dominated (our *"Drag Machine"*), we diagnosed its aerodynamic losses and executed three targeted geometric redesigns:

* **Trailing-Edge Refinement:** Thinned the trailing edge to minimize wake drag.
* **Root Pitch Optimization:** Increased the root pitch angle to prevent root stall and improve startup torque.
* **Planform Expansion:** Expanded the blade planform surface area to increase lift generation.

<!-- Replace paths below with your actual portfolio image paths -->
<figure>
  <img src="/assets/images/wind-turbine/initial-vs-final-cad.png" alt="Comparison of initial and final wind turbine blade CAD models">
  <figcaption><strong>Figure 1:</strong> Evolution from the initial drag-dominated prototype (left) to the optimized, twisted, and tapered final rotor geometry (right).</figcaption>
</figure>

---

## Experimental Testing & Performance Results

We evaluated the final rotor in a subsonic wind tunnel across mean flow speeds from **3.9 m/s to 5.6 m/s**, sweeping magnetic brake torque from unloaded free-spin down to aerodynamic stall while logging Pitot-static velocity, rotation rate, and shaft torque. 

The redesigned blades remained structurally intact across all runs (peaking at **2379 RPM** free-spin) and achieved a maximum shaft power of **1.57 W at 5.6 m/s (1279 RPM)** and **0.99 W at 5.1 m/s (1187 RPM)**. At ~5 m/s, our custom rotor outperformed a benchmark tapered, twisted, and cambered reference blade from an earlier lab by **2.4× (+144%)**, and even exceeded the benchmark's peak power when tested at a lower **4.6 m/s** wind speed.

<figure>
  <img src="/assets/images/wind-turbine/blade7-comparison.png" alt="Power curve comparison between our final blade and Lab 4 Blade 7">
  <figcaption><strong>Figure 2:</strong> Experimental shaft power vs. rotation rate comparing our final rotor against the Lab 4 reference rotor (Blade 7) at ~5 m/s.</figcaption>
</figure>

---

## Engineering Analysis & Key Takeaways

Normalizing the experimental data into dimensionless power coefficient ($C_p$) and tip-speed ratio ($\lambda$) curves revealed that peak aerodynamic efficiency ($C_{p,\text{max}} = 0.152$) occurred consistently at **$\lambda \approx 4.3\text{–}4.8$**, roughly 35% lower than our idealized BEM design target of $\lambda = 7$:

$$C_p = \frac{P_{\text{shaft}}}{\frac{1}{2}\rho A V^3}, \qquad \lambda = \frac{\omega R}{V}$$

Through torque–speed diagnostics, we identified two primary drivers behind this shift:

1. **Bearing Friction:** High static bearing friction delayed self-starting at low wind speeds and reduced net shaft power relative to idealized predictions.
2. **Low-RPM Stall:** Heavy brake loads pushed local angles of attack past critical limits, causing abrupt flow separation and power drop-offs below 1150 RPM.

This project strengthened my end-to-end engineering workflow—connecting aerodynamic theory, computational blade optimization, rapid CAD/3D-printing iteration, and rigorous experimental data normalization.

---

## Project Deliverables

* [In-Lab Presentation Slides (PDF)](/assets/docs/wind-turbine-presentation.pdf)
* [Final Technical Report (PDF)](/assets/docs/wind-turbine-report.pdf) *(Coming Soon)*
