---
title: Localization
parent: fasta_backend
grand_parent: fasta_slam
nav_order: 3
---

# Localization in a saved map
{: .no_toc }

1. TOC
{:toc}

In localization mode the map is frozen. Every `localization.keyframe.distance` (0.2 m), or every
`max_interval` (1 s) when standing still, the scan is registered against the map with GICP. The result is fused
with the frontend odometry in a fixed-lag smoother. Along a featureless corridor the registration is loose in
the corridor direction and the odometry leads there.

![Localization in RViz](../../assets/images/fasta_slam/rviz_localization.png)
*Localization in the saved map: the current scan (white) lies on the map; the path follows the robot.*

## Start

```bash
ros2 launch fasta_bringup fasta_slam.launch.py mode:=localization map_dir:=/path/to/map rviz:=true
```

or at runtime:

```bash
ros2 service call /fasta_backend/load_map fasta_msgs/srv/LoadMap "{map_dir: /path/to/map}"
ros2 service call /fasta_backend/start_localization std_srvs/srv/Trigger   # freeze the map being built
```

## Initial pose

| Source | How |
|---|---|
| `localization.initial_pose` | `[x, y, z, yaw]` in the map; default = map origin, i.e. where mapping started |
| RViz **2D Pose Estimate** | publishes `/initialpose`; always overrides |
| global relocalization | no guess needed, see [Global localization](global_localization.html) |

`localization.pose_frame` says whether these poses are of the `body` (IMU) or of the `base`
(`base_in_body`). From the guess, initialization searches ±`init_yaw_search_deg` (30°) and a few metres.

```bash
ros2 topic pub --once /initialpose geometry_msgs/msg/PoseWithCovarianceStamped \
  "{header: {frame_id: map}, pose: {pose: {position: {x: 12.0, y: 3.5}, orientation: {z: 0.707, w: 0.707}}}}"
```

## States

`/backend/localization_status` (`fasta_msgs/LocalizationStatus`):

| `state` | Meaning |
|---|---|
| 0 `WAITING_FOR_POSE` | no initial pose yet |
| 1 `INITIALIZING` | searching for the first registration around the guess |
| 2 `TRACKING` | registrations accepted; normal operation |
| 3 `LOST` | `lost_after` registrations in a row rejected: pose follows the odometry, wider re-acquisition |
| 4 `RELOCALIZING` | global relocalization running |

```
[fasta_backend]: Loaded /maps/kaleh/map.pcd: 184779 points (184779 after voxel) in 0.4 s
[fasta_backend]: Relocalization: 330 places from keyframe scans (0.1 s)
[fasta_backend]: Localization in /maps/kaleh from initial base pose [0.00 0.00 0.00 | yaw 0.0 deg]
[fasta_backend]: Localization started: INITIALIZING
[fasta_backend]: Localization: TRACKING (fitness 0.002, overlap 1.00)
```

The status also carries the last registration (`fitness`, `overlap`, `last_reject_reason`, time) and the pose
with covariance; `/backend/odometry` carries the same covariance at full rate.

## Accuracy (Isaac twin)

![Localization errors](../../assets/images/fasta_slam/loc_errors.png)
*Position error over a 690 s localization run in the saved map, against Isaac ground truth: backend (localized) RMSE 0.128 m, frontend 0.151 m, raw wheel odometry 1.66 m.*

## Back to mapping

```bash
ros2 service call /fasta_backend/start_mapping std_srvs/srv/Trigger   # needs TRACKING
```

New keyframes then extend the loaded map: the loaded `map.pcd` and grid stay as a fixed base layer, and new
keyframes are also registered against it (`localization.extend_map_factors`). The next `~/save_map` writes old
and new together.

## Key parameters

| Parameter | Default | |
|---|---|---|
| `localization.keyframe.distance` | 0.2 m | registration spacing |
| `localization.fitness_threshold`, `min_overlap` | 0.2 m², 0.6 | registration acceptance |
| `localization.init_yaw_search_deg` | 30° | yaw search around the initial guess |
| `localization.lost_after` | 5 | rejected registrations before LOST |
| `localization.smoother_lag` | 10 s | smoother window |

All `localization.*` parameters: [Parameters](parameters.html#localization).
