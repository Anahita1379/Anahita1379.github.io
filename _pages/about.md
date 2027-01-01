---
layout: about
title: about
permalink: /
subtitle: PhD student, <a href="https://www.caltech.edu/">California Institute of Technology</a>

profile:
  align: right
  image: profile_photo.jpg # from IMG_5412.jpg (metadata removed)
  image_circular: false # crops the image to make it circular

selected_papers: false # hidden for now; set to true to list papers marked selected={true}
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I am a PhD student at the California Institute of Technology (Caltech). My research spans robotics, control, perception and computer vision.

I received my M.S. in Mechanical Engineering from Caltech and my B.S. in Electrical Engineering and Computer Engineering from the University of Minnesota.

My current work focuses on long-range 6-DoF pose estimation for autonomous racing: estimating the position and heading of an opponent race car from the car's front and rear cameras, fast enough to run on board. I also study how teams of AI agents can support research and engineering, from processing data to training models.

<h2 class="mt-5 mb-3" style="clear: both;">Projects</h2>

<div class="projects">
  <div class="row row-cols-1 row-cols-md-3">
    {% assign sorted_projects = site.projects | sort: "importance" %}
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

<h2 class="mt-5 mb-3">Publications</h2>

Manuscripts under review. Details will be added after publication.
