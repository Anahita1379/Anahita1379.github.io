---
layout: page
title: Hardware implementation of Control Barrier Functions
importance: 4
category: work
tags: [Control, Hardware]
---

<!-- Add your description below this line. -->

Control Barrier Functions (CBFs) keep a robot safe by constraining its controller so it cannot enter unsafe states. In this project I studied standard and higher-order CBFs on robotic systems of increasing complexity.

I first applied standard CBFs to simple systems and compared exponential, quadratic and cubic higher-order CBFs on more complex ones. I then used them for obstacle avoidance on a quadrotor in high-fidelity simulation, and finally deployed the controllers on a quadruped robot to validate them on hardware.

<div class="row justify-content-center">
  <div class="col-sm-5 mt-3 mt-md-0">
    <video src="{{ "assets/video/quadruped_obstacles.mp4" | relative_url }}" class="img-fluid rounded z-depth-1" autoplay loop muted playsinline></video>
  </div>
</div>
<div class="caption">
  Quadruped avoiding obstacles with a higher-order CBF controller.
</div>

<div class="row justify-content-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    <video src="{{ "assets/video/quadrotor_exponential_cbf.mp4" | relative_url }}" class="img-fluid rounded z-depth-1" autoplay loop muted playsinline></video>
  </div>
</div>
<div class="caption">
  Quadrotor high-fidelity simulation with an exponential CBF.
</div>
