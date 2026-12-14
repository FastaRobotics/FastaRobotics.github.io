---
title: fasta_msgs
parent: fasta_slam
nav_order: 5
---

# fasta_msgs
{: .no_toc }

1. TOC
{:toc}

## LocalizationStatus

`/backend/localization_status`: backend mode and localization state. Published on every localization keyframe,
every applied registration and on mode changes.

| Field | Type | Meaning |
|---|---|---|
| `header` | `std_msgs/Header` | `frame_id` = map frame |
| `mode` | `uint8` | `MODE_MAPPING=0`, `MODE_LOCALIZATION=1` |
| `state` | `uint8` | `WAITING_FOR_POSE=0`, `INITIALIZING=1`, `TRACKING=2`, `LOST=3`, `RELOCALIZING=4` (localization mode) |
| `last_match_ok` | `bool` | last scan-to-map registration accepted |
| `last_reject_reason` | `string` | why it was rejected (also relocalization failures) |
| `fitness` | `float64` | m², mean squared correspondence distance |
| `overlap` | `float64` | share of scan points close to the map |
| `num_correspondences` | `uint32` | |
| `match_time_ms` | `float64` | |
| `pose` | `geometry_msgs/PoseWithCovariance` | newest localization keyframe (body in map) with covariance (x y z rx ry rz) |

## RefereeState

`/frontend/referee`: how the frontend weighted LiDAR against the wheels for one scan. Arrays are per base axis:
`[0]` forward, `[1]` sideways, `[2]` up.

| Field | Type | Meaning |
|---|---|---|
| `lidar_constraint` | `float64[3]` | LiDAR position information along the axis, relative to its strongest direction (0–1); near 0 = blind (corridor) |
| `lidar_axis_matches` | `float64[3]` | effective number of matched planes facing the axis |
| `kin_sigma_scale` | `float64[3]` | multiplier on the wheel sigma (1 nominal, larger = trusted less, 0 = disabled) |
| `slipping` | `bool[3]` | wheel slip detected on the axis |
| `num_weak_dirs` | `uint8` | number of weak LiDAR position directions (0–3) |
| `scale_observable` | `bool` | wheel scale updated in this scan |
| `wheel_scale` | `float64` | current wheel scale (true speed = scale × odometry speed) |

## WheelScale

`/backend/wheel_scale`: wheel scale estimated by the backend.

| Field | Type | Meaning |
|---|---|---|
| `scale` | `float64` | true speed = scale × odometry speed |
| `variance` | `float64` | |

## ScanConstraint

`/frontend/scan_constraint`: what the frontend knows about one scan, for the backend. Same stamp as
`/frontend/odom`. You normally do not need to read it.

| Field | Type | Meaning |
|---|---|---|
| `pose` | `geometry_msgs/Pose` | body pose in the odometry frame |
| `lidar_information` | `float64[36]` | 6×6 LiDAR information (rotation, translation) in the body frame |
| `kin_valid`, `base_displacement`, `displacement_sigma` | | wheel displacement of the base since the previous scan (unscaled) and its sigma per axis |
| `slipping` | `bool[3]` | axis disabled by the referee |
| `base_in_body` | `geometry_msgs/Pose` | base pose in the body frame |
| `wheel_scale`, `wheel_scale_variance` | `float64` | frontend wheel-scale estimate |
| `gravity_valid`, `gravity_body` | `bool`, `Vector3` | measured down direction in the body frame (for the gravity prior) |

## LoadMap (service)

`~/load_map`: load a map directory and switch to localization.

```
string map_dir
---
bool success
string message
```
