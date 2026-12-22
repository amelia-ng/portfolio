---
title: "Multi-modal Drone Detection Using Integrated Computer Vision and Neural Networks"
date: 2026-12-11T00:00:00Z
image: /images/post/mm-drone.png
categories: ["Computer Vision", "Deep Learning", "AI"]
featured: true
draft: false
project_link: "https://github.com/amelia-ng/mm-drone"
description: "Detected drones by combining visible video, thermal infrared video and audio: fine-tuned YOLO11s detectors for both cameras, trained audio classifiers on log-Mel spectrograms, and fused all three with late fusion."
key_achievements:
  - "Fusing the three sensors raised clip-level macro-F1 from 0.915 (best single camera) to 0.995 and detected every drone in the test set."
  - "Frozen PANNs CNN14 audio model with a logistic-regression head reached F1 0.975, beating the published baseline of 0.932."
  - "YOLO11s camera detectors matched the published YOLOv2 baseline and improved infrared F1 on distant drones from 0.618 to 0.774."
---
