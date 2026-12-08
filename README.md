# Self-Calibrating Robot Arm — Results

A kinematic self-calibration pipeline for ROS 2 arms: a robot explores its own workspace ("babble"), measures itself
against an external precision sensor, and solves for a corrected URDF — no CAD, no manual measurement, no vendor
calibration rig.

**This repository is evidence, not the implementation.** The library itself (`graph_calibration` + `robot_hal`) is
private while we're pre-licensing/pre-partnership. What's here is real output from a real run, with enough raw
provenance that you don't have to take the numbers on faith: full logs, the exact accepted model, and the run's
outcome file, alongside the videos.

## Demo

<table>
<tr><td>

<video src="media/demo_ursim_babble.mp4" controls width="420"></video>
Babble exploring a UR20's workspace, driven through the real `ur_robot_driver` / `ros2_control` stack on URSim.

</td><td>

<video src="media/demo_meshcat_replay.mp4" controls width="420"></video>
3D replay of a pure-simulation run (no ROS), showing the same pipeline on a different seed.

</td></tr>
</table>

## Evidence: a real accepted run

The clip on the left is a replay of real poses pulled from the accepted run below — not a staged recording.

| | nominal (uncalibrated) | self-calibrated | true geometry (reference) |
| --- | --- | --- | --- |
| position RMS vs. ground truth | 2.05 mm | **0.18 mm** | 0.11 mm |
| position P95 | 2.97 mm | 0.27 mm | 0.21 mm |
| held-out position RMS | 2.63 mm | 0.41 mm | — |

Babble took 15.7 minutes against URSim UR20 over the real `ur_robot_driver` ROS 2 Jazzy stack (not a lower-level/native
interface), with no protective stops or errors. Full provenance, for anyone who wants to check it rather than take the
numbers on faith:

- [`summary.json`](evidence/stage_b_20261208_103914/summary.json) — the full outcome: acceptance criteria, residuals,
  per-joint corrections, precision vs. ground truth.
- [`library.log`](evidence/stage_b_20261208_103914/library.log) — every move and measurement the library made, with
  real `ros2_control` controller names and goal statuses.
- [`driver.log`](evidence/stage_b_20261208_103914/driver.log) — the UR ROS 2 driver's own log for the run.
- [`ur20.calibrated.yaml`](evidence/stage_b_20261208_103914/ur20.calibrated.yaml) /
  [`ur20.calibrated.urdf`](evidence/stage_b_20261208_103914/ur20.calibrated.urdf) — the solved output, exactly as it
  would write on a real robot.

Status beyond this run: the pipeline also passes in simulation across eight different arms (UR3/5/10/20, Panda,
xArm7, Kinova Jaco, Unitree Z1, Reach Bravo7). It has not yet run against physical hardware.

## What using it looks like

Illustrative only — this is the shape of the API, not a runnable snippet in this repo. The real library is a
[`uv`](https://docs.astral.sh/uv/) workspace (Python 3.10+, two packages: `graph_calibration` and `robot_hal`), so on
your side it would just be `uv sync` against a `pyproject.toml` pointing at it:

```python
from graph_calibration import AdjustGraph, BabbleSettings, Orchestrator, WorkspaceBox

with Orchestrator("my_robot.urdf") as orchestrator:
    orchestrator.setup()                          # detects the driver type, checks tool0 against the controller

    # WorkspaceBox is the min/max corners (x, y, z, in meters) of the region babble is allowed to move the arm
    # within — here a 2m x 2m x 1.5m box in front of the robot's base.
    box = WorkspaceBox((-1.0, -1.0, 0.0), (1.0, 1.0, 1.5))
    orchestrator.babble(BabbleSettings(workspace=box, cell=(), clearance_m=0.05, velocity_fraction=0.1),
                        "runs/my_run", sensor_kwargs={"declared_topics": ["/camera/marker_pose"]})
    result = AdjustGraph(orchestrator.parser).run("runs/my_run.json", "runs", stem="my_robot.calibrated")
```

Requirements on your side, if you were running it: `ros2_control` up with the arm's trajectory controller active, and
an external pose sensor (camera + fiducial, laser tracker, motion capture) publishing `geometry_msgs/PoseStamped`.

## Interested?

If you'd like to evaluate this on real hardware, or want access to the library under an NDA/eval agreement, reach out
<!-- add your preferred contact (email, GitHub profile, etc.) here before publishing -->.
