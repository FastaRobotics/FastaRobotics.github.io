---
title: Global localization
parent: fasta_backend
grand_parent: fasta_slam
nav_order: 4
---

# Global localization (relocalization)
{: .no_toc }

1. TOC
{:toc}

Global relocalization finds the robot's pose in a saved map **without an initial guess**. Use it at start-up when
the robot is not where mapping started, or when it got lost or was moved ("kidnapped").

## How it works

1. **Places.** When a map is loaded, every saved keyframe scan (`<map>/keyframes/`) becomes a place with a
   Scan Context descriptor: a polar grid (`rings` × `sectors`) of the highest point in each cell, in a
   gravity-levelled frame.
2. **Query.** The robot collects `accumulate_time` (1 s) of scans, which also works while standing still, and
   computes the same descriptor.
3. **Candidates.** The most similar places are retrieved; the best `candidates`, at least
   `candidate_spacing` apart, are kept. The descriptor match also gives the yaw.
4. **Verification.** Each candidate is registered against the map (wide GICP, then a fine pass). The best fit
   wins if it passes `max_fitness` / `min_overlap`, and **no rival place** more than `ambiguity_dist` away fits
   almost as well (`ambiguity_ratio`). Otherwise the attempt is repeated, up to `max_attempts`.
5. **Hand-over.** The found pose initializes normal localization (INITIALIZING → TRACKING).

## Use

**On request:**

```bash
ros2 service call /fasta_backend/relocalize std_srvs/srv/Trigger
```
```
response: success=True, message='Relocalizing in 330 places; follow /backend/localization_status (/initialpose overrides)'
```

**At start-up:**

```yaml
fasta_backend:
  ros__parameters:
    localization:
      relocalize_on_start: true    # also after ~/load_map
```

**`/initialpose` always wins:** a pose from RViz's 2D Pose Estimate cancels a running relocalization.

The status shows `state: 4` (RELOCALIZING) while it runs. Expected log:

```
[fasta_backend]: Relocalization: 330 places from keyframe scans (0.1 s)
[fasta_backend]: Relocalizing in 330 places
[fasta_backend]: Relocalized at [28.71 22.51 0.02 | yaw 89.5 deg] (base): fitness 0.002, overlap 1.00, descriptor 0.04, 10/10 places verified, 804 ms
[fasta_backend]: Localization started: INITIALIZING
[fasta_backend]: Localization: TRACKING (fitness 0.002, overlap 1.00)
```

and when `/initialpose` overrides it:

```
[fasta_backend]: Relocalization cancelled: /initialpose received
```

## Results (Isaac twin)

| Test | Result |
|---|---|
| start-up, configured initial pose 60 m wrong | found in 1.2 s, error 1.3 cm / 0.02° |
| mid-route, robot given a pose 25 m wrong, then `~/relocalize` | found in 0.8 s, error 4.8 cm / 0.1° |
| `/initialpose` during relocalization | relocalization cancelled, given pose used |

## Map requirements

Relocalization uses the keyframe scans saved by `~/save_map` (`relocalization.save_keyframes: true`). Maps saved
before this feature have no `keyframes/`: places are then cut from `map.pcd` along `poses_tum.txt`
(`fallback_spacing`), which works less reliably. The log warns about it; re-save the map to fix.

{: .tip }
Repetitive areas (identical aisles, rooms) can be ambiguous: relocalization then refuses rather than guessing.
Drive a few metres to a more distinctive spot and call `~/relocalize` again.

## Parameters

| Parameter | Default | |
|---|---|---|
| `localization.relocalize_on_start` | false | relocalize at start-up / after `load_map` |
| `relocalization.enable` | true | build the place database when a map is loaded |
| `relocalization.save_keyframes` | true | `save_map` writes `keyframes/` |
| `relocalization.rings`, `sectors`, `max_range` | 20, 60, 40 m | descriptor size |
| `relocalization.accumulate_time` | 1.0 s | scans merged per attempt |
| `relocalization.candidates`, `candidate_spacing` | 10, 3 m | places verified per attempt |
| `relocalization.max_descriptor_distance` | 0.6 | less similar places are not verified |
| `relocalization.max_fitness`, `min_overlap` | 0.1 m², 0.75 | acceptance |
| `relocalization.ambiguity_dist`, `ambiguity_ratio` | 2 m, 1.2 | reject look-alike places |
| `relocalization.max_attempts` | 5 | attempts before giving up |

All: [Parameters](parameters.html#relocalization).
