---
title: "LEAP-O: Learning to Predict Dynamic Obstacles for Safe Trajectory Planning"
excerpt: '<img src="/images/paper_abstract/LEAP-O-multiple.gif" width="460" loading="lazy" alt="LEAP-O guides a robot around two moving obstacles">'
collection: portfolio
---

When two obstacles cross a robot's path, the robot has to decide when to leave its route and when to return. **LEAP-O** learns how each obstacle moves from the positions the robot observes within sensor range. The robot can then plan a detour without knowing either obstacle's route in advance.

[ACC 2026 publication]({{ site.baseurl }}{% link _publications/2026_ACC_LEAP-O.md %}) · [Julia simulation code](https://github.com/EasternBoy/DDDynObs)

## Simulations

The red rectangle is the robot. The yellow area shows its 20 m detection range. As each blue obstacle enters that range, orange boxes show where it may move next. The green line shows the robot's current plan and the solid red line traces its actual path.

### Two obstacles cross the route

One obstacle follows a circular path while the other moves straight down. The robot steers below the dashed reference line to pass the first obstacle, then crosses back above it as the second moves past.

<p align="center">
  <img src="{{ '/images/paper_abstract/LEAP-O-multiple.gif' | relative_url }}" width="640" alt="The robot makes an S-shaped detour around two obstacles approaching from opposite sides.">
</p>

### An obstacle follows a sine wave

The obstacle moves toward the robot while weaving across the reference line. The robot takes a wider detour below the obstacle, then turns back toward its original route.

<p align="center">
  <img src="{{ '/images/paper_abstract/LEAP-O-sine.gif' | relative_url }}" width="760" loading="lazy" alt="The robot turns downward to pass a weaving obstacle and returns toward the dashed line.">
</p>

## How LEAP-O plans a detour

At each update, a recurrent neural network (RNN) predicts how far an obstacle will move in each direction. These predictions supply the mean of a Gaussian process (GP), which estimates how uncertain the forecast is. The planner uses a 95% confidence region for each predicted position and accounts for the size of both the robot and the obstacle.

The robot plans eight steps ahead, executes the first control action, and replans with new measurements every 0.1 seconds.

## Prediction accuracy

In a separate simulation, a single obstacle moved in a circle. At step 40, adding the RNN reduced the root mean square error in the obstacle's predicted position from **2.10 m to 0.27 m**. The table shows the error over the eight-step forecast at each time reported in Table I of the paper.

| Time step | Constant-mean GP | LEAP-O (GP + RNN) |
|----------:|-----------------:|------------------:|
| 10 | 0.74 m | 0.74 m |
| 20 | 1.66 m | 0.41 m |
| 30 | 1.06 m | 0.46 m |
| 40 | 2.10 m | 0.27 m |
| 50 | 0.53 m | 0.24 m |
