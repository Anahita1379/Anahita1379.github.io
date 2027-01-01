---
layout: page
title: "Thermal Camera: Shoreline and Surf-Zone Segmentation"
importance: 3
category: work
tags: [Machine Learning]
---

<!-- Add your description below this line. -->


Thermal cameras let us observe the environment in conditions where ordinary RGB cameras fail, such as rain, haze and at night. We use thermal imagery to train a water segmentation model, but a model trained in one set of conditions often struggles when the environment changes. This project aimed to make thermal water segmentation more robust and to detect the surf zone.

I investigated improvements to an existing thermal water segmentation model using online learning and self-supervised adaptation. I designed and implemented a surf-zone detection algorithm based on shoreline features extracted from thermal imagery, and extended the training pipeline to handle multi-class surf-zone segmentation.
