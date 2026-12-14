---
title: Parameters
parent: fasta_frontend
grand_parent: fasta_slam
nav_order: 9
---

# fasta_frontend parameters
{: .no_toc }

Every ROS parameter `fasta_frontend` declares (75 in total). **Code default** is the value the node uses when the parameter is not set; **fasta_slam.yaml** is the value in the shipped configuration (`fasta_bringup/config/fasta_slam.yaml`), which is what you get with `ros2 launch fasta_bringup fasta_slam.launch.py`.

{: .note }
This page is generated from the source code by `docs/site/gen_params_md.py`. Units are SI (m, s, rad) unless the name says otherwise (`_deg`, `_hz`, …).

<details open markdown="block"><summary>Groups</summary>{: .text-delta }
1. TOC
{:toc}
</details>

## (top level)

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `imu_topic` | string | `"/imu"` | `"/livox/imu"` | IMU input topic (sensor_msgs/Imu) |
| `lidar_topic` | string | `"/points"` | `"/livox/lidar"` | LiDAR input topic (sensor_msgs/PointCloud2 with a per-point time field) |
| `odom_frame` | string | `"camera_init"` | `"camera_init"` | same frame names as Point-LIO, so fasta_backend works unchanged |
| `body_frame` | string | `"body"` | `"body"` | = IMU frame |
| `world_origin` | string | `"body"` | `"body"` | Robot integration (both use kinematics.base_frame / base_in_body, also with kinematics off): world_origin: body = odom origin at the IMU, IMU yaw 0 (Point-LIO style); base = odom origin at the base (e.g. base_link), base yaw 0. |

## `extrinsic.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `extrinsic.translation` | double[] | `{0.0, 0.0, 0.0}` | `[0.0, 0.0, 0.0]` | LiDAR position in the IMU (body) frame [x, y, z], m: p_imu = R * p_lidar + t |
| `extrinsic.rotation` | double[] | `{1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0}` | `[1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]` | LiDAR rotation in the IMU frame, row-major 3x3 |

## `imu.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `imu.gyr_cov` | double | `0.1` | `0.1` | FAST-LIO convention |
| `imu.acc_cov` | double | `0.1` | `0.1` | accelerometer noise (FAST-LIO convention) |
| `imu.b_gyr_cov` | double | `1e-4` | `0.0001` | gyroscope bias random walk |
| `imu.b_acc_cov` | double | `1e-4` | `0.0001` | accelerometer bias random walk |
| `imu.init_samples` | int | `200` | `200` | keep the robot still while these are collected |
| `imu.gravity` | double | `9.81` | `9.81` | gravity magnitude, m/s^2 |
| `imu.gravity_max_acc` | double | `1.0` | `1.0` | m/s^2: the per-scan gravity measurement for the backend's gravity prior is |

## `kinematics.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `kinematics.enable` | bool | `false` | `false` | use wheel odometry as soft kinematic constraints |
| `kinematics.odom_topic` | string | `"/odom"` | `"/wheel_encoder_odom"` | wheel odometry topic (nav_msgs/Odometry; only the twist is used) |
| `kinematics.base_frame` | string | `"base_link"` | `"base_link"` | frame of the odometry twist (child_frame_id) |
| `kinematics.scale_from_backend` | bool | `false` | `false` | Adopt the backend's wheel scale (P4) when it is more certain than the frontend's own. |
| `kinematics.scale_topic` | string | `"/backend/wheel_scale"` | `"/backend/wheel_scale"` | wheel scale from the backend (fasta_msgs/WheelScale), used with scale_from_backend |
| `kinematics.base_in_body.translation` | double[] | `{0.0, 0.0, 0.0}` | `[0.0, 0.0, 0.0]` | base frame position in the IMU frame [x, y, z], m: p_imu = R * p_base + t |
| `kinematics.base_in_body.rotation` | double[] | `{1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0}` | `[1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]` | base frame rotation in the IMU frame, row-major 3x3 |
| `kinematics.linear_mode` | string[] | `{"measured", "zero", "zero"}` | `["measured", "zero", "zero"]` | Per base axis (x y z): measured (= wheel speed), zero (no motion), off. diff-drive / Ackermann: [measured, zero, zero]   sigma [0.05, 0.02, 0.05] skid-steer:             [measured, zero, zero]   sigma [0.05, 0.10, 0.05]  (slides in turns) omni / mecanum:         [measured, measured, zero] |
| `kinematics.linear_sigma` | double[] | `{k.sigma.x(), k.sigma.y(), k.sigma.z()}` | `[0.05, 0.02, 0.05]` | m/s |
| `kinematics.linear_scale` | double[] | `{1.0, 1.0, 1.0}` | `[1.0, 1.0, 1.0]` | Fixed per-axis calibration of the odometry speed (the online scale multiplies on top), e.g. mecanum rollers lose speed sideways. 1 = trust the odometry as published. |
| `kinematics.use_angular` | bool | `false` | `false` | yaw rate from odometry; keep false if it already fuses this IMU |
| `kinematics.sigma_yaw_rate` | double | `0.05` | `0.05` | rad/s |
| `kinematics.estimate_scale` | bool | `true` | `true` | online wheel speed scale (true speed = s * odom speed) |
| `kinematics.scale_init_cov` | double | `1e-3` | `0.001` | initial variance of the online wheel scale |
| `kinematics.scale_rw_cov` | double | `1e-6` | `1.0e-6` | per second |
| `kinematics.scale_min` | double | `0.7` | `0.7` | physical bounds of the scale |
| `kinematics.scale_max` | double | `1.3` | `1.3` | upper physical bound of the wheel scale |
| `kinematics.use_displacement` | bool | `true` | `true` | constrain the base displacement between scans (Kinematic-ICP style) |
| `kinematics.avg_window` | double | `0.02` | `0.02` | s, odometry averaged around each scan end |
| `kinematics.max_gap` | double | `0.1` | `0.1` | s, older odometry -> no constraint for that scan |
| `kinematics.max_wait` | double | `0.2` | `0.2` | s, max wait for late odometry |
| `kinematics.time_sync` | string | `"auto"` | `"auto"` | auto \| manual \| none: align the odometry clock to the IMU clock |
| `kinematics.time_offset` | double | `0.0` | `0.0` | s, added to odometry stamps when time_sync is manual |

## `lidar.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `lidar.time_field` | string | `"auto"` | `"auto"` | auto \| t \| time \| timestamp \| offset_time \| none \| <custom name> |
| `lidar.time_scale` | double | `0.0` | `0.0` | multiply the raw time value to get seconds (0 = auto by field name) |
| `lidar.timestamp_mode` | string | `"auto"` | `"auto"` | auto \| relative (offset from header stamp) \| absolute |
| `lidar.time_offset` | double | `0.0` | `0.0` | s, added to LiDAR times to align them with the IMU clock |
| `lidar.blind` | double | `0.5` | `0.5` | m, drop closer points (robot body) |
| `lidar.max_range` | double | `100.0` | `100.0` | m |
| `lidar.point_stride` | int | `1` | `2` | keep every n-th point |

## `map.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `map.voxel_size` | double | `0.5` | `0.5` | m, iVox voxel |
| `map.max_points_per_voxel` | int | `20` | `20` | points kept per iVox voxel |
| `map.min_point_dist` | double | `0.1` | `0.1` | m |
| `map.capacity` | int | `1000000` | `1000000` | voxels (LRU eviction) |
| `map.nearby` | int | `7` | `7` | 1 \| 7 \| 19 \| 27 voxels searched per query |

## `match.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `match.scan_voxel` | double | `0.5` | `0.5` | m, downsampling of each scan for matching (0.2-0.3 indoors) |
| `match.num_neighbors` | int | `5` | `5` | map points used to fit each point-to-plane correspondence |
| `match.max_neighbor_dist` | double | `2.0` | `2.0` | m |
| `match.plane_threshold` | double | `0.1` | `0.1` | m |
| `match.plane_min_spread` | double | `0.05` | `0.05` | reject line-like neighbour sets (2nd / 1st PCA variance) |
| `match.robust_c` | double | `0.05` | `0.05` | m, Cauchy kernel on point-to-plane residuals (~2-3x point noise; 0 = off) |
| `match.lidar_meas_cov` | double | `0.001` | `0.001` | m^2 |
| `match.max_iterations` | int | `4` | `4` | maximum iterated-EKF iterations per scan |
| `match.min_matches` | int | `50` | `50` | fewer valid matches -> IMU (+ kinematics, if enabled) only for that scan |
| `match.num_threads` | int | `4` | `4` | threads for correspondence search |

## `publish.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `publish.tf_child` | string | `"body"` | `"body"` | TF odom_frame -> body_frame (body) or -> kinematics.base_frame (base); |
| `publish.world_cloud` | bool | `true` | `true` | cloud_world_topic (only built when subscribed) |
| `publish.path_stride` | int | `1` | `1` | base keeps a robot TF tree intact: odom -> base_link -> static sensor frames |
| `publish.map_period` | double | `1.0` | `1.0` | s, /frontend/map (only built when subscribed; 0 = off) |
| `publish.odom_topic` | string | `"/frontend/odom"` | `"/frontend/odom"` | Point-LIO: /aft_mapped_to_init |
| `publish.cloud_body_topic` | string | `"/frontend/cloud_body"` | `"/frontend/cloud_body"` | Point-LIO: /cloud_registered_body (the backend's input) |
| `publish.cloud_world_topic` | string | `"/frontend/cloud_world"` | `"/frontend/cloud_world"` | Point-LIO: /cloud_registered |

## `referee.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `referee.enable` | bool | `true` | `true` | per-axis arbitration between LiDAR and wheels, with slip detection |
| `referee.weak_ratio` | double | `0.1` | `0.1` | below: LiDAR blind there -> wheels lead, s not updated |
| `referee.min_axis_matches` | double | `200.0` | `200.0` | also weak if fewer matched planes face the axis (sum of (n.a)^2) |
| `referee.strong_ratio` | double | `0.5` | `0.5` | above: LiDAR leads -> kinematic sigma x strong_inflation |
| `referee.strong_inflation` | double | `3.0` | `3.0` | kinematic sigma multiplier on axes the LiDAR sees well (above strong_ratio) |
| `referee.suppress_weak_lidar` | bool | `true` | `true` | drop the LiDAR's leftover (mostly fake) info in blind directions |
| `referee.slip_check` | bool | `true` | `true` | wheel displacement vs the LiDAR + IMU solution (needs use_displacement) |
| `referee.slip_chi2` | double | `6.63` | `6.63` | chi^2, 1 dof, 99 % |
| `referee.slip_hold` | double | `0.3` | `0.3` | s, a slipping axis stays disabled this long after the last detection |
