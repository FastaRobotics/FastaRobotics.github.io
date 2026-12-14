---
title: Troubleshooting
parent: fasta_slam
nav_order: 6
---

# Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No odometry after start-up | IMU not initialized, or no LiDAR / IMU data | keep the robot still for ~1 s; check `imu_topic`, `lidar_topic` with `ros2 topic hz` |
| Map smears or doubles when turning | wrong `extrinsic`, or no per-point time | check the LiDAR-to-IMU extrinsic; set `lidar.time_field` |
| Odometry jumps or diverges at start | robot moved during IMU initialization | restart while standing still |
| Map stretched / shortened in long corridors | LiDAR cannot see forward motion | enable wheel odometry (`kinematics.enable`) |
| `/frontend/kinematic_residual` large | wrong `kinematics.base_in_body` or `linear_mode` | measure the base pose in the IMU frame; use the right robot preset |
| No loop closures | drift larger than the correction limits, or never revisiting | raise `loop.max_correction_*` / `loop.search_radius`; revisit places |
| Map bends up / down over long runs | tilt drift | `graph.gravity.enable: true` |
| Grid shows the floor as obstacles | wrong `grid.sensor_height` or obstacle band | set the LiDAR height; raise `grid.min_obstacle_height` |
| Ramps appear as walls | slope above `grid.max_ground_angle_deg` | raise it |
| Ceiling in the grid | `grid.max_obstacle_height` too high | lower it below the ceiling |
| Localization stays INITIALIZING | initial pose too far off | give the pose with **2D Pose Estimate** or call `~/relocalize` |
| Localization goes LOST often | the environment changed, or too strict thresholds | re-map; check `last_reject_reason` in the status |
| Relocalization fails: ambiguous | look-alike places | move to a distinctive spot and call `~/relocalize` again |
| Relocalization: "places from map.pcd" warning | map saved without `keyframes/` | re-save the map |
| Random crashes after building | built with `-march=native` | rebuild without it |
| Nav2 shows unknown space as free with `map_server` | threshold mismatch in the saved yaml | use the live `/backend/grid_map` topic |
| Nodes stay on wall time with a bag | `use_sim_time` not set | `use_sim_time:=true` and `ros2 bag play --clock` |

## Useful commands

```bash
ros2 topic hz /frontend/odom                          # should equal the LiDAR rate
ros2 topic echo /backend/localization_status --once
ros2 topic echo /frontend/referee --once
ros2 run tf2_ros tf2_echo map base_link
```
