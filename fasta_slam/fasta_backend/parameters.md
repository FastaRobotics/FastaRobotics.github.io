---
title: Parameters
parent: fasta_backend
grand_parent: fasta_slam
nav_order: 9
---

# fasta_backend parameters
{: .no_toc }

Every ROS parameter `fasta_backend` declares (134 in total). **Code default** is the value the node uses when the parameter is not set; **fasta_slam.yaml** is the value in the shipped configuration (`fasta_bringup/config/fasta_slam.yaml`), which is what you get with `ros2 launch fasta_bringup fasta_slam.launch.py`.

{: .note }
This page is generated from the source code by `docs/site/gen_params_md.py`. Units are SI (m, s, rad) unless the name says otherwise (`_deg`, `_hz`, …).

<details open markdown="block"><summary>Groups</summary>{: .text-delta }
1. TOC
{:toc}
</details>

## (top level)

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `odom_topic` | string | `"/frontend/odom"` | `"/frontend/odom"` | fasta_frontend; Point-LIO: /aft_mapped_to_init (camera_init -> body) |
| `cloud_topic` | string | `"/frontend/cloud_body"` | `"/frontend/cloud_body"` | fasta_frontend; Point-LIO: /cloud_registered_body (scan_bodyframe_pub_en: True) |
| `map_frame` | string | `"map"` | `"map"` | global map frame (parent of the map -> odom TF) |
| `odom_frame` | string | `"camera_init"` | `"camera_init"` | frontend's fixed frame (child of map in the published TF) |
| `body_frame` | string | `"body"` | `"body"` | frontend's body (IMU) frame |
| `tf_publish_period` | double | `0.05` | `0.05` | s, map -> camera_init |
| `odom_publish_rate` | double | `100.0` | `100.0` | Hz, /backend/odometry output (0 = republish every input message) |
| `constraint_topic` | string | `"/frontend/scan_constraint"` | `"/frontend/scan_constraint"` | fasta_frontend only (front_end:=true); ignored if not published |
| `mode` | string | `"mapping"` | `"mapping"` | mapping: keyframes extend the map. localization: the map is frozen and the robot is localized in it (scan-to-map GICP factors + odometry in an iSAM2 fixed-lag smoother). Switch at runtime with ~/start_localization, ~/start_mapping; load another map with ~/load_map. |

## `base_in_body.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `base_in_body.translation` | double[] | `{0.0, 0.0, 0.0}` | `[0.0, 0.0, 0.0]` | base frame position in the body frame [x, y, z], m (for localization.pose_frame: base) |
| `base_in_body.rotation` | double[] | `{1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0}` | `[1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]` | base frame rotation in the body frame, row-major 3x3 |

## `graph.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `graph.prior_rot_sigma` | double | `1e-3` | `0.001` | rad |
| `graph.prior_trans_sigma` | double | `1e-3` | `0.001` | m |
| `graph.odom_rot_sigma` | double | `1e-2` | `0.01` | rad, per keyframe step |
| `graph.odom_trans_sigma` | double | `5e-2` | `0.05` | m, per keyframe step |
| `graph.relinearize_threshold` | double | `0.1` | `0.1` | iSAM2 relinearization threshold |
| `graph.relinearize_skip` | int | `1` | `1` | iSAM2: relinearize every N updates |
| `graph.loop_rot_sigma` | double | `5e-2` | `0.05` | rad |
| `graph.loop_trans_sigma` | double | `1e-1` | `0.1` | m |
| `graph.loop_robust_c` | double | `1.0` | `1.0` | Cauchy kernel width (in sigmas); limits false-loop damage |
| `graph.gravity.enable` | bool | `false` | `true` | gravity prior: keep each keyframe level using the frontend's measured down direction |
| `graph.gravity.sigma_deg` | double | `1` | `1.0` | tilt sigma per keyframe (0.5 and 2.0 were worse in 2D in the Isaac study) |
| `graph.gravity.robust_c` | double | `1.0` | `1.0` | Cauchy kernel (in sigmas) |
| `graph.adaptive_odom_noise` | bool | `true` | `true` | With fasta_frontend (P4): odometry translation sigma per direction from the frontend's LiDAR information (odom_trans_sigma where well constrained, larger where degenerate, e.g. along a corridor), so loop corrections go where the odometry is weak. Point-LIO: fixed sigmas. |
| `graph.degeneracy_floor` | double | `1e-3` | `0.001` | min eigenvalue ratio (caps the inflation at ~32x) |
| `graph.degenerate_max_sigma` | double | `5.0` | `5.0` | m |

## `grid.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `grid.enable` | bool | `true` | `true` | build the 2D occupancy grid |
| `grid.publish_period` | double | `2.0` | `0.1` | s |
| `grid.cell_size` | double | `0.05` | `0.05` | m |
| `grid.voxel_leaf` | double | `0.05` | `0.05` | m, raw-scan downsampling before segmentation (0 = off) |
| `grid.range_min` | double | `0.5` | `0.5` | m |
| `grid.range_max` | double | `10.0` | `10.0` | m; memory/CPU grow ~quadratically with this |
| `grid.sensor_height` | double | `0.5` | `0.5` | m, lidar origin above the ground -- SET FOR YOUR ROBOT |
| `grid.min_obstacle_height` | double | `0.1` | `0.1` | m above ground |
| `grid.max_obstacle_height` | double | `1.5` | `1.5` | m above ground; higher points ignored (ceilings, overhangs) |
| `grid.max_ground_height` | double | `0.0` | `0.0` | m; 0 = no limit (slopes via normals). Set e.g. 0.3 to keep table tops from becoming free |
| `grid.normals_segmentation` | bool | `true` | `true` | false: ground = height only (z <= max_ground_height or min_obstacle_height) |
| `grid.max_ground_angle_deg` | double | `30.0` | `30.0` | max traversable slope |
| `grid.normal_k` | int | `20` | `20` | neighbours for normal estimation |
| `grid.noise_radius` | double | `0.0` | `0.0` | m, obstacle outlier removal radius (0 = off) |
| `grid.noise_min_neighbors` | int | `3` | `3` | obstacle points need this many neighbours within noise_radius |
| `grid.footprint_length` | double | `0.0` | `0.0` | m, robot self-filter box centred on the lidar (0 = off) |
| `grid.footprint_width` | double | `0.0` | `0.0` | m |
| `grid.footprint_height` | double | `0.0` | `0.0` | m above ground (0 = any height) |
| `grid.ray_tracing` | bool | `true` | `true` | clear cells between the sensor and every hit |
| `grid.prob_hit` | double | `0.7` | `0.7` | log-odds update for an obstacle observation |
| `grid.prob_miss` | double | `0.4` | `0.4` | log-odds update for a free observation |
| `grid.clamp_min` | double | `0.12` | `0.12` | lower occupancy probability clamp |
| `grid.clamp_max` | double | `0.97` | `0.97` | upper occupancy probability clamp |
| `grid.occupied_thresh` | double | `0.65` | `0.65` | p >= this -> occupied |
| `grid.free_thresh` | double | `0.45` | `0.45` | p <= this -> free (one free observation is enough) |
| `grid.rebuild_trans` | double | `0.05` | `0.05` | m, rebuild the whole grid when a keyframe moved more (loop closure) |
| `grid.rebuild_rot_deg` | double | `1.0` | `1.0` | deg |

## `keyframe.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `keyframe.distance` | double | `1.0` | `1.0` | m |
| `keyframe.angle_deg` | double | `10.0` | `10.0` | deg |
| `keyframe.voxel_leaf` | double | `0.2` | `0.2` | m, downsampling of stored keyframe scans |

## `kinematics.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `kinematics.enable` | bool | `true` | `true` | add wheel displacement factors and estimate the wheel scale (fasta_frontend only) |
| `kinematics.scale_prior_sigma` | double | `0.05` | `0.05` | prior N(1, sigma^2) on the wheel scale |
| `kinematics.robust_c` | double | `1.0` | `1.0` | Cauchy kernel width (in sigmas) |
| `kinematics.degenerate_ratio` | double | `2.0` | `2.0` | wheels only where the odometry sigma > ratio x odom_trans_sigma (0 = everywhere) |
| `kinematics.publish_scale_period` | double | `1.0` | `1.0` | s |

## `localization.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `localization.robust_c` | double | `1.0` | `1.0` | Cauchy kernel on map factors (in sigmas) |
| `localization.map_dir` | string | `""` | `""` | dir written by ~/save_map (map.pcd, grid_map.yaml); needed with mode: localization |
| `localization.initial_pose` | double[] | `{0.0, 0.0, 0.0, 0.0}` | `[0.0, 0.0, 0.0, 0.0]` | [x, y, z, yaw rad] of the body in the map; origin = where mapping started. |
| `localization.pose_frame` | string | `"body"` | `"body"` | initial_pose and /initialpose are the pose of: body (IMU) \| base (base_in_body) |
| `localization.keyframe.distance` | double | `0.2` | `0.2` | m, dense: the odometry only bridges short gaps |
| `localization.keyframe.angle_deg` | double | `3.0` | `3.0` | rotation between map registrations in localization |
| `localization.keyframe.max_interval` | double | `1.0` | `1.0` | s, also register while standing still |
| `localization.scan_voxel` | double | `0.2` | `0.2` | m, scan downsampling for registration |
| `localization.source_scans` | int | `1` | `1` | previous keyframe scans merged into the registered scan (sparse LiDARs) |
| `localization.extend_map_factors` | bool | `true` | `true` | when mapping on top of a loaded map, register new keyframes against it |
| `localization.map_voxel` | double | `0.1` | `0.1` | m, map downsampling |
| `localization.normal_k` | int | `20` | `20` | neighbours for map point covariances / normals |
| `localization.min_planarity` | double | `0.3` | `0.3` | map point normal used for the information if (l2 - l1) / l3 >= this |
| `localization.crop_radius` | double | `40.0` | `40.0` | m, map crop used as GICP target |
| `localization.crop_update_dist` | double | `5.0` | `5.0` | m, re-crop after moving this far |
| `localization.corr_dist` | double | `1.0` | `1.0` | m, GICP correspondence distance when tracking |
| `localization.init_corr_dist` | double | `5.0` | `5.0` | m, coarse pass when initializing or lost |
| `localization.init_yaw_search_deg` | double | `30.0` | `30.0` | initialization tries the initial yaw +- this ... |
| `localization.init_yaw_step_deg` | double | `10.0` | `10.0` | ... in these steps |
| `localization.max_iterations` | int | `32` | `32` | GICP iterations per map registration |
| `localization.fitness_threshold` | double | `0.2` | `0.2` | m^2, max mean squared correspondence distance |
| `localization.min_overlap` | double | `0.6` | `0.6` | min share of scan points close to the map |
| `localization.min_correspondences` | int | `100` | `100` | min planar correspondences |
| `localization.rot_sigma` | double | `0.003` | `0.003` | rad |
| `localization.trans_sigma` | double | `0.01` | `0.01` | m |
| `localization.degeneracy_floor` | double | `1e-3` | `0.001` | min eigenvalue ratio of the registration information (caps covariance inflation) |
| `localization.max_rot_sigma` | double | `1.0` | `1.0` | rad |
| `localization.max_trans_sigma` | double | `5.0` | `5.0` | m |
| `localization.smoother_lag` | double | `10.0` | `10.0` | s of keyframes kept as variables |
| `localization.odom_rot_sigma` | double | `0.002` | `0.002` | rad per localization keyframe step (fixed sigmas; with fasta_frontend |
| `localization.odom_trans_sigma` | double | `0.01` | `0.01` | m   the translation is degeneracy-aware, see graph.adaptive_odom_noise) |
| `localization.gate_chi2` | double | `22.46` | `22.46` | reject a match whose correction is unlikely (6 dof, 99.9 %) |
| `localization.lost_after` | int | `5` | `5` | consecutive rejected matches -> LOST (odometry only, wide re-acquisition) |
| `localization.relocalize_on_start` | bool | `false` | `false` | true: at start-up / after load_map, find the pose globally (relocalization.*) |

## `loop.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `loop.enable` | bool | `true` | `true` | loop closure detection (mapping mode) |
| `loop.period` | double | `1.0` | `1.0` | s between detection attempts (checks newest keyframe) |
| `loop.extra_isam_iterations` | int | `5` | `5` | extra iSAM2 updates after inserting loops |
| `loop.search_radius` | double | `10.0` | `10.0` | m, candidate search around current optimized position |
| `loop.min_time_gap` | double | `30.0` | `30.0` | s, candidate must be at least this much older |
| `loop.target_neighbors` | int | `12` | `12` | keyframes each side of candidate merged into target submap |
| `loop.source_neighbors` | int | `3` | `3` | previous keyframes merged into query (helps Avia's 70deg FOV) |
| `loop.submap_voxel` | double | `0.2` | `0.2` | m |
| `loop.coarse_corr_dist` | double | `5.0` | `5.0` | m, GICP pass 1 (absorbs drift) |
| `loop.fine_corr_dist` | double | `1.0` | `1.0` | m, GICP pass 2 (accuracy + fitness) |
| `loop.max_iterations` | int | `64` | `64` | GICP iterations per loop registration |
| `loop.fitness_threshold` | double | `0.3` | `0.3` | m^2, mean sq. distance at fine_corr_dist; lower = stricter |
| `loop.min_overlap` | double | `0.5` | `0.5` | fraction of query points matched within fine_corr_dist |
| `loop.max_correction_trans` | double | `3.0` | `3.0` | m, max change GICP may make to the drifted guess |
| `loop.max_correction_rot_deg` | double | `10.0` | `10.0` | deg; raise both for long runs before the first loop |

## `map.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `map.voxel_leaf` | double | `0.4` | `0.4` | m, for /backend/map visualization |
| `map.publish_period` | double | `2.0` | `0.1` | s |
| `map.save_dir` | string | `"/tmp/fasta_backend"` | `"/tmp/fasta_backend"` | directory written by ~/save_map (created if missing) |
| `map.save_voxel_leaf` | double | `0.1` | `0.1` | m, for saved map.pcd |

## `relocalization.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `relocalization.enable` | bool | `true` | `true` | build the place database when a map is loaded |
| `relocalization.rings` | int | `20` | `20` | descriptor: rings x sectors polar grid up to max_range |
| `relocalization.sectors` | int | `60` | `60` | (6 deg yaw resolution; the registration refines it) |
| `relocalization.max_range` | double | `40.0` | `40.0` | m |
| `relocalization.z_offset` | double | `2.0` | `2.0` | m added to point heights (keeps cells under the sensor positive) |
| `relocalization.candidates` | int | `10` | `10` | places verified per attempt (spread at least candidate_spacing apart) |
| `relocalization.candidate_spacing` | double | `3.0` | `3.0` | m |
| `relocalization.max_descriptor_distance` | double | `0.6` | `0.6` | places less similar than this are not verified |
| `relocalization.ambiguity_dist` | double | `2.0` | `2.0` | m: a verified rival this far from the best ... |
| `relocalization.ambiguity_ratio` | double | `1.2` | `1.2` | ... with fitness within this ratio -> ambiguous, retry |
| `relocalization.max_fitness` | double | `0.1` | `0.1` | m^2: acceptance, stricter than tracking (localization.fitness_threshold) |
| `relocalization.min_overlap` | double | `0.75` | `0.75` | with no prior, a loose fit must not be taken |
| `relocalization.submap_keyframes` | int | `5` | `5` | a place's descriptor merges keyframes i-5..i+5 (density ~ 1 s of scans) |
| `relocalization.place_spacing` | double | `0.5` | `0.5` | m, min distance between places |
| `relocalization.fallback_spacing` | double | `1.0` | `1.0` | m, places along poses_tum.txt for maps without keyframes/ |
| `relocalization.accumulate_time` | double | `1.0` | `1.0` | s of scans merged for one attempt (works standing still) |
| `relocalization.max_attempts` | int | `5` | `5` | attempts before giving up (status: last_reject_reason) |
| `relocalization.save_keyframes` | bool | `true` | `true` | save_map writes keyframes/ (body-frame scans + index.txt) |

## `sync.*`

| Parameter | Type | Code default | fasta_slam.yaml | Description |
|---|---|---|---|---|
| `sync.odom_buffer_sec` | double | `2.0` | `2.0` | s, odometry history kept to interpolate scan poses |
| `sync.max_pending_clouds` | int | `20` | `20` | scans waiting for odometry before the oldest is dropped |
