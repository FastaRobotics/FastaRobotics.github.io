---
title: Getting started
parent: fasta_slam
nav_order: 1
---

# Getting started
{: .no_toc }

1. TOC
{:toc}

## Requirements

| | |
|---|---|
| OS / ROS | Ubuntu 22.04 + ROS 2 **Humble**, or Ubuntu 24.04 + ROS 2 **Jazzy** |
| GTSAM | `ros-$ROS_DISTRO-gtsam` (GTSAM **4.2**). Ubuntu's `libgtsam-dev` (4.1) is rejected by CMake. |
| PCL | `libpcl-dev`, `ros-$ROS_DISTRO-pcl-conversions` |
| Sensors | a 3D LiDAR **with a per-point time field**, an IMU (the LiDAR's built-in IMU is fine); optionally wheel odometry |

```bash
sudo apt install ros-$ROS_DISTRO-gtsam ros-$ROS_DISTRO-pcl-conversions libpcl-dev
```

{: .warning }
Do not build with `-march=native`. GTSAM is built without it; the Eigen alignment mismatch causes random
crashes.

## Build

```bash
mkdir -p ~/fasta_ws && cd ~/fasta_ws
git clone git@github.com:FastaRobotics/fasta_slam.git src/fasta_slam
source /opt/ros/$ROS_DISTRO/setup.bash
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

## Configure for your robot

Copy `src/fasta_bringup/config/fasta_slam.yaml` and set at least:

| Parameter | Node | What to set |
|---|---|---|
| `lidar_topic`, `imu_topic` | frontend | your sensor topics |
| `extrinsic.translation`, `extrinsic.rotation` | frontend | LiDAR pose in the IMU frame |
| `kinematics.enable`, `kinematics.odom_topic`, `kinematics.base_in_body.*` | frontend | wheel odometry (optional, recommended indoors) |
| `odom_frame`, `world_origin`, `publish.tf_child` | frontend | to fit your TF tree, see [Robot TF tree](fasta_frontend/robot_tf.html) |
| `grid.sensor_height`, `grid.min_obstacle_height`, `grid.max_obstacle_height` | backend | LiDAR height and the obstacle band for the 2D grid |

Every parameter is listed in the [frontend](fasta_frontend/parameters.html) and
[backend](fasta_backend/parameters.html) references.

## 1. Build a map

```bash
ros2 launch fasta_bringup fasta_slam.launch.py config:=/path/to/my_robot.yaml rviz:=true
```

{: .important }
Keep the robot **still for about 1 s** after start-up while the IMU initializes.

Drive the robot through the area; revisiting places lets the backend close loops. In RViz you see the scan,
the growing 3D map, the occupancy grid and the trajectory:

![Mapping in progress](../assets/images/fasta_slam/rviz_mapping_mid.png)

Save the map (the directory is `map.save_dir`, or the `save_dir:=` launch argument):

```bash
ros2 service call /fasta_backend/save_map std_srvs/srv/Trigger
```
```
response: std_srvs.srv.Trigger_Response(success=True, message='Saved 184213 points and 400 poses to
/tmp/fasta_backend (400 keyframe scans for relocalization); Saved 1640x2027 occupancy grid to ...')
```

## 2. Localize in the map

```bash
ros2 launch fasta_bringup fasta_slam.launch.py config:=/path/to/my_robot.yaml \
  mode:=localization map_dir:=/tmp/fasta_backend rviz:=true
```

The robot is assumed to start where mapping started. Otherwise give the pose with RViz's
**2D Pose Estimate**, or call `/fasta_backend/relocalize` to find it automatically
([Global localization](fasta_backend/global_localization.html)). Watch the state:

```bash
ros2 topic echo /backend/localization_status --field state   # 2 = TRACKING
```

## 3. Navigate

Nav2 can use the live grid (`/backend/grid_map`, transient local) or the saved file:

```bash
ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=/tmp/fasta_backend/grid_map.yaml
```

## Running on a bag

```bash
ros2 launch fasta_bringup fasta_slam.launch.py use_sim_time:=true rviz:=true
ros2 bag play my_bag --clock
```

## Variants

| Goal | Command |
|---|---|
| odometry only | `ros2 launch fasta_bringup fasta_slam.launch.py back_end:=false` |
| Point-LIO as the frontend | `... front_end:=false` and set the backend's `odom_topic: /aft_mapped_to_init`, `cloud_topic: /cloud_registered_body` |
| overrides on top of the config | `... extra_config:=/path/to/overrides.yaml` |
