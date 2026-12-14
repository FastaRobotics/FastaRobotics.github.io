---
title: fasta_bringup
parent: fasta_slam
nav_order: 4
---

# fasta_bringup

One launch file that starts `fasta_frontend` and `fasta_backend` (and optionally RViz) from **one parameter
file** with a section per node.

```bash
ros2 launch fasta_bringup fasta_slam.launch.py [arguments]
```

## Launch arguments

| Argument | Default | Description |
|---|---|---|
| `config` | `share/fasta_bringup/config/fasta_slam.yaml` | parameter file with `fasta_frontend` and `fasta_backend` sections |
| `extra_config` | (empty) | second parameter file applied on top of `config` (e.g. simulation overrides) |
| `front_end` | `true` | start fasta_frontend; `false` = run Point-LIO separately |
| `back_end` | `true` | start fasta_backend; `false` = odometry only |
| `use_sim_time` | `false` | `true` when playing a bag with `--clock` |
| `rviz` | `false` | start RViz with the fasta_slam view |
| `mode` | (empty = config) | `mapping` or `localization` |
| `map_dir` | (empty = config) | map directory for localization (`localization.map_dir`) |
| `save_dir` | (empty = config) | where `~/save_map` writes (`map.save_dir`) |

## Configuration file

```yaml
fasta_frontend:
  ros__parameters:
    imu_topic: "/livox/imu"
    lidar_topic: "/livox/lidar"
    # ... see the fasta_frontend parameter reference

fasta_backend:
  ros__parameters:
    odom_topic: "/frontend/odom"
    cloud_topic: "/frontend/cloud_body"
    # ... see the fasta_backend parameter reference
```

Start from the shipped `config/fasta_slam.yaml`; every parameter there has a comment. A robot-specific file
usually only changes topics, extrinsics, `kinematics.*`, frames and `grid.*`. Keep small differences (e.g.
simulation) in an `extra_config` file instead of a full copy.

## RViz view

`rviz:=true` opens `rviz/fasta_slam.rviz` with fixed frame `map` and these displays:

| Display | Topic |
|---|---|
| Grid map | `/backend/grid_map` |
| Global map | `/backend/map` (coloured by height) |
| Current scan | `/frontend/cloud_world` |
| Path | `/backend/path` |
| Loop closures | `/backend/loop_closures` |
| Odometry | `/backend/odometry` |
| 2D Pose Estimate tool | publishes `/initialpose` |

![RViz view](../assets/images/fasta_slam/rviz_frontend_scan.png)
