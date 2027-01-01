---
layout: page
title: Indy Autonomous Challenge
importance: 2
img: assets/img/IMG_6328.jpg
category: work
tags: [Machine Learning]
---

<!-- Add your description below this line. -->

The Indy Autonomous Challenge races full-size autonomous cars at high speed, where the car has to know where its opponents are long before they are close. I work on perception for the AV-24 racecar, currently focused on cameras: detecting other vehicles and estimating their pose from monocular images.

I develop a lightweight pose estimator that works at long range and is fast enough for high-speed racing, and I evaluate and improve it on both simulated and real-world racing footage. The camera-derived pose estimates are integrated into the AV-24's perception and vehicle-tracking system.

Cameras are one part of the picture. I am extending this work to other sensing modes, including lidar-camera fusion and potentially radar.


<div class="row justify-content-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/IMG_6328.jpg" title="Race car" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  The AV-24 autonomous racecar.
</div>

<div class="row justify-content-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% comment %} Pit-lane video, hidden until it may be shown. To bring it back, delete the "Coming soon" box below and the two comment tags around the video line.
    <video src="{{ "assets/video/race_cars_pit_lane.mp4" | relative_url }}" class="img-fluid rounded z-depth-1" autoplay loop muted playsinline></video>
    {% endcomment %}
    <div class="rounded z-depth-1 d-flex align-items-center justify-content-center" style="aspect-ratio: 16 / 9; border: 1px dashed var(--global-divider-color); color: var(--global-text-color-light); font-size: 1.25rem;">Coming soon</div>
  </div>
</div>
<div class="caption">
  Race cars in the pit lane.
</div>

<div class="row justify-content-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% comment %} Rear-camera tracking video, hidden until it may be shown. To bring it back, delete the "Coming soon" box below and the two comment tags around the video line.
    <video src="{{ "assets/video/rear_pose_tracking.mp4" | relative_url }}" class="img-fluid rounded z-depth-1" autoplay loop muted playsinline></video>
    {% endcomment %}
    <div class="rounded z-depth-1 d-flex align-items-center justify-content-center" style="aspect-ratio: 16 / 9; border: 1px dashed var(--global-divider-color); color: var(--global-text-color-light); font-size: 1.25rem;">Coming soon</div>
  </div>
</div>
<div class="caption">
  Tracking an opponent car from the rear camera.
</div>
