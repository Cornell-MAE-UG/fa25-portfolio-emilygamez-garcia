---
layout: project
title: MAE4272 - Blade Design Project
description: Final project for fluids and heat transfer lab course
image: /assets/images/powercurve.jpg
---


The wind turbine blade design project tasked my group to design a small turbine blade to perform under geometric, material, and equipment constraints. We decided to design a blade that would generate more power than the most optimal blade, Blade 7, that we had worked with throughout the semester. Having been provided with the detailed geometry of Blade 7 in earlier labs, we applied the same length, pitch distribution, and chord distribution to a different blade profile. We chose NACA 6409 for our design because its thinner and more cambered cross-section gave us a better lift-to-drag coefficient than that of NACA 4412, the profile of Blade 7. We created a MATLAB script to confirm our proposed design would not exceed the flexural strength limit of 55 MPa imposed by Accura 25, the intended material for our blade.

We tested our turbine’s performance for a speed range of 2m/s-6m/s determined by a given velocity distribution and known Blade 7 performance data. At each speed, we incrementally increased the voltage of the torque brake our turbine was mounted on until it came to a stop. By recording metrics like power and rotation rate at each increment for a variety of speeds, we were able to generate power curves that showed our blade produced its most power, 2.0252 W, while rotating at 2719.7 RPM under wind speeds of 6 m/s. When compared to Blade 7 and other blade designs from class, our design greatly outperformed the rest under 5 m/s wind speeds as seen in the image above. 

My unique contributions included completing the structural analysis of our design under our initial desired testing conditions by applying blade element momentum theory. As well as writing and revising our experimental protocol to ensure we used our limited lab time effectively.
   
<img src="images/powercurve.jpg" alt="Project photo" width="500">
