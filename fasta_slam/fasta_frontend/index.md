---
title: fasta_frontend
parent: fasta_slam
nav_order: 2
has_children: true
permalink: /fasta_slam/fasta_frontend/
---

# fasta_frontend

LiDAR-inertial odometry for ground robots: an iterated error-state Kalman filter with an iVox local map, in
the style of FAST-LIO2. It corrects every scan for motion, registers it against the local map and publishes
the pose at scan rate (about 1 ms per scan on a desktop CPU).

Optionally it uses **wheel odometry** as soft kinematic constraints (forward speed, no sideways or vertical
motion of the base). This keeps the odometry from drifting where the LiDAR alone cannot see motion, e.g.
along a long, featureless corridor. See [Wheel odometry](wheel_odometry.html).

![Frontend output in RViz](../../assets/images/fasta_slam/rviz_frontend_scan.png)
*The current motion-corrected scan (`/frontend/cloud_world`) on top of the map while driving.*

## Run

```bash
ros2 launch fasta_bringup fasta_slam.launch.py back_end:=false      # frontend only
ros2 launch fasta_frontend frontend.launch.py config:=/path/to/frontend.yaml   # standalone
```

## Subscribed topics

| Topic | Type | Notes |
|---|---|---|
| `lidar_topic` (`/livox/lidar`) | `sensor_msgs/PointCloud2` | needs a per-point time field, see [LiDAR and IMU](lidar_imu.html) |
| `imu_topic` (`/livox/imu`) | `sensor_msgs/Imu` | accelerometer in m/s² or g: the scale is fixed to `imu.gravity` at start-up |
| `kinematics.odom_topic` (`/wheel_encoder_odom`) | `nav_msgs/Odometry` | only with `kinematics.enable`; only the twist is used |
| `kinematics.scale_topic` (`/backend/wheel_scale`) | `fasta_msgs/WheelScale` | only with `kinematics.scale_from_backend` |

## Published topics

| Topic | Type | Notes |
|---|---|---|
| `/frontend/odom` | `nav_msgs/Odometry` | body (IMU) pose in `odom_frame`, one per scan, stamped at scan end; covariance from the filter; twist in the body frame |
| `/frontend/cloud_body` | `sensor_msgs/PointCloud2` | motion-corrected scan in the body frame (the backend's input) |
| `/frontend/cloud_world` | `sensor_msgs/PointCloud2` | the same scan in `odom_frame` (built only when subscribed) |
| `/frontend/path` | `nav_msgs/Path` | frontend trajectory |
| `/frontend/map` | `sensor_msgs/PointCloud2` | local iVox map every `publish.map_period` s (only when subscribed) |
| `/frontend/scan_constraint` | `fasta_msgs/ScanConstraint` | per scan: pose, LiDAR information, wheel displacement, gravity direction; for the backend |
| `/frontend/referee` | `fasta_msgs/RefereeState` | per base axis LiDAR visibility, wheel trust, slip; wheel scale (with `kinematics.enable`) |
| `/frontend/kinematic_residual` | `geometry_msgs/Vector3Stamped` | base velocity residual of the wheel constraint; should stay near zero |

## TF

| Transform | When |
|---|---|
| `odom_frame → body_frame` (`camera_init → body`) | default (`publish.tf_child: body`) |
| `odom_frame → kinematics.base_frame` (`odom → base_link`) | `publish.tf_child: base`, for robots with a TF tree; see [Robot TF tree](robot_tf.html) |

## Expected log

```
[fasta_frontend]: fasta_frontend: imu=/livox/imu lidar=/livox/lidar_filtered, keep the robot still for the first 200 IMU samples
[fasta_frontend]: Odometry clock offset to the IMU clock: 0.000000 s (measured 0.007412 s)
[fasta_frontend]: 1400 scans, 1.0 ms/scan avg, last: 736 pts, 728 matches, 3 iters, wheel scale 0.985986 (frozen: forward motion not observable by the LiDAR)
```

The clock-offset line appears only with wheel odometry (`kinematics.time_sync: auto`).

## Pages

| Page | |
|---|---|
| [LiDAR and IMU](lidar_imu.html) | topics, extrinsic, per-point time, IMU start-up, preprocessing |
| [Wheel odometry](wheel_odometry.html) | kinematic constraints, robot presets, wheel scale, referee and slip |
| [Robot TF tree](robot_tf.html) | publishing `odom → base_link` |
| [Parameters](parameters.html) | every parameter with default and description |
