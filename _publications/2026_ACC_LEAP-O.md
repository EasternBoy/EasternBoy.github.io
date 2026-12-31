---
title: "LEAP-O: Learning to Predict Dynamic Obstacles for Safe Trajectory Planning"
collection: publications
category: conferences
permalink: /publication/2026_ACC_LEAP-O
excerpt: ''
date: 2026-05-26
venue: 'American Control Conference (ACC)'
paperurl: 'https://ieeexplore.ieee.org/document/11615361'
---

**Binh Nguyen**, Truong X. Nghiem, Linh Nguyen, Hung M. La, and Thang Nguyen

LEAP-O helps a robot plan a detour when a moving obstacle comes within sensor range. A recurrent neural network learns how the obstacle moves from recent observations. A Gaussian process uses that prediction as its mean and estimates the uncertainty in the obstacle's future positions. The robot updates its route at each step to stay clear of the regions the obstacle is likely to occupy.

In a simulation with an obstacle moving in a circle, LEAP-O and a constant-mean Gaussian process had the same prediction error at step 10. LEAP-O had lower error at all four later steps reported in the paper.

[Read the paper on IEEE Xplore]({{ page.paperurl }}) · [View the simulations]({{ site.baseurl }}{% link _portfolio/portfolio-0_LEAP-O.md %}#simulations) · [Source code](https://github.com/EasternBoy/DDDynObs)
