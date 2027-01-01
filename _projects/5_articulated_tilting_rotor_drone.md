---
layout: page
title: Articulated drone with tilting rotors
importance: 5
category: work
tags: [Control]
---

<!-- Add your description below this line. -->

A drone whose rotors can tilt can direct its thrust independently of its body orientation, which a conventional quadrotor cannot do. In this project I designed, controlled and evaluated an articulated drone with tilting rotors.

I derived the equations of motion of the drone, both with and without the propeller and motor dynamics, and designed a tracking controller using feedback linearization. I then simulated the drone and evaluated its performance in a pre-designed environment.


<div class="row justify-content-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    <video src="{{ "assets/video/articulated_drone_comparison.mp4" | relative_url }}" class="img-fluid rounded z-depth-1" autoplay loop muted playsinline></video>
  </div>
</div>
<div class="caption">
  Simulated articulated drone compared with a conventional design.
</div>
