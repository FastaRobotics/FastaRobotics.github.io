---
title: Maps
parent: fasta_backend
grand_parent: fasta_slam
nav_order: 5
---

# Saving, loading and extending maps
{: .no_toc }

1. TOC
{:toc}

## Save

```bash
ros2 service call /fasta_backend/save_map std_srvs/srv/Trigger
```

It writes to `map.save_dir` (launch argument `save_dir:=`), creates the directory if needed and overwrites
existing files. Mapping continues while it saves.

## Map directory

```
my_map/
├── map.pcd             3D point cloud map in the map frame (binary PCD, map.save_voxel_leaf)
├── poses_tum.txt       optimized keyframe trajectory: stamp x y z qx qy qz qw (body poses)
├── grid_map.pgm        2D occupancy grid image (grid.enable)
├── grid_map.yaml       map_server metadata: resolution, origin, thresholds
└── keyframes/          keyframe scans for relocalization (relocalization.save_keyframes)
    ├── index.txt       file x y z qx qy qz qw per keyframe (body pose in the map)
    ├── 000000.pcd      scan in the body frame
    └── ...
```

Typical sizes for a 100 m × 80 m warehouse (725 s of driving): `map.pcd` 3 MB, grid 3 MB, `keyframes/` 8 MB
(400 scans).

| File | Read by |
|---|---|
| `map.pcd` | localization (registration target), map extension; any PCL / CloudCompare viewer |
| `grid_map.*` | localization (published as `/backend/grid_map`), Nav2 `map_server` |
| `keyframes/` | global relocalization |
| `poses_tum.txt` | evaluation tools (e.g. `evo`), relocalization fallback for old maps |

`~/save_grid_map` writes only the two grid files.

## Load

```bash
ros2 launch fasta_bringup fasta_slam.launch.py mode:=localization map_dir:=/path/to/my_map
# or, while running:
ros2 service call /fasta_backend/load_map fasta_msgs/srv/LoadMap "{map_dir: /path/to/my_map}"
```

`load_map` discards the current map and graph and switches to localization; then set the pose
([Localization](localization.html)).

## Extend

Localize in the map, then:

```bash
ros2 service call /fasta_backend/start_mapping std_srvs/srv/Trigger
```

New keyframes are added on top of the loaded map, which stays fixed. `~/save_map` then writes the old and new
parts together, including the old keyframes.

## View a saved map

```bash
pcl_viewer my_map/map.pcd
ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=my_map/grid_map.yaml
```
