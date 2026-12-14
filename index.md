---
title: Home
layout: home
nav_order: 1
---

# FASTA Robotics documentation

Technical documentation for the software developed by **FASTA Robotics**.

## fasta_slam

[fasta_slam](fasta_slam/) is our ROS 2 LiDAR-inertial SLAM and localization stack for ground robots. It
combines a fast LiDAR-inertial odometry frontend that can use wheel odometry, with a pose-graph backend that
builds a 3D point cloud map and a 2D occupancy grid for Nav2, closes loops, and localizes the robot in a
saved map, including global relocalization when the pose is unknown.

![fasta_slam building a map](assets/images/fasta_slam/rviz_mapping_final.png)

| Start here | |
|---|---|
| [Overview](fasta_slam/) | what fasta_slam does and how its packages fit together |
| [Getting started](fasta_slam/getting_started.html) | build it, run it on a bag, save a map and localize in it |
| [fasta_frontend](fasta_slam/fasta_frontend/) | LiDAR-inertial(-wheel) odometry |
| [fasta_backend](fasta_slam/fasta_backend/) | mapping, occupancy grid, localization, relocalization |
| [Troubleshooting](fasta_slam/troubleshooting.html) | symptoms, causes and fixes |
