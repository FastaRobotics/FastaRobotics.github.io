---
title: Wheel odometry
parent: fasta_frontend
grand_parent: fasta_slam
nav_order: 2
---

# Wheel odometry
{: .no_toc }

1. TOC
{:toc}

## Why

In a long corridor or an open hall the LiDAR sees walls on both sides but nothing ahead: it cannot tell how far
the robot moved forward, and LiDAR-only odometry slips or stretches the map. With wheel odometry the frontend
adds **soft constraints in the base frame**: the forward speed measured by the wheels, and no sideways or
vertical motion of the base. They hold on slopes too, because they are expressed in the robot's own frame.

![Frontend with and without wheels in a corridor](../../assets/images/fasta_slam/corridor_frontend_vs_wheel.png)
*Isaac twin, original configuration: position error of the frontend (orange) and of the raw wheel odometry (red). In the long north corridor (grey) the LiDAR cannot see forward motion and the frontend error jumps; the tuned wheel constraints below are what remove this.*

## Enable

```yaml
fasta_frontend:
  ros__parameters:
    kinematics:
      enable: true
      odom_topic: "/wheel_encoder_odom"   # nav_msgs/Odometry, only the twist is used
      base_frame: "base_link"             # child_frame_id of the odometry
      base_in_body:                       # base pose in the IMU frame: p_imu = R * p_base + t
        translation: [-0.30, 0.0, 0.25]
        rotation: [1.0, 0.0, 0.0,
                   0.0, 1.0, 0.0,
                   0.0, 0.0, 1.0]
```

{: .note }
Only the **twist** of the odometry message is used, so its pose may drift freely. If the odometry already
fuses this IMU, keep `use_angular: false`.

## Robot presets

Each base axis (x forward, y left, z up) is `measured` (wheel speed), `zero` (no motion) or `off`:

| Robot | `linear_mode` | `linear_sigma` (m/s) |
|---|---|---|
| differential drive, Ackermann | `[measured, zero, zero]` | `[0.05, 0.02, 0.05]` |
| skid-steer (slides in turns) | `[measured, zero, zero]` | `[0.05, 0.10, 0.05]` |
| omni, mecanum | `[measured, measured, zero]` | `[0.05, 0.05, 0.05]` |

`linear_scale` applies a fixed per-axis calibration (e.g. mecanum rollers lose speed sideways).

## Time synchronization

If the odometry is stamped on another clock than the IMU (e.g. Livox device time), `time_sync: auto` measures
and removes the offset at start-up (log: `Odometry clock offset to the IMU clock: ...`). Use `manual` with
`time_offset`, or `none` when both use the same clock.

## Wheel scale

Worn or soft tyres make the wheels report a slightly wrong speed. With `estimate_scale: true` the frontend
estimates a scale online (true speed = scale × odometry speed), bounded by `scale_min` / `scale_max`. The scale
is only updated where the LiDAR can see forward motion; in a corridor it is frozen (the log then says
`frozen: forward motion not observable by the LiDAR`).

The backend estimates the scale too, over the whole graph (`/backend/wheel_scale`). With
`scale_from_backend: true` the frontend adopts it when it is more certain than its own.

![Wheel scale estimate over time](../../assets/images/fasta_slam/wheel_scale.png)
*Frontend wheel-scale estimate on two real datasets (IILABS 3D slippage and ramp). With the LiDAR range cut to 3 m forward motion is not observable, so the scale stays frozen.*

## Referee and slip detection

The **referee** decides per scan and per base axis who leads:

| LiDAR visibility along the axis | Behaviour |
|---|---|
| weak (`< referee.weak_ratio`, or fewer than `min_axis_matches` planes) | wheels lead; the LiDAR's leftover information there is dropped (`suppress_weak_lidar`) |
| strong (`> referee.strong_ratio`) | LiDAR leads; wheel sigma × `strong_inflation` |
| between | both, at nominal weights |

It also compares the wheel displacement with the LiDAR+IMU solution. A chi² test (`slip_chi2`) detects
spinning wheels or sideways sliding; the axis is ignored for `slip_hold` seconds afterwards.

![Referee per axis](../../assets/images/fasta_slam/referee_axes.png)
*`lidar_axis_matches` from `/frontend/referee` per base axis on two real datasets. With the LiDAR range cut to 3 m the axes fall below `min_axis_matches` (dashed): they count as weak and the wheels lead.*

Monitor it:

```bash
ros2 topic echo /frontend/referee
ros2 topic echo /frontend/kinematic_residual   # should stay near zero
```

## Parameters

All `kinematics.*` and `referee.*` parameters: [Parameters](parameters.html#kinematics).
