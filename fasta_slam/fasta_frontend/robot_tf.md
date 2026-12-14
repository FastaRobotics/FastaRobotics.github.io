---
title: Robot TF tree
parent: fasta_frontend
grand_parent: fasta_slam
nav_order: 3
---

# Using fasta_slam on a robot with a TF tree

By default the frontend publishes `camera_init → body` like Point-LIO. A robot usually already has
`base_link → sensor` static transforms and expects odometry as `odom → base_link`. Configure:

```yaml
fasta_frontend:
  ros__parameters:
    odom_frame: "odom"
    body_frame: "livox_imu"     # must exist in TF as a static child of base_link
    world_origin: "base"        # odom origin = base_link at start-up (gravity aligned, yaw 0)
    publish:
      tf_child: "base"          # publish odom -> base_link instead of odom -> body
    kinematics:
      base_frame: "base_link"
      base_in_body: {...}       # used even with kinematics.enable: false

fasta_backend:
  ros__parameters:
    odom_frame: "odom"          # map -> odom
    body_frame: "livox_imu"
```

Resulting tree:

```mermaid
flowchart LR
  map -->|fasta_backend| odom -->|fasta_frontend| base_link -->|static| livox_frame
  base_link -->|static| livox_imu
  base_link -->|static| camera_link
```

`/frontend/odom` still carries the body (IMU) pose; only the TF changes. Nav2 then works with `map`, `odom`
and `base_link` as usual.

{: .warning }
Do not run another node that publishes `odom → base_link` (e.g. a wheel odometry node with TF enabled).
