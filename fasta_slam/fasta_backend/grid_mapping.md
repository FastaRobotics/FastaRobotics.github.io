---
title: Grid mapping
parent: fasta_backend
grand_parent: fasta_slam
nav_order: 2
---

# 2D occupancy grid
{: .no_toc }

1. TOC
{:toc}

The backend builds a 2D occupancy grid for Nav2 from the 3D scans, in the style of rtabmap: one local grid per
keyframe, assembled with the optimized keyframe poses and rebuilt after loop closures.

![Occupancy grid in RViz](../../assets/images/fasta_slam/rviz_grid.png)
*`/backend/grid_map` in RViz (localization in the saved map, green = path so far): light grey = free, black = occupied, dark teal = unknown.*

## How a cell is classified

For every keyframe scan (downsampled to `grid.voxel_leaf`, within `grid.range_min`–`grid.range_max`):

1. **Ground** points: surface normal within `grid.max_ground_angle_deg` of vertical (with
   `normals_segmentation`), so ramps stay free; optionally also below `grid.max_ground_height`.
2. **Obstacle** points: between `grid.min_obstacle_height` and `grid.max_obstacle_height` above the ground.
   Higher points (ceilings, overhangs) are ignored.
3. With `grid.ray_tracing`, cells between the sensor and every hit are marked free.
4. Observations are fused with log-odds (`prob_hit`, `prob_miss`, clamped to `clamp_min`–`clamp_max`) and
   thresholded with `occupied_thresh` / `free_thresh`.

Heights are measured from the floor below the sensor, `grid.sensor_height` below the LiDAR origin.

{: .important }
Set `grid.sensor_height` (LiDAR height above the floor) and the obstacle band for your robot. They are the
most common reason for a wrong grid.

## Filtering

| Parameter | Default | Use |
|---|---|---|
| `grid.noise_radius`, `noise_min_neighbors` | 0 (off), 3 | remove isolated obstacle points |
| `grid.footprint_length/width/height` | 0 (off) | ignore points on the robot itself (box centred on the LiDAR) |
| `grid.max_ground_height` | 0 (no limit) | e.g. 0.3 keeps table tops from becoming free |

## Rebuilding after loop closures

When a loop closure moves a keyframe by more than `grid.rebuild_trans` / `grid.rebuild_rot_deg`, the whole grid
is reassembled from the local grids at the new poses, so walls stay straight.

## Use with Nav2

- **Live:** subscribe to `/backend/grid_map` (transient local), e.g. as the static layer's `map_topic`.
- **From file:** `~/save_map` (or `~/save_grid_map`) writes `grid_map.pgm` + `grid_map.yaml` in `map_server`
  format:

```bash
ros2 service call /fasta_backend/save_grid_map std_srvs/srv/Trigger
ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=/tmp/fasta_backend/grid_map.yaml
```

In localization mode the saved grid is loaded and published as the map; when mapping continues on a loaded map
it is the fixed base layer.

![Grid overlay on ground truth](../../assets/images/fasta_slam/grid_overlay.png)
*Saved grid of the Isaac twin against the ground-truth walls (black: both, red: SLAM only, blue: ground truth only). Wall F1 at 10 cm: 0.86, Chamfer distance 0.055 m.*

## Key parameters

| Parameter | Default | |
|---|---|---|
| `grid.enable` | true | build the grid |
| `grid.cell_size` | 0.05 m | resolution |
| `grid.sensor_height` | 0.5 m | **set for your robot** |
| `grid.min_obstacle_height`, `max_obstacle_height` | 0.1 m, 1.5 m | obstacle band above the floor |
| `grid.max_ground_angle_deg` | 30° | steepest traversable slope |
| `grid.range_max` | 10 m | memory and CPU grow with the square of it |

All `grid.*` parameters: [Parameters](parameters.html#grid).
