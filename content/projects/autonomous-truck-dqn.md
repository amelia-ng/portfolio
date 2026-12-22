---
title: "Deep Reinforcement Learning for Long-Range Autonomous Trucks"
date: 2026-12-11T01:00:00Z
image: /images/post/truck-dqn.png
categories: ["Reinforcement Learning", "Autonomous Driving", "AI"]
featured: true
draft: false
project_link: "https://github.com/amelia-ng/autonomous-truck-dqn"
description: "Simulated the long-range perception errors published in Torc Robotics' 2026 TruckDrive paper, then trained and evaluated DQN agents that drive an autonomous truck on the highway under those errors."
key_achievements:
  - "Built a range-dependent perception error model (detection probability and position noise) from the [TruckDrive](https://torc-ai.github.io/TruckDrive/) paper's LiDAR, camera and fusion results."
  - "Trained masked Double DQN agents in a custom highway simulator and compared them with a rule-based IDM + MOBIL baseline across sensing ranges from 100 m to 400 m."
  - "Built an uncertainty-aware ensemble of 7 Double DQNs with randomized priors that falls back to a cautious policy when its members disagree."
---
