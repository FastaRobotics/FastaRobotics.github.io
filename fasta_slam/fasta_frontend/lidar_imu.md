---
title: LiDAR and IMU
parent: fasta_frontend
grand_parent: fasta_slam
nav_order: 1
---

# LiDAR and IMU setup
{: .no_toc }

1. TOC
{:toc}

## Topics and frames

```yaml
fasta_frontend:
  ros__parameters:
    imu_topic: "/livox/imu"
    lidar_topic: "/livox/lidar"
    odom_frame: "camera_init"
    body_frame: "body"        # = the IMU frame
```

The filter runs in the **IMU frame** (`body`). Every output pose is the IMU's pose.

## Extrinsic (LiDAR in the IMU frame)

```yaml
    extrinsic:              # p_imu = R * p_lidar + t   (same as FAST-LIO's extrinsic_T / extrinsic_R)
      translation: [-0.011, -0.02329, 0.04412]   # e.g. Livox MID-360 built-in IMU
      rotation: [1.0, 0.0, 0.0,
                 0.0, 1.0, 0.0,
                 0.0, 0.0, 1.0]
```

A wrong extrinsic shows as a map that smears when the robot turns.

## Per-point time

The LiDAR **must** provide a time per point; the frontend uses it to undo the motion during a scan.

| `lidar.time_field` | Sensor |
|---|---|
| `auto` (default) | detects `t` (Ouster), `time` (Velodyne), `timestamp` (Hesai, Robosense), `offset_time` (Livox) |
| `<name>` | any other field name |
| `none` | no per-point time: no motion correction (only for slow robots) |

`lidar.time_scale` (0 = from the field name) converts the raw value to seconds; `lidar.timestamp_mode` says
whether times are relative to the header stamp or absolute. `lidar.time_offset` shifts LiDAR time to the IMU
clock if they differ.

## Preprocessing

| Parameter | Default | Effect |
|---|---|---|
| `lidar.blind` | 0.5 m | drop points closer than this (the robot itself) |
| `lidar.max_range` | 100 m | drop points further than this |
| `lidar.point_stride` | 2 | keep every n-th point |
| `match.scan_voxel` | 0.5 m | downsampling of each scan for matching (0.2–0.3 indoors) |
| `map.voxel_size` | 0.5 m | iVox voxel size of the local map |

## IMU start-up

{: .important }
Keep the robot **still for about 1 s** after start-up. The IMU's gravity direction and gyro bias are
estimated while it stands still; the odometry starts afterwards.

The odom frame is gravity-aligned: its z axis points up, which the backend's 2D grid relies on.

## IMU noise

| Parameter | Default | Meaning |
|---|---|---|
| `imu.gyr_cov` | 0.1 | gyroscope noise (FAST-LIO convention) |
| `imu.acc_cov` | 0.1 | accelerometer noise |
| `imu.b_gyr_cov`, `imu.b_acc_cov` | 0.0001 | bias random walk |
| `imu.gravity_max_acc` | 1.0 m/s² | gravity direction is measured for the backend only while the robot accelerates less than this |

Complete list: [Parameters](parameters.html).
