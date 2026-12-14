---
title: Mapping
parent: fasta_backend
grand_parent: fasta_slam
nav_order: 1
---

# Mapping
{: .no_toc }

1. TOC
{:toc}

Mapping is the default mode (`mode: mapping`). The backend turns the frontend's odometry into a globally
consistent trajectory and map.

![Mapping in progress](../../assets/images/fasta_slam/rviz_mapping_mid.png)
*Mid-run: the grid and 3D map grow as the robot drives; the green line is the optimized path.*

## Keyframes

A new keyframe is created after `keyframe.distance` (1 m) of travel or `keyframe.angle_deg` (10°) of rotation.
Its scan is downsampled to `keyframe.voxel_leaf` and stored; each keyframe is a node in the pose graph,
connected to the previous one by an odometry factor.

With `fasta_frontend`, the odometry factor's noise follows what the LiDAR could see
(`graph.adaptive_odom_noise`): loose along a featureless corridor, tight where the scene is rich. Loop
corrections then go where the odometry was weak.

## Loop closure

Every `loop.period` s the newest keyframe looks for older keyframes (at least `loop.min_time_gap` s old) within
`loop.search_radius` of its optimized position. Each candidate is checked by two-stage GICP (coarse
`loop.coarse_corr_dist`, then fine `loop.fine_corr_dist`) against a submap of `loop.target_neighbors`
keyframes on each side, and accepted only if:

- the fit is good: `fitness ≤ loop.fitness_threshold` and `overlap ≥ loop.min_overlap`;
- the correction is plausible: less than `loop.max_correction_trans` / `loop.max_correction_rot_deg`.

Loop factors use a Cauchy robust kernel (`graph.loop_robust_c`), so an occasional false loop does little harm.
![Loop closures in RViz](../../assets/images/fasta_slam/rviz_loop_closures.png)
*Accepted loop closures (orange edges between keyframes) when the robot returns along a corridor.*

Accepted loops appear in RViz as `/backend/loop_closures` edges, and the log shows:

```
[fasta_backend]: Loop found 169 -> 285, fitness 0.045 overlap 0.92 correction 0.03 m / 0.5 deg (51 ms) rel=[0.06 -0.19 0.06 | yaw 167.8 deg]
```

{: .tip }
On long runs before the first loop, the accumulated drift can exceed the correction limits. Raise
`loop.max_correction_trans` / `max_correction_rot_deg`, or revisit a known place earlier.

## Wheel factors

With `fasta_frontend` and wheel odometry (`kinematics.enable: true` in the backend), each keyframe step also
gets a wheel displacement factor, and the graph estimates the wheel scale (`/backend/wheel_scale`). The
frontend can adopt it (`kinematics.scale_from_backend`).

## Gravity prior

Over long runs, a small tilt error makes the map bend up or down. With `graph.gravity.enable: true` every
keyframe gets a factor that aligns it with the gravity direction measured by the frontend from the raw
accelerometer. Slopes and ramps are kept; only drift is removed.

| | without | with gravity prior |
|---|---|---|
| keyframe height error (Isaac twin) | 0.33 m | 0.04 m |
| floor height error | 0.33 m | 0.07 m |

`graph.gravity.sigma_deg` (1°) sets the strength.

## 3D map

`/backend/map` is built from all keyframe scans at their optimized poses, downsampled to `map.voxel_leaf`
(only while subscribed). The saved `map.pcd` uses the finer `map.save_voxel_leaf`.

![3D map in RViz](../../assets/images/fasta_slam/rviz_map3d.png)
*`/backend/map` in RViz (grid and scan hidden), coloured by height.*

![3D map views](../../assets/images/fasta_slam/map3d_views.png)
*Saved `map.pcd` of the Isaac twin (height exaggerated 3×). Left: height above the true floor. Right: distance of each point to the ground-truth surface (mostly under 0.1 m).*

## When mapping is done

```bash
ros2 service call /fasta_backend/save_map std_srvs/srv/Trigger
```

See [Maps](maps.html) for what is written.

## Key parameters

| Parameter | Default | |
|---|---|---|
| `keyframe.distance`, `keyframe.angle_deg` | 1.0 m, 10° | keyframe spacing |
| `graph.odom_trans_sigma`, `graph.odom_rot_sigma` | 0.05 m, 0.01 rad | odometry trust per keyframe step |
| `loop.search_radius` | 10 m | loop candidate search |
| `loop.fitness_threshold`, `loop.min_overlap` | 0.3 m², 0.5 | loop acceptance |
| `graph.gravity.enable`, `sigma_deg` | true, 1° | gravity prior |
| `map.save_voxel_leaf` | 0.1 m | density of the saved map |

All: [Parameters](parameters.html).
