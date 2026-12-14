---
title: fasta_backend
parent: fasta_slam
nav_order: 3
has_children: true
permalink: /fasta_slam/fasta_backend/
---

# fasta_backend

Pose-graph backend (GTSAM iSAM2) on top of a LiDAR-inertial odometry frontend (`fasta_frontend` or
Point-LIO). It removes the frontend's drift and produces the maps:

| Mode | What it does |
|---|---|
| **mapping** | selects keyframes, closes loops, optimizes the trajectory, builds the 3D map and the 2D occupancy grid, saves them |
| **localization** | freezes a saved map and tracks the robot in it by registering scans against the map; finds the pose from scratch with global relocalization |

![Backend output](../../assets/images/fasta_slam/rviz_mapping_final.png)

## Run

```bash
ros2 launch fasta_bringup fasta_slam.launch.py                     # mapping, with fasta_frontend
ros2 launch fasta_bringup fasta_slam.launch.py mode:=localization map_dir:=/path/to/map
ros2 launch fasta_backend backend.launch.py config:=/path/to/backend.yaml   # backend alone
```

## Subscribed topics

| Topic | Type | Notes |
|---|---|---|
| `odom_topic` (`/frontend/odom`) | `nav_msgs/Odometry` | body pose in the frontend's fixed frame; any rate (interpolated) |
| `cloud_topic` (`/frontend/cloud_body`) | `sensor_msgs/PointCloud2` | motion-corrected scan **in the body frame** |
| `constraint_topic` (`/frontend/scan_constraint`) | `fasta_msgs/ScanConstraint` | fasta_frontend only: LiDAR information, wheel displacement, gravity direction |
| `/initialpose` | `geometry_msgs/PoseWithCovarianceStamped` | localization: pose in `map` (RViz **2D Pose Estimate**) |

## Published topics

| Topic | Type | Notes |
|---|---|---|
| `/backend/odometry` | `nav_msgs/Odometry` | frontend odometry corrected into `map`, at `odom_publish_rate`; in localization with covariance |
| `/backend/path` | `nav_msgs/Path` | optimized keyframe trajectory (transient local) |
| `/backend/map` | `sensor_msgs/PointCloud2` | 3D map from the optimized keyframes (transient local, only when subscribed) |
| `/backend/grid_map` | `nav_msgs/OccupancyGrid` | 2D occupancy grid for Nav2 (transient local, only when subscribed) |
| `/backend/loop_closures` | `visualization_msgs/MarkerArray` | accepted loop edges |
| `/backend/localization_status` | `fasta_msgs/LocalizationStatus` | mode, state, last registration, pose with covariance |
| `/backend/wheel_scale` | `fasta_msgs/WheelScale` | wheel scale estimated in the graph (fasta_frontend + wheels) |

## Services

| Service | Type | Effect |
|---|---|---|
| `~/save_map` | `std_srvs/Trigger` | write the map directory (`map.pcd`, `poses_tum.txt`, `grid_map.*`, `keyframes/`), see [Maps](maps.html) |
| `~/save_grid_map` | `std_srvs/Trigger` | write only `grid_map.pgm` / `grid_map.yaml` |
| `~/load_map` | `fasta_msgs/LoadMap` | load a map directory and switch to localization |
| `~/start_localization` | `std_srvs/Trigger` | freeze the current map and localize in it from the current pose |
| `~/start_mapping` | `std_srvs/Trigger` | resume mapping from the localized pose (extends the loaded map) |
| `~/relocalize` | `std_srvs/Trigger` | global relocalization, see [Global localization](global_localization.html) |

`~` is the node name, `/fasta_backend`.

## TF

| Transform | Notes |
|---|---|
| `map_frame → odom_frame` (`map → camera_init`, or `map → odom` on a robot) | drift correction; with the frontend's `odom → base_link` this gives the full tree |

## Pages

| Page | |
|---|---|
| [Mapping](mapping.html) | keyframes, loop closure, wheel factors, gravity prior, 3D map |
| [Grid mapping](grid_mapping.html) | 2D occupancy grid for Nav2 |
| [Localization](localization.html) | tracking in a saved map, initial pose, states |
| [Global localization](global_localization.html) | relocalization without an initial pose |
| [Maps](maps.html) | saving, loading, extending; the map directory format |
| [Parameters](parameters.html) | every parameter with default and description |
