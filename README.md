# Self-Calibrating Robot Arm — Results

A kinematic self-calibration pipeline for ROS 2 arms: a robot explores its own workspace ("babble"), measures itself
against an external precision sensor, and solves for a corrected URDF — no CAD, no manual measurement, no vendor
calibration rig.

**This repository is evidence, not the implementation.** The library itself (`graph_calibration` + `robot_hal`) is
private while we're pre-licensing/pre-partnership. Everything below is from one real run of that library, not a
staged recording or made-up numbers — but the robot in it is **URSim** (UR's own simulator), not physical hardware,
and the nominal error it corrects below was injected into the URDF on purpose, for the solve to find. It has not yet
run on a physical arm. What's real is everything the run went through to get there: the actual `ur_robot_driver` /
`ros2_control` ROS 2 Jazzy stack, the actual controller manager, and the actual safety monitor — exactly what a run
on a UR5 or UR10 in your lab would go through. Full raw provenance is here so none of this has to be taken on faith:
logs, the exact accepted model, the run's outcome file, and the videos.

## Demo

*If a player below doesn't load, an aggressive ad/tracker blocker (Brave Shields' default settings are known to do
this) may be blocking GitHub's own video-attachment domain — try disabling it for github.com, or grab the same clips
directly from [`media/`](media/).*

<table>
<tr><td>

https://github.com/user-attachments/assets/3c5e466e-fab5-4beb-a0bf-5d4f997224bc

Babble exploring a UR20's workspace, driven through the real `ur_robot_driver` / `ros2_control` stack on URSim.

</td><td>

https://github.com/user-attachments/assets/76f84c1b-4ede-4fff-abfe-90f5437e80f2

3D replay of a pure-simulation run (no ROS), showing the same pipeline on a different seed.

</td></tr>
</table>

## Evidence: a full run through the real driver stack

The clip on the left is a replay of the actual poses this run took (simulated UR20, simulated camera) — not a staged
recording.

| | nominal (uncalibrated) | self-calibrated | true geometry (reference) |
| --- | --- | --- | --- |
| position RMS vs. ground truth | 2.05 mm | **0.18 mm** | 0.11 mm |
| position P95 | 2.97 mm | 0.27 mm | 0.21 mm |
| held-out position RMS | 2.63 mm | 0.41 mm | — |
| orientation RMS vs. ground truth | 2.83 mrad | 2.37 mrad | — |

Orientation improves by less than position because the simulated camera's own orientation noise (2 mrad, set in the
scenario) is close to the size of the error being corrected — there isn't much signal left under that floor. A
sensor with better angular precision (a laser tracker, or a tracked system like OptiTrack) would show a bigger gap
here; this run's camera wasn't chosen for that.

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

The logs also show the library catching problems on its own, mid-run, with no one watching:

```
SensorAccuracyWarning: using /camera/marker_pose, which resolves 0.663mm, not the 0.500mm target.
calibration runs, but can't detect corrections smaller than that

'camera_color_optical_frame' isn't connected to the robot's TF tree, treated as fixed in the cell. if the sensor
is mounted on the robot, publish its mount transform (static_transform_publisher) so it's measured as eye-in-hand
```

Status beyond this run: the pipeline also passes in simulation across eight different arms (UR3/5/10/20, Panda,
xArm7, Kinova Jaco, Unitree Z1, Reach Bravo7). It has not yet run against physical hardware.

## What happens on your robot

The same protections exercised in the run above apply to any robot this runs on:

- **Speed:** every move is planned at a fraction of the URDF's own velocity/acceleration limits (10% in the run
  above) — the arm moves slowly, not at the limits it's rated for.
- **Workspace:** every candidate pose is checked against a declared workspace box and cell fixtures before it's ever
  commanded; poses that fail either check are never sent to the robot.
- **Stopping:** a safety monitor watches every joint state for the whole run — stale or NaN feedback, limit
  violations, tracking error, torque drift, or the driver reporting its own protective stop — and switches the robot
  to a safe stop the instant any of them trips, through `ros2_control`'s controller manager (it deactivates the
  trajectory controller rather than issuing a motion command into a fault).
- **The operator:** none of the above replaces a person at the e-stop — see below.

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

I'd like to run this on a UR5 or UR10 in person, with your operator at the e-stop the whole time — the library stays
private, nothing to sign. One run like the one above is about 15 minutes of actual robot motion once babble starts;
count on more like an hour with setup. What it needs from your side:

- A UR5 or UR10 with `ur_robot_driver` already running.
- An operator present, clear space around the arm, and the e-stop in reach for the whole run.
- A pose sensor: a camera and a fiducial marker works, or an existing tracked system — `robot_hal` already
  auto-detects OptiTrack and Qualisys motion-capture servers on the network, so if your cell has one of those
  publishing poses, that may already be enough.

Reach out at [kempel.j@northeastern.edu](mailto:kempel.j@northeastern.edu) and I can work around your schedule.
