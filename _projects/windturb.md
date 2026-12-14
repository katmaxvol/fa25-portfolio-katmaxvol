---
layout: project
title: Wind Turbine Blade Design
semester: senior fall
course: MAE 4300
description: Design Project for MAE 4300, designing a 6" turbine blade for a 3-blade turbine in a wind tunnel
technologies: [Python, 3D Printing, Elbow Grease]
image: /assets/images/turb.png
---
## Project Overview
For my senior Fluid Mechanics and Heat Transfer Laboratory (**MAE 4272**) capstone project, our four-person team designed, modeled, 3D-printed, and wind-tunnel tested a custom three-bladed horizontal-axis wind turbine (HAWT) rotor[cite: 35]. Our goal was to maximize mechanical shaft power extraction across a prescribed Weibull wind speed distribution ($k = 5$, $c = 5\text{ m/s}$)—targeting the peak energy-contributing wind speed of **$5.35\text{ m/s}$**—while adhering to strict geometric, material, and facility safety limits: a $6.0\text{ in}$ maximum blade span ($0.18\text{ m}$ tip radius), under $2.0\text{ in}$ of downstream axial overhang, SLA Accura 25 flexural stress well below $55\text{ MPa}$, and rotational speeds safely below the $3000\text{ RPM}$ ceiling[cite: 35, 36].

## Design Process & Iteration
Using a MATLAB Blade Element Momentum (BEM) optimization script paired with 2D NACA 4412 XFOIL airfoil polars and 3D CAD lofting, we generated spanwise chord and twist distributions aggressively tapered toward the tip to minimize root bending stress during high-speed runaway[cite: 35, 37]. Our initial prototype (nicknamed the *"Drag Machine"*) failed to spin even above $8\text{ m/s}$ due to wake drag and flat root angles[cite: 37]. Diagnosing these losses led to three targeted geometric revisions: thinning the trailing edge to cut profile drag, increasing the root pitch angle to prevent root stall and improve startup torque, and expanding the blade planform area to increase lift[cite: 35, 37]. Structural analysis confirmed a peak bending stress of **$3.22\text{ MPa}$** under a $10\text{ m/s}$ runaway gust (factor of safety $= 17.1$)[cite: 36, 38].

<figure>
  <img src="/assets/images/initial-vs-final-cad.png" alt="Side-by-side CAD comparison of initial Drag Machine and final Team 173 wind turbine blade">
  <figcaption><strong>Figure 1:</strong> Evolution from our initial drag-dominated prototype (left) to the optimized, aggressively tapered final Team 173 rotor (right).</figcaption>
</figure>

## Testing Summary & Key Results
We evaluated the final rotor in the "Big Blue" subsonic wind tunnel across mean freestream velocities from **$3.91\text{ m/s}$ to $5.58\text{ m/s}$**, sweeping a magnetic-particle brake monotonically upward from free-spin to aerodynamic stall while logging Pitot-static velocity, shaft RPM, and torque[cite: 35, 39]. The blades ran safely up to **$2379\text{ RPM}$** without structural issues and reached a peak power of **$1.57\text{ W}$ at $5.58\text{ m/s}$ ($1279\text{ RPM}$)**—yielding a Weibull-weighted expected power of $0.70\text{ W}$ and outperforming a benchmark reference rotor (Lab 4 Blade 7) by **$2.5\times$** at $\sim 5\text{ m/s}$[cite: 35]. Normalizing the data into dimensionless $C_p$–$\lambda$ curves showed peak efficiency ($C_{p,\max} = 0.152$) at $\lambda \approx 4.3\text{–}4.8$ compared to our idealized BEM target ($\lambda = 7$), highlighting how bearing friction, 3D tip losses, and low-RPM stall affect small-scale rotors[cite: 35, 41].

<figure>
  <img src="/assets/images/power-curves-and-blade7.png" alt="Experimental power curves across wind speeds and comparison against Lab 4 Blade 7">
  <figcaption><strong>Figure 2:</strong> Experimental shaft power vs. rotation rate across tested wind speeds (left) and benchmark comparison against Lab 4 reference Blade 7 (right).</figcaption>
</figure>

## My Contribution
* **[Edit to match your exact role, e.g.]:** I led the **[MATLAB BEM aerodynamic modeling / CAD lofting & structural verification / wind-tunnel testing & Python/MATLAB data analysis]**, developing **[the radial twist/chord optimization and stress calculations / the experimental brake-sweep protocol and dimensionless $C_p$–$\lambda$ performance visualizations]**, and co-authored the final technical report and in-lab presentation.

## Final Technical Report

<iframe src="/assets/4272-Final-Report.pdf" width="100%" height="650px" style="border: 1px solid #ccc; border-radius: 6px;">
  <p>Your browser does not support embedded PDFs. <a href="/assets/4272-Final-Report.pdf">Download the Final Report (PDF)</a>.</p>
</iframe>

