---
title: fasta_slam
nav_order: 2
has_children: true
permalink: /fasta_slam/
---

# fasta_slam

**fasta_slam** is a ROS 2 (Humble, Jazzy) LiDAR-inertial SLAM and localization stack for ground robots. It
builds a 3D point cloud map and a 2D occupancy grid for Nav2, and later localizes the robot in the saved map.

![fasta_slam mapping in RViz](../assets/images/fasta_slam/rviz_mapping_final.png)
*Mapping the Isaac Sim warehouse twin: 3D map (coloured by height), occupancy grid, optimized trajectory
and the current scan.*

## Packages

| Package | What it does |
|---|---|
| [fasta_frontend](fasta_frontend/) | LiDAR-inertial odometry (iterated error-state Kalman filter, iVox map) at scan rate. Optionally uses **wheel odometry** to stay accurate in long corridors, estimates the wheel scale online and detects wheel slip. Publishes `odom → base_link`. |
| [fasta_backend](fasta_backend/) | Pose graph (GTSAM iSAM2): keyframes, **loop closure**, gravity prior, **3D map** and **2D occupancy grid**. In **localization** mode it registers scans against a frozen map; **global relocalization** finds the pose with no initial guess. Publishes `map → odom`. |
| [fasta_bringup](fasta_bringup.html) | One launch file and one parameter file for both nodes. |
| [fasta_msgs](fasta_msgs.html) | Messages and services: `ScanConstraint`, `RefereeState`, `WheelScale`, `LocalizationStatus`, `LoadMap`. |

## How the pieces fit

```mermaid
flowchart LR
  L[LiDAR<br/>PointCloud2] --> F
  I[IMU<br/>Imu] --> F
  W[Wheel odometry<br/>Odometry, optional] -.-> F
  F[fasta_frontend] -->|/frontend/odom<br/>/frontend/cloud_body<br/>/frontend/scan_constraint| B[fasta_backend]
  F -->|TF odom → base_link| TF((TF))
  B -->|TF map → odom| TF
  B -->|/backend/grid_map| N[Nav2]
  B -->|/backend/map, /backend/path<br/>/backend/odometry| R[RViz / your app]
  B -.->|/backend/wheel_scale| F
  M[(map directory<br/>map.pcd, grid_map, keyframes)] <-->|save_map / load_map| B
```

- The **frontend** gives smooth, high-rate odometry that drifts slowly.
- The **backend** removes the drift: in mapping mode by closing loops, in localization mode by matching scans
  against the saved map.
- A **map** is a directory: the 3D map (`map.pcd`), the 2D grid (`grid_map.pgm` / `.yaml`), the trajectory and
  the keyframe scans used for relocalization. See [Maps](fasta_backend/maps.html).

## Features

- Spinning and solid-state LiDARs with per-point time (Livox, Ouster, Velodyne, Hesai, Robosense).
- Wheel odometry as soft 3D kinematic constraints, with per-axis LiDAR/wheel arbitration and slip detection.
- Loop closure with two-stage GICP and robust kernels; degeneracy-aware odometry noise.
- Gravity prior: maps stay level over long runs.
- Rtabmap-style 2D occupancy grid with slope-aware ground segmentation and ray tracing, rebuilt after loop
  closures, saved as a Nav2 `map_server` map.
- Localization in a saved map with a fixed-lag smoother, `/initialpose`, and status reporting.
- Global relocalization (Scan Context place recognition + GICP verification) on request or at start-up.
- Map extension: resume mapping on top of a loaded map.
- Works with [Point-LIO](https://github.com/hku-mars/Point-LIO) as an alternative frontend.

## Results (Isaac Sim warehouse twin, 725 s route)

| | Value |
|---|---|
| Mapping trajectory error (ATE RMSE) | 0.09–0.11 m |
| Localization error in the saved map (ATE RMSE) | 0.13 m |
| Map height error (floor) | 0.06 m |
| Frontend time per scan | ~1 ms |
| Relocalization time, error | 0.8–1.2 s, < 5 cm |
