---
layout: project
title: Wind Turbine Blade Design
semester: senior fall
course: MAE 4300
description: Design Project for MAE 4300, designing a 6" turbine blade for a 3-blade turbine in a wind tunnel
technologies: [Python, 3D Printing, AutoCAD Fusion, BEM Theory]
image: /assets/images/turb.png
---
## Project Overview

For my senior Fluid Mechanics and Heat Transfer Laboratory (**MAE 4272**) capstone project, our four-person team designed, modeled, 3D-printed, and wind-tunnel tested a custom three-bladed horizontal-axis wind turbine (HAWT) rotor. Our goal was to maximize mechanical shaft power extraction across a prescribed Weibull wind speed distribution (<em>k</em> = 5, <em>c</em> = 5 m/s), targeting the peak energy-contributing wind speed of **5.35 m/s**, while adhering to strict geometric, material, and facility safety limits: a 6.0 in maximum blade span (0.18 m tip radius), under 2.0 in of downstream axial overhang, SLA Accura 25 flexural stress well below 55 MPa, and rotational speeds safely below the 3000 RPM ceiling.

## Design Process & Iteration

Using a MATLAB Blade Element Momentum (BEM) optimization script paired with 2D NACA 4412 XFOIL airfoil polars and 3D CAD lofting, we generated spanwise chord and twist distributions aggressively tapered toward the tip to minimize root bending stress during high-speed runaway. Our initial prototype (nicknamed the *"Drag Machine"*) failed to spin even above 8 m/s due to wake drag and flat root pitch angles. Diagnosing these losses led to three targeted geometric revisions: thinning the trailing edge to cut profile drag, increasing the root pitch angle to prevent root stall and improve startup torque, and expanding the blade planform area to increase lift. Structural analysis confirmed a peak bending stress of **3.22 MPa** under a 10 m/s runaway gust (factor of safety = 17.1).

<figure style="text-align: center; margin: 1.5rem 0;">
  <img src="{{ '/assets/images/initial-vs-final-cad.png' | relative_url }}" alt="Side-by-side CAD comparison of initial Drag Machine and final Team 173 wind turbine blade" style="max-width: 100%; height: auto;">
  <figcaption><strong>Figure 1:</strong> Evolution from our initial drag-dominated prototype (left) to the optimized, aggressively tapered final Team 173 rotor (right).</figcaption>
</figure>

## Testing Summary & Key Results

We evaluated the final rotor in the "Big Blue" subsonic wind tunnel across mean freestream velocities from **3.91 m/s to 5.58 m/s**, sweeping a magnetic-particle brake monotonically upward from free-spin to aerodynamic stall while logging Pitot-static velocity, shaft RPM, and torque. The blades ran safely up to **2379 RPM** without structural issues and reached a peak power of **1.57 W at 5.58 m/s (1279 RPM)**, yielding a Weibull-weighted expected power of 0.70 W and outperforming a benchmark reference rotor (Lab 4 Blade 7) by **2.5×** at ∼5 m/s. Normalizing the data into dimensionless power coefficient (<em>C<sub>p</sub></em>) and tip-speed ratio (λ) curves revealed peak efficiency (<em>C<sub>p,max</sub></em> = 0.152) at λ ≈ 4.3–4.8 compared to our idealized BEM target (λ = 7), highlighting how bearing friction, 3D tip losses, and low-RPM stall affect small-scale rotors:

<div style="display: flex; justify-content: center; align-items: center; gap: 2.5rem; flex-wrap: wrap; margin: 1.25rem 0; font-family: Georgia, 'Times New Roman', serif; font-size: 1.1rem;">
  <div style="display: inline-flex; align-items: center; gap: 0.45rem;">
    <span><em>C<sub>p</sub></em> =</span>
    <span style="display: inline-flex; flex-direction: column; align-items: center; text-align: center;">
      <span style="border-bottom: 1px solid currentColor; padding: 0 0.35rem 0.15rem;"><em>P</em></span>
      <span style="padding: 0.15rem 0.35rem 0;">½ ρ <em>A</em> <em>U</em><sub>∞</sub><sup>3</sup></span>
    </span>
  </div>
  <div style="display: inline-flex; align-items: center; gap: 0.45rem;">
    <span>λ =</span>
    <span style="display: inline-flex; flex-direction: column; align-items: center; text-align: center;">
      <span style="border-bottom: 1px solid currentColor; padding: 0 0.35rem 0.15rem;">ω <em>R</em></span>
      <span style="padding: 0.15rem 0.35rem 0;"><em>U</em><sub>∞</sub></span>
    </span>
  </div>
</div>

<figure style="text-align: center; margin: 1.5rem 0;">
  <img src="{{ '/assets/images/power-curves-and-blade7.png' | relative_url }}" alt="Experimental power curves across wind speeds and comparison against Lab 4 Blade 7" style="max-width: 100%; height: auto;">
  <figcaption><strong>Figure 2:</strong> Experimental shaft power vs. rotation rate across tested wind speeds (left) and benchmark comparison against Lab 4 reference Blade 7 (right).</figcaption>
</figure>

## My Contribution

<ul>
  <li><strong>Role & Responsibilities:</strong> I led the testing data collection and processing, assisted with the CAD work, and co-authored the final technical report and in-lab presentation.</li>
</ul>

## Final Technical Report

<object data="{{ '/assets/4272-Final-Report.pdf' | relative_url }}" type="application/pdf" width="100%" height="680px" style="border: 1px solid #d0d7de; border-radius: 6px;">
  <p>Your browser does not support inline PDFs. <a href="{{ '/assets/docs/4272-Final-Report.pdf' | relative_url }}">Download the Final Report (PDF)</a>.</p>
</object>
