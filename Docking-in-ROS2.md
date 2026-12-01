# Docking in ROS 2

Automatic docking and charging for Seggy, a differential-drive ROS 2 robot.
This page tracks the architecture, configuration, test procedure, and observed results.

**Contents:**

- [Status](#status)
- [Architecture](#architecture)
  - [Velocity commands and safety](#velocity-commands-and-safety)
  - [Frames and dock poses](#frames-and-dock-poses)
  - [Battery integration](#battery-integration)
- [Relevant files](#relevant-files)
- [Configuration assessment and proposed Phase 1](#configuration-assessment-and-proposed-phase-1)
- [Simulation docking area](#simulation-docking-area)
  - [World validation and preview](#world-validation-and-preview)
- [Testing commands](#testing-commands)
  - [Environment and bringup](#environment-and-bringup)
  - [Inspect interfaces, lifecycle, routing, and battery](#inspect-interfaces-lifecycle-routing-and-battery)
  - [Dock and undock after configuration approval](#dock-and-undock-after-configuration-approval)
  - [Acceptance checks](#acceptance-checks)
  - [Navigation trial at corrected bay](#navigation-trial-at-corrected-bay)
  - [Second navigation trial after station relocation](#second-navigation-trial-after-station-relocation)
- [Results log](#results-log)
- [LiDAR V-target precision docking](#lidar-v-target-precision-docking)
  - [Rear LiDAR gap configuration](#rear-lidar-gap-configuration)
- [Rectangular LiDAR dock detector](#rectangular-lidar-dock-detector)
  - [Node and configuration](#node-and-configuration)
  - [Build, run, and inspect](#build-run-and-inspect)
  - [Validation results](#validation-results)
  - [Detection validation during motion](#detection-validation-during-motion)
  - [Ten random moves within two metres](#ten-random-moves-within-two-metres)
  - [Rough staging and reverse-approach detection envelope](#rough-staging-and-reverse-approach-detection-envelope)
- [Nav2 integration proposal — 2026-11-07](#nav2-integration-proposal--2026-11-07)
  - [Source and compatibility](#source-and-compatibility)
  - [Architecture and pose contract](#architecture-and-pose-contract)
  - [Proposed changes](#proposed-changes)
  - [Testing and acceptance](#testing-and-acceptance)
- [Inward dock-heading convention — 2026-11-07](#inward-dock-heading-convention--2026-11-07)
- [Human-friendly detector parameters — 2026-11-07](#human-friendly-detector-parameters--2026-11-07)
- [V joint refinement — 2026-11-07](#v-joint-refinement--2026-11-07)
- [Multiple docks and profile rename — 2026-11-07](#multiple-docks-and-profile-rename--2026-11-07)
- [Named-dock Nav2 plugin implementation — 2026-11-07](#named-dock-nav2-plugin-implementation--2026-11-07)
- [Seggy simulation bringup and action trials — 2026-11-07](#seggy-simulation-bringup-and-action-trials--2026-11-07)
  - [Staging and tuning](#staging-and-tuning)
  - [Actual Nav2 action results](#actual-nav2-action-results)
  - [Evidence and remaining issues](#evidence-and-remaining-issues)
- [Real Seggy staging assessment — 2026-11-07](#real-seggy-staging-assessment--2026-11-07)
- [Real Seggy move to staging — 2026-11-07](#real-seggy-move-to-staging--2026-11-07)
  - [Draggy bar comparison — 2026-11-08](#draggy-bar-comparison--2026-11-08)
  - [Seggy rear-bar baseline — 2026-11-08](#seggy-rear-bar-baseline--2026-11-08)
- [Real Nav2 staging and docking attempt — 2026-11-08](#real-nav2-staging-and-docking-attempt--2026-11-08)
- [Local real-robot detector survey — 2026-11-08](#local-real-robot-detector-survey--2026-11-08)
- [Manual forward-facing detection recording — 2026-11-08](#manual-forward-facing-detection-recording--2026-11-08)
- [Forward docking configuration — 2026-11-08](#forward-docking-configuration--2026-11-08)
- [Real forward docking action trial — 2026-11-08](#real-forward-docking-action-trial--2026-11-08)
- [Persistent real-bay Nav2 integration — 2026-11-08](#persistent-real-bay-nav2-integration--2026-11-08)
  - [Incomplete hardware startup investigation](#incomplete-hardware-startup-investigation)
  - [Successful forward docking through the normal server](#successful-forward-docking-through-the-normal-server)
- [Approach and arrival tracing — 2026-11-09](#approach-and-arrival-tracing--2026-11-09)
- [Real Seggy docking endurance test](#real-seggy-docking-endurance-test)
  - [Hardware staging and approach guards](#hardware-staging-and-approach-guards)
  - [Per-bay charging stop delay](#per-bay-charging-stop-delay)
- [Later phases](#later-phases)
- [Direct firmware square test — 2026-11-18](#direct-firmware-square-test--2026-11-18)
- [Per-wheel low-speed enforcement — 2026-11-18](#per-wheel-low-speed-enforcement--2026-11-18)
- [Nav2 and docking speed minimums — 2026-11-18](#nav2-and-docking-speed-minimums--2026-11-18)
- [Alignment angular parameter names — 2026-11-18](#alignment-angular-parameter-names--2026-11-18)
- [Relaxed lateral approach guard — 2026-11-18](#relaxed-lateral-approach-guard--2026-11-18)
- [References](#references)

-------------

## Status

As of 2026-11-07: normal Seggy simulation now includes named LiDAR docking. Actual Nav2 docking and forward undocking succeeded at both bays; repeat V docking succeeded without retries. See the simulation action-trials section for measured errors, the initial failed trial and remaining limitations. Earlier assessments below are retained as history.

As of 2026-11-07: Named-dock integration now builds against the Nav2 compatibility overlay. Detector selection, plugin loading, namespace isolation and server lifecycle checks pass. Full Nav2 docking/undocking motion trials remain outstanding. See the named-dock implementation section below; older assessments are retained as history.

As of 2026-11-05: the test world has a rectangular reverse-docking bay and the
standalone LiDAR detector has been implemented and tested stationary and during
bounded simulated translation and rotation. A subsequent ten-position random test
found that detector coverage is poor across the sampled 2 m area (see results below).
Nav2 docking configuration remains unchanged. Controlled reverse approaches used
a separate simulator-reference survey controller; detector-driven docking is not
yet validated.
A Nav2 drive-to-bay trial succeeded on 2026-11-05. This was navigation, not a
DockRobot reverse-docking trial; docking and undocking actions remain untested.

Environment inspected: Ubuntu 26.04.1, ROS 2 Lyrical, workspace `/home/sergei/robot_ws`.
Nav2 and docking Debian packages report version `1.5.2-2resolute` with build timestamp suffixes.

## Architecture

Use Nav2's existing docking framework and plugins. The installed ROS packages are named
`opennav_docking`, `opennav_docking_core`, and `opennav_docking_bt`.
`nav2_msgs` provides the `DockRobot` and `UndockRobot` actions.

Available plugins, confirmed in `/opt/ros/lyrical/share/opennav_docking/plugins.xml`:

- `opennav_docking::SimpleNonChargingDock`: Phase 1 fixed-pose docking.
- `opennav_docking::SimpleChargingDock`: Phase 2 charging verification.
- `opennav_docking::TestFailureDock`: framework testing plugin.

Seggy already starts `docking_server` through the shared Nav2 launch, in both composed
and standalone modes. The existing Nav2 lifecycle manager includes it. Do not launch a second instance.

### Velocity commands and safety

The existing configured navigation pipeline is:

```text
controller_server / behavior_server
  -> cmd_vel_raw
  -> velocity_smoother
  -> cmd_vel_smoothed
  -> collision_monitor
  -> cmd_vel_nav
  -> twist_mux
  -> diff_cont/cmd_vel
  -> ros2_control differential-drive controller
```

The pipeline uses `geometry_msgs/msg/TwistStamped`.
Docking currently lacks the `cmd_vel -> cmd_vel_raw` remap used by navigation.
Its default `cmd_vel` route enters the mux generic input and bypasses the navigation
smoother and collision monitor. Proposed correction: add that remap to the docking
node in both launch paths.

Preserve mux priorities and locks: navigation 20, tracker 30, keyboard 90,
joystick/tablet 100, pause lock 100, loop-closure lock 200.
Avoid independent navigation goals while docking is controlling the robot; docking's
own navigation to staging is part of its action sequence.

### Frames and dock poses

Proposed Phase 1: a fixed dock instance named `home_dock` in `map`, with pose
`[x, y, yaw]`. The practice area below supplies a world-coordinate reference;
verify map/world alignment and staging clearance before configuring the dock. Use `odom` for local docking control and `base_link` as base.
Start with an unobstructed virtual dock; charging hardware is outside scope.

### Battery integration

Configured topics relative to the robot namespace:

| Topic | Interface / source |
| --- | --- |
| `battery/battery_state` | `sensor_msgs/msg/BatteryState`; Gazebo bridge in simulation |
| `battery/battery_state` | Same message; compatibility node on hardware |
| `battery/raw_battery_states` | `control_msgs/msg/BatteryStateArray`; hardware broadcaster |
| `battery/aggregate_state` | Hardware broadcaster aggregate output |

The hardware compatibility node selects `main_battery` and converts percentage
from the broadcaster's 0..100 convention to 0..1.
The existing Gazebo linear-battery configuration enables recharge and topic-controlled
recharge. Verify actual Gazebo endpoints and battery current sign before Phase 2.
Do not add a competing publisher on the existing battery topic.

## Relevant files

Paths below are relative to `/home/sergei/robot_ws/src/articubot_one`.

| File | Responsibility |
| --- | --- |
| `robots/seggy/launch/seggy_sim.launch.py` | Simulation wrapper |
| `robots/seggy/launch/seggy.launch.py` | Robot bringup, localization, navigation |
| `robots/seggy/launch/seggy.drive.launch.py` | Physical/simulated drive selection |
| `launch/drive_sim.launch.py` | Gazebo, bridge, controllers, mux, EKF |
| `launch/navigation.launch.py` | Robot-specific Nav2 parameters and composition |
| `launch/navigation_launch.py` | Nav2 nodes, docking server, lifecycle management |
| `robots/seggy/config/nav2_params.yaml` | Seggy navigation and docking parameters |
| `robots/seggy/config/controllers.yaml` | Drive limits and hardware battery broadcaster |
| `launch/twist_mux.launch.py`, `config/twist_mux.yaml` | Stamped command arbitration |
| `config/gz_ros_bridge.yaml` | Simulation battery and sensor bridges |
| `description/battery.xacro` | Gazebo battery and recharge settings |
| `articubot_one/battery_state_compat.py` | Hardware BatteryState compatibility output |

The workspace `sim.sh` currently launches Turtle, not Seggy.

## Configuration assessment and proposed Phase 1

Current docking parameters select `SimpleChargingDock`, require an external detection
pose, disable battery/stall detection, and leave dock instances commented out.
This does not provide a ready fixed-pose dock.

Proposed minimal changes, pending approval:

1. Replace only Seggy's docking plugin block with `SimpleNonChargingDock`.
2. Disable external pose detection and stall detection.
3. Define `home_dock` with a verified map pose and an unobstructed staging offset.
4. Route docking commands to `cmd_vel_raw` in composed and standalone launch paths.
5. Use conservative approach speed around 0.05 m/s and an adequate undocking timeout.
6. Reuse existing bringup and lifecycle management; no additional docking server.

Do not copy Jazzy or Rolling configurations without checking the installed Lyrical interfaces.
The installed plugin supports `dock_direction` and `rotate_to_dock`; check these instead
of assuming the existing server-level `dock_backwards` parameter is effective.
Current docking speed is 0.15 m/s, exceeding Seggy's configured forward limit of
0.1 m/s; reverse limit is 0.05 m/s. The smoother runs at 6 Hz versus docking's
configured 60 Hz. Observe response before changing shared tuning.
Begin with a single unnamespaced robot because some Nav2 topics are absolute and
the simulation wrapper fixes the empty namespace.

## Simulation docking area

`assets/worlds/test_robot_world.sdf` contains a static model named
`seggy_docking_area`, made entirely of visual markings without collision geometry.
It is preparation for fixed-pose experiments, not a charger or a configured Nav2 dock.
All robots using this shared world will see these markings.

The latest user-corrected bay model pose is `-1 3 0 0 0 0`. This pose was
confirmed in the running Gazebo world for the second trial on 2026-11-05. The bay origin represents
the intended final parked robot XY position and heading.

| Reference | Gazebo world X (m) | Gazebo world Y (m) | Parked robot yaw (rad) |
| --- | --- | --- | --- |
| Final parked pose, green cross | -1 | 3 | 0 |
| Staging reference, blue cross | -0.2 | 3 | 0 |

The current bay yaw is 0 degrees. Bay-local +X points along Seggy's forward axis
when parked. The staging cross is 0.8 m along +X; Seggy faces the same direction
at both crosses and drives backward along -X into the bay. Undocking moves forward.
This supersedes any assumption of forward docking in the initial proposal.
The future plugin configuration must use Lyrical's backward-docking convention;
these robot headings are not yet a verified plugin dock-pose configuration.

The dark floor marking is 1.8 m long and 1.0 m wide, spanning local X from -0.4 to
1.4 m. Yellow side/rear lines outline it; a white arrow points from staging toward
the green cross. The open end is on +X. The markings are raised a few millimeters
above the ground for visibility and cannot obstruct wheels or create physical contact.
The original visual-only addition had no wall, charging behavior, or AprilTag.
The user subsequently added two collidable V-target walls; see the LiDAR section.

The corrected model pose is in Gazebo world coordinates. Transform it before
using it in Nav2 if the ROS map is differently aligned. At the beginning of the
first 2026-11-05 navigation trial, Gazebo robot XY was approximately (-0.025085, -0.006069)
while map XY was (0, 0), with matching yaw near 0.3427 rad. The navigation trial
therefore used an approximate map target (0.025085, 3.006069), yaw 1.0 rad. This
small initial alignment estimate is not a persistent world-to-map TF calibration.

### World validation and preview

Offline validation performed successfully:

```bash
cd ~/robot_ws
source /opt/ros/lyrical/setup.bash
export SDF_PATH="$HOME/robot_ws/src/articubot_one/assets"
gz sdf --check src/articubot_one/assets/worlds/test_robot_world.sdf
```

`SDF_PATH` resolves existing construction-cone model includes for the standalone
validator. Without it, the validator reports unresolved model URIs even though its
exit status is zero; inspect its output for `Valid.`.
An existing unmatched trailing `</xml>` was removed so the document is well formed.
XML inspection also confirmed eleven docking visuals and no docking collisions.

To see the updated world through Seggy bringup, build/source the package and restart
the simulation as described below. Changes to the source SDF are not injected into
an already running Gazebo world. The loaded model pose has been queried successfully; runtime appearance has not
been visually inspected.

## Testing commands

The commands below are a planned procedure, not evidence of successful execution.
Run graph inspection first. Motion commands require the approved Phase 1 configuration
and the intended Gazebo instance. Do not run them against physical hardware by accident.

### Environment and bringup

```bash
cd ~/robot_ws
source /opt/ros/lyrical/setup.bash
source install/setup.bash
ros2 launch articubot_one seggy_sim.launch.py
```

If configuration was changed, build and source the affected package before bringup.
Choose a stable map/localization setup and verify `map -> odom -> base_link`.

### Inspect interfaces, lifecycle, routing, and battery

```bash
ros2 pkg prefix opennav_docking
ros2 interface show nav2_msgs/action/DockRobot
ros2 interface show nav2_msgs/action/UndockRobot
ros2 node list
ros2 action list -t
ros2 lifecycle get /docking_server
ros2 node info /docking_server
ros2 topic info /cmd_vel_raw --verbose
ros2 topic info /cmd_vel_smoothed --verbose
ros2 topic info /cmd_vel_nav --verbose
ros2 topic info /diff_cont/cmd_vel --verbose
ros2 topic info /battery/battery_state --verbose
ros2 topic echo /battery/battery_state --once
ros2 run tf2_ros tf2_echo map base_link
```

Confirm stamped message types, active safety nodes, simulation clock, valid scans,
and docking output connected to the smoother input. Check installed CLI help if a
command option differs; `ros2 action list` in this installation rejects `--no-daemon`.

### Dock and undock after configuration approval

Start near the verified staging pose to isolate local docking control:

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  '{use_dock_id: true, dock_id: home_dock, navigate_to_staging_pose: false}' --feedback
```

Then test navigation to staging from farther away:

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  '{use_dock_id: true, dock_id: home_dock, navigate_to_staging_pose: true, max_staging_time: 120.0}' --feedback
```

Undock, using the proposed plugin instance name `simple_non_charging_dock`:

```bash
ros2 action send_goal /undock_robot nav2_msgs/action/UndockRobot \
  '{dock_type: simple_non_charging_dock, max_undocking_time: 60.0}' --feedback
```

Confirm action names with `ros2 action list -t`. Adjust namespaces and plugin instance
name to the final configuration. Record the action result, error code, retries,
measured final pose, and elapsed time. CLI interruption alone is not a verified action
cancellation test; use an action client that requests cancellation and checks the response.

### Acceptance checks

- Dock locally from staging, then dock using Nav2 navigation to staging.
- Confirm success result and measured position within the configured docking threshold;
  inspect yaw alignment separately.
- Undock to the expected staging pose within configured tolerances.
- Repeat dock/undock cycles and verify reliable stopping.
- Verify action cancellation and existing mux overrides/locks.
- Keep collision monitoring active throughout; do not bypass it to force success.

### Navigation trial at corrected bay

This first trial used the previous bay pose `(0, 3, yaw=1.0)`. The second trial
below uses the latest bay pose; do not reuse the first trial's goal for it.

On 2026-11-05, the running graph confirmed simulated Seggy, active Nav2 actions,
and `use_sim_time=true`. Gazebo reported the loaded bay at `(0, 3, yaw=1.0)`.
The existing docking plugin still requires external detections, so the requested
move used `NavigateToPose` through the existing navigation safety pipeline.
No docking parameters or controller settings were changed.

Equivalent navigation command for this trial's approximate map alignment:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  '{pose: {header: {frame_id: map}, pose: {position: {x: 0.025085, y: 3.006069, z: 0.0}, orientation: {z: 0.4794255386, w: 0.8775825619}}}}' --feedback
```

A temporary rclpy client sent and monitored the goal. The first client invocation
failed during use_sim_time initialization before sending any goal; correcting the
initialization allowed the trial to run. Nav2 accepted the goal, performed one
recovery, and returned `SUCCEEDED` (action status 4), error code 0, empty error message.
Final map pose: `(0.067743, 3.023131)`, yaw approximately 1.07997 rad. XY error relative
to the requested map goal was about 0.046 m; heading error about 0.080 rad.
A post-action Gazebo query reported world XY `(-0.001030, 2.978620)`, yaw
`1.079670`: approximately 2.1 cm from the bay origin. The post-action
`/diff_cont/cmd_vel --once` query timed out without a new command, so it did not
independently establish zero velocity.
The live goal checker tolerances were 0.3 m XY and 0.1 rad yaw. A successful navigation
result does not establish precision reverse docking or charging contact.

Trial client: `/tmp/seggy_navigate_bay.py`; output: `/tmp/seggy_navigate_bay.log`.
These temporary files are not installed project utilities.

### Second navigation trial after station relocation

The latest station pose `(-1, 3, yaw=0)` was confirmed in the source SDF and the
running Gazebo world. Seggy had restarted near its initial pose. Simulated time
was enabled. Using the measured initial map/world translation, the map goal was
`(-0.974915, 3.006069, yaw=0)`.

The direct goal encountered repeated recoveries around the test-world box and was
explicitly cancelled; the server acknowledged cancellation and returned status 5.
Two subsequent NavigateToPose goals routed through open map waypoints `(0.3, 0.5,
yaw=0)` and `(0.3, 3.0, yaw=pi/2)`; both succeeded. The next final approach aborted
(status 6) near the bay after further recoveries. Its result carried error code 0,
so action status was needed to distinguish it from success. One bounded retry to
the same final goal succeeded (status 4, error code 0).

Final ROS map pose was approximately `(-0.795050, 3.097941, yaw=-0.090145)`, about
0.202 m from the requested map goal. A subsequent Gazebo query reported world pose
`(-0.848988, 3.081770, yaw=-0.076445)`, about 0.172 m from the actual bay origin.
Map and world measurements are reported separately; the initial alignment estimate
is approximate and can drift with localization.

This meets the current navigation goal tolerances (0.3 m XY, 0.1 rad yaw), but does
not establish precision reverse docking. Repeated recoveries and the aborted
approach remain issues for later navigation tuning. No controller parameters,
safety routing, or docking configuration were changed for this experiment.

Equivalent final goal (only valid for this trial's map alignment):

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  '{pose: {header: {frame_id: map}, pose: {position: {x: -0.974915, y: 3.006069, z: 0.0}, orientation: {z: 0.0, w: 1.0}}}}' --feedback
```

Temporary logs: `/tmp/seggy_navigate_bay_trial2.log`,
`/tmp/seggy_bay_waypoint.log`, `/tmp/seggy_bay_waypoint2.log`,
`/tmp/seggy_navigate_bay_trial2_final.log`, and `/tmp/seggy_bay_final_retry.log`.

## Results log

| Date | Check | Observed result |
| --- | --- | --- |
| 2026-11-05 | OS and installed packages | Ubuntu 26.04.1; Lyrical docking packages and both simple plugins installed |
| 2026-11-05 | Installed interfaces | DockRobot/UndockRobot action definitions and plugin headers inspected |
| 2026-11-05 | Static launch/configuration review | Docking server already launched and lifecycle-managed; external detection required; no dock instances defined |
| 2026-11-05 | Static velocity routing review | Docking lacks remap into navigation smoother/collision-monitor path |
| 2026-11-05 | ROS discovery, domain 0 | No robot nodes found; only `/rosout` and `/parameter_events` observed |
| 2026-11-05 | Live battery/TF/routing | Not verified: robot graph unavailable during assessment |
| 2026-11-05 | Reverse-docking world preparation | Added visual-only bay at supplied pose, yaw 0.717822238473 rad, staging 0.8 m forward; Nav2 parameters unchanged |
| 2026-11-05 | World validation | XML parsing and `gz sdf --check` passed with SDF_PATH set; runtime appearance not verified |
| 2026-11-05 | Corrected bay navigation | NavigateToPose succeeded, error 0, one recovery; final map XY (0.067743, 3.023131), about 0.046 m from goal |
| 2026-11-05 | Relocated station navigation | Direct attempt cancelled; two waypoints succeeded; final approach aborted; bounded retry succeeded. Final Gazebo XY (-0.848988, 3.081770), 0.172 m from bay, yaw -0.076445 |
| 2026-11-05 | V-target assessment | Two perpendicular collidable wall segments confirmed in SDF; external-pose detector integration proposed, not implemented or precision-tested |
| 2026-11-05 | Rear LiDAR gap | Reduced Seggy simulation rear gap from 18 to 5 degrees; generated URDF limits verified at +/-177.5 degrees; runtime check pending restart |
| 2026-11-05 | Rectangular detector | Implemented three-face matcher; 10 geometry tests pass; live 113 detections / 118 scans; scan-loss test passes; perception-only |
| 2026-11-05 | Detection during bounded motion | Four Nav2 behavior actions succeeded; detection continuous at ~6 Hz; up to 3.2 cm odom-frame shift observed; post-action settling requires investigation |
| 2026-11-05 | Package rename | Renamed to dock_detector; build and 10 tests passed; package/executable/launch checks passed; live smoke test produced 41 detections from 47 scans including startup |
| 2026-11-05 | Ten random moves within 2 m | 10/10 moves succeeded, 11 attempts, max monitored radius 1.716 m; detection 15.2% moving and 1.0% stopped; broad-area perception validation failed |
| 2026-11-05 | Rough staging survey | 10/10 reference-controlled approaches completed; staging coverage 3.4%, approach 70.2%, final 100%; accepted approach p95 error 1.27 cm / 0.47 deg; all final holds Good |
| 2026-11-05 | Dock/undock motion tests | Not run; implementation pending approval |

Record future results here, including failures and configuration changes. Do not mark
planned commands as passed until their output and robot behavior have been checked.

## LiDAR V-target precision docking

Historical proposal: the V target was replaced by a rectangular backing wall.
See the rectangular detector section for the current implementation and results.

The user reports that LiDAR sees a V-shaped wall behind the robot, aligned with
the dock. Static world inspection confirms two collidable static models:
`dock-bay-wall-1` at `(-1.5, 3.15, 0.25, yaw=+0.785398)` and
`dock-bay-wall-2` at `(-1.5, 2.85, 0.25, yaw=-0.785398)`. Each box measures
`0.5 x 0.1 x 0.5 m`. Their approximately perpendicular faces provide a geometric
landmark for dock position and yaw. The detector must model the visible faces,
not assume their intersection equals the final base_link pose; wall thickness
and the marker-to-robot parking offset matter.

Proposed architecture (not implemented):

```text
/scan + timestamped TF
  -> V-target pose detector
  -> /detected_dock_pose (geometry_msgs/msg/PoseStamped)
  -> SimpleNonChargingDock external pose refinement
  -> Nav2 docking controller, backward approach
  -> existing smoother / collision monitor / mux
```

Reuse the installed docking controller and plugin. The simple plugins accept an
external pose; they do not themselves extract a V from LaserScan. No dedicated
V detector was identified in the inspected workspace. Evaluate an existing
maintained detector for Lyrical compatibility before introducing a small custom
perception node. This can precede AprilTag work; camera detection is not required
for the initial LiDAR experiments.

Detector requirements:

- Search near the expected dock, reject invalid ranges, and cluster scan points.
- Fit two line segments and check angle, dimensions, residuals, point support,
  and proximity to the expected dock; reject unrelated room corners.
- Estimate visible-face intersection and bisector; resolve the 180-degree yaw
  ambiguity using the known dock approach side.
- Define one target-frame convention and a calibrated offset to the desired
  parked robot pose, applying that offset exactly once.
- Handle rear-facing targets across the -pi/+pi scan-index boundary.
- Publish timestamped poses with valid TF, and stop publishing fresh detections
  when the target is lost. Do not refresh old detections with new timestamps.

Seggy's simulated LiDAR now uses 360 horizontal samples over 355 degrees,
from -177.5 to +177.5 degrees, leaving a 5-degree rear gap centered on the
upper-platform support bar. This replaces the conservative 18-degree gap
(previous limits: +/-171 degrees). Range minimum remains 0.3 m and range
resolution remains 0.01 m. These settings do
not establish real precision. Verify both V faces remain visible above the minimum
range and outside robot occlusion at the desired final pose. Prefer continuous
rear sensing while reversing if coverage permits, rather than an initial
observation followed by blind dead reckoning. Verify installed dock_direction /
rotate_to_dock semantics before configuring this behavior.

Begin with perception-only recording from multiple robot offsets and headings.
Compare inferred dock pose to Gazebo ground truth, including noise and partial
visibility. Then test low-speed reverse docking, detection loss and timeout,
repeated success, and final measured XY/yaw error. Collision monitoring remains
active; check clearance to the V so it does not prevent the intended final pose.
Charging/contact confirmation remains a separate Phase 2 requirement.
No scan-based precision, live detection quality, or docking success has been
measured yet. This is a proposed perception extension, not a completed detector.

### Rear LiDAR gap configuration

Changed `robots/seggy/description/robot.urdf.xacro` defaults:

- `lidar_min_angle`: `${-pi + pi * 2.5 / 180.0}` (-177.5 degrees).
- `lidar_max_angle`: `${pi - pi * 2.5 / 180.0}` (+177.5 degrees).

The total excluded rear sector is 5 degrees, not 5 degrees on each side.
This changes the simulated scan field of view; it does not reconfigure the real
LiDAR driver. No scan sample count, range settings, detector, or motion parameters
were changed. The revised gap follows the user's support-bar clearance estimate;
actual visibility still needs checking in the restarted simulation.

Generated the simulation URDF using Xacro and verified its emitted scan limits
numerically. Rebuild/source `articubot_one` and restart Gazebo to apply to the
spawned sensor. A running instance retains its old scan limits until respawned.

```bash
source /opt/ros/lyrical/setup.bash
cd ~/robot_ws
colcon build --packages-select articubot_one
source install/setup.bash
ros2 launch articubot_one seggy_sim.launch.py
```

After restarting, `/scan.angle_min` and `/scan.angle_max` should be approximately
`-3.0979594223` and `+3.0979594223` radians. Inspect with
`ros2 topic echo /scan --once`.

## Rectangular LiDAR dock detector

The user replaced the V with three collidable wall panels forming a rectangular
bay open along +X. Static SDF inspection and live scan fitting confirmed:

| Feature | Current geometry in Gazebo world |
| --- | --- |
| Rear panel | Centre (-1.45, 3.0), thickness 0.05 m, visible inner face x=-1.425 |
| Side panels | Centres (-1.25, 2.45) and (-1.25, 3.55); size 0.45 x 0.05 m |
| Inner rear-wall width | 1.05 m, between y=2.475 and y=3.525 |
| Visible inner side depth | 0.40 m from rear face to open end |
| Parking reference | (-1, 3), yaw 0; 0.425 m forward of rear-face centre |

The original bay-floor markings remain visual only; the three backing panels
are physical obstacles. No world geometry was changed by the detector rework.

### Node and configuration

The reusable package is `/home/sergei/robot_ws/src/dock_detector`. The ROS package,
Python module, executable, and node are named `dock_detector`; the Python class is
`DockDetector`. Seggy uses `target_shape: rectangle`. The earlier V algorithm remains available via `v` with
its own calibrated geometry/offset parameters.

```text
/scan + timestamped TF
  -> valid ranges + prior-based region selection
  -> RANSAC / total least squares line segments
  -> rectangular rear wall AND both side walls
  -> /detected_dock_pose (PoseStamped, odom frame)
```

Acceptance checks cover support, segment continuity, perpendicularity, width,
side depth, corner proximity, expected position, and opening direction. A lone
wall, missing face, L corner, or wrong-sized template is rejected. A matching bay
near the prior can still be ambiguous; this is not arbitrary object recognition.

`config/seggy.yaml` defines the 1.05 m width, 0.40 m depth, 0.10 m dimension
tolerance, and 0.425 m parking offset. The expected dock pose in `map` is only a
coarse association prior. Live observations determine the output. The node never
reads Gazebo ground truth or sends motion commands.

Output +X is Seggy's desired parked forward direction, toward the opening. The
output is already the desired base_link parking XY, not the rear wall centre.
Set downstream plugin detection transforms to identity if adopting this convention;
do not apply the offset twice. Backward plugin direction semantics still require
validation before motion integration.

Topics relative to the namespace:

- `scan`: LaserScan input, sensor-data QoS.
- `detected_dock_pose`: timestamped parking PoseStamped, volatile publisher.
- `dock_detector/detected`: Bool detection status.
- `dock_detector/markers`: MarkerArray; green fitted faces and blue parking arrow.

No fresh pose is emitted when matching fails. Measurement timestamps are preserved.
Exact-time TF is required; the newest scan is retried briefly when TF is delayed.
Old scans are rejected and a steady-clock watchdog clears status after scan loss,
even if simulation time pauses. Detection markers expire/clear. Parameters are
startup-only; restart the detector after editing them. Motion distortion within
individual scans is not compensated.

### Build, run, and inspect

```bash
cd ~/robot_ws
source /opt/ros/lyrical/setup.bash
colcon build --packages-select dock_detector
source install/setup.bash
ros2 launch dock_detector detector.launch.py
```

In another sourced terminal:

```bash
ros2 topic echo /detected_dock_pose
ros2 topic echo /dock_detector/detected
ros2 topic hz /detected_dock_pose
```

In RViz add Pose on `/detected_dock_pose` and MarkerArray on
`/dock_detector/markers`. Use a TF-connected fixed frame such as `odom`.
Optional launch arguments: `params_file`, `namespace`, `use_sim_time`.

On 2026-11-05 the package was renamed to `dock_detector` to reflect support for both
V and rectangular targets. Package/module/resource directories, entry point,
launch/config node names, Python imports/class, tests, topic examples, and result
paths were updated together. The public pose topic remains `detected_dock_pose`;
private topics now resolve to `/dock_detector/detected` and `/dock_detector/markers`.
Re-source `~/robot_ws/install/setup.bash` in existing terminals. Old generated
build/install outputs were preserved at `/tmp/dock-detector-rename-a8x96uwp/`,
outside the active package index; no compatibility alias is installed.

The renamed package built successfully, all ten geometry tests passed, and installed
package/executable discovery and launch arguments were verified. A perception-only
8-second live smoke test received 47 scans and published 41 poses including TF
startup. No motion was commanded. Both shape algorithms are unchanged.
Avoid multiple detector publishers on the pose topic. The short validation runs
were stopped on completion; launch explicitly for continuous use.

### Validation results

On 2026-11-05:

- Package build and launch argument inspection passed on installed ROS 2 Lyrical.
- Ten geometry tests passed: retained V tests plus rectangular noisy/rotated scans,
  clutter, wrong dimensions/direction/location, missing faces, and a rear blind gap.
- A 20-second stationary live run received 118 scans and published 113 detections,
  including TF startup. Live limits were approximately +/-3.0979595 rad, confirming
  the 5-degree rear gap.
- Mean parking pose in map: (-0.955253, 3.013661), yaw 0.000750 rad.
  Standard deviations: X=0.001254 m, Y=0.003378 m, yaw=0.003843 rad (0.22 degrees).
- A saved scan contained 125 points in the target region. All three wall faces fit;
  maximum per-face RMS residual was approximately 0.010 m.
- Loss test produced 35 poses before this node's scan subscription was disconnected.
  Status cleared to false and no poses were republished after the timeout.

The stationary scatter measures repeatability, not absolute docking accuracy.
ROS map/world alignment has not been calibrated, so the map mean must not be
compared directly with the SDF parking coordinates as an accuracy claim.
These stationary checks were followed by the bounded motion validation below.
Broad approach-distance coverage, occlusions, absolute accuracy, and precision
reverse docking remain untested. No motion was commanded during the stationary
checks; no docking configuration was changed.

```bash
PYTHONPATH=src/dock_detector python3 -m pytest -q src/dock_detector/test
```

Temporary measurement artifacts: `/tmp/probe_rectangle_detector.log`,
`/tmp/rectangle_scan.npz`, `/tmp/rectangular-dock-lidar.png`, and
`/tmp/check_rect_detector_loss.log`. The package README documents the reusable
interfaces and configuration; temporary scripts are not installed utilities.

### Detection validation during motion

On 2026-11-05, Seggy was confirmed in Gazebo at world
`(-0.779343, 3.013200, yaw=-0.015790)`; the bay remained at `(-1, 3, yaw=0)`.
The behavior server used simulation time and collision_monitor was active.
A temporary client started the detector only after checking that no detector
publisher already existed. It checked for an active navigation goal and required
at least ten baseline detections before sending motion.

Sequence: stationary baseline; 0.20 m forward request at 0.04 m/s; hold;
+0.15 rad spin; -0.15 rad spin; reverse by the forward action's measured
0.2029 m displacement; final hold. Each behavior goal retained collision checks.
The existing behavior-server route through cmd_vel_raw, velocity smoother,
collision monitor, and twist mux was preserved.

All four actions returned SUCCEEDED (status 4), error code 0. Linear time allowances
were 25 s and spin allowances 20 s; a separate 45 s wall-clock limit requested
cancellation if needed. No docking action was sent, and no parameters were changed.

| Phase | Detected poses | XY standard deviation (mm) | Yaw standard deviation (deg) | Mean XY change from baseline (mm) |
| --- | --- | --- | --- | --- |
| Baseline | 30 | 1.1 / 2.6 | 0.19 | 0 |
| Forward | 15 | 3.9 / 3.7 | 0.27 | 1.5 |
| Hold farther away | 18 | 8.5 / 4.0 | 0.22 | 28.2 |
| Turn left | 12 | 1.1 / 3.1 | 0.19 | 31.5 |
| Turn right | 13 | 1.7 / 2.3 | 0.19 | 32.1 |
| Reverse | 24 | 9.9 / 3.4 | 0.30 | 25.0 |
| Final hold | 31 | 2.0 / 3.0 | 0.23 | 3.0 |

Including warmup, 165 poses and 166 scans were observed. The largest consecutive
measurement gap after warmup was 0.168 s, consistent with the 6 Hz scan stream.
Per-phase scan/pose counts can differ by one due to callback boundaries; these
counts should not be interpreted as per-phase detection rates.

**Outcome:** detection continued through the commanded motion, but precision
accuracy is not established. The fixed dock estimate shifted by up to 3.2 cm in
odom while the robot was farther away, then returned within 3 mm of the baseline
mean. Separate odometry error, timestamp alignment, and fitting bias using
synchronized independent ground truth before claiming precision docking.

A further motion-control limitation was observed: the forward action reported
success at 0.2029 m displacement, but the robot continued to a settled displacement
of about 0.2783 m. The reverse leg likewise settled beyond its action-end pose.
Action completion must not be treated as a settled position for precision control.
The measured return used the earlier action-end distance, so the robot did not
return exactly to its starting pose.

Final Gazebo world pose was `(-0.724945, 3.015040, yaw=-0.029854)`; two successive
Gazebo queries agreed, confirming it had settled. This is about 5.4 cm forward
of the starting position. The experiment detector exited after recording results.

Representative action commands (movement; run sequentially in the intended simulation):

```bash
ros2 action send_goal /drive_on_heading nav2_msgs/action/DriveOnHeading \
  '{target: {x: 0.20}, speed: 0.04, time_allowance: {sec: 25}, disable_collision_checks: false}' --feedback
ros2 action send_goal /spin nav2_msgs/action/Spin \
  '{target_yaw: 0.15, time_allowance: {sec: 20}, disable_collision_checks: false}' --feedback
ros2 action send_goal /spin nav2_msgs/action/Spin \
  '{target_yaw: -0.15, time_allowance: {sec: 20}, disable_collision_checks: false}' --feedback
ros2 action send_goal /backup nav2_msgs/action/BackUp \
  '{target: {x: -0.2029}, speed: 0.04, time_allowance: {sec: 25}, disable_collision_checks: false}' --feedback
```

Actual requests were sent by `/tmp/validate_dock_motion.py`, not these CLI commands.
Persistent artifacts are under
`/home/sergei/robot_ws/src/dock_detector/results/2026-11-05-motion/`:
`README.md`, `summary.json`, `samples.jsonl`, and `detection.png`.
Temporary execution log: `/tmp/dock_motion_validation.log`.

### Ten random moves within two metres

On 2026-11-05, Seggy started at map pose
`(-0.694225, 3.029165, yaw=-0.029854)` and Gazebo world pose
`(-0.724945, 3.015040, yaw=-0.029854)`. The test interpreted the requested 2 m
limit as a radius around this initial position. Simulation time and active
collision monitoring were confirmed before movement. No competing navigation
goal or detector publisher was found; the experiment started its own detector.

Ten random XY/yaw goals used NumPy seed `20261105`. XY sampling radius was 1.65 m,
leaving margin for Nav2's current 0.3 m goal tolerance. Headings were uniform on
[-pi, pi]. Candidates needed at least 0.55 m separation from the current robot,
a 0.35 m costmap clearance disk with known costs below 65, and a valid planned
path inside 1.8 m of the initial pose. Runtime map-frame radius was monitored
against 2 m. Each goal allowed two 120-second wall-clock attempts, then 3 s settling
and a 5 s detector observation period. The detector configuration and source were
unchanged throughout; source hashes and configuration are archived with results.

**Navigation result:** all 10 moves succeeded in 11 attempts. Move 2's first
attempt was cancelled after its timeout, then its retry succeeded. Maximum
monitored map-frame radius was 1.7157 m. Existing Nav2 collision checks, velocity
smoothing, collision monitoring, and mux routing remained active.

**Detector result:** the broad-area validation failed. Baseline near the bay was
30/30 scans (100%). During motion it was 457/3003 (15.2%); during stationary
five-second holds it was 3/299 (1.0%). Only the first stop had any detections,
and those occurred on 3 of its 30 scans. These are pose-publication coverage
figures, not independently verified true-positive rates.

| Move | Nav attempts | Detected scans during travel | Detected scans at stop |
| --- | --- | --- | --- |
| 1 | 1 | 142/192 (74.0%) | 3/30 (10.0%) |
| 2 | 2 | 231/748 (30.9%) | 0/29 (0.0%) |
| 3 | 1 | 7/245 (2.9%) | 0/30 (0.0%) |
| 4 | 1 | 2/64 (3.1%) | 0/30 (0.0%) |
| 5 | 1 | 2/202 (1.0%) | 0/30 (0.0%) |
| 6 | 1 | 61/464 (13.1%) | 0/30 (0.0%) |
| 7 | 1 | 0/178 (0.0%) | 0/30 (0.0%) |
| 8 | 1 | 1/181 (0.6%) | 0/30 (0.0%) |
| 9 | 1 | 1/378 (0.3%) | 0/30 (0.0%) |
| 10 | 1 | 10/351 (2.8%) | 0/30 (0.0%) |

Saved scan inspection explains part of the loss: the matcher requires the rear
wall and both inner side walls. Stop 2 yielded a usable rear segment and only
one supported side segment; stop 4 yielded only the rear segment. Some other
positions were outside the opening or behind the backing, occluding inner faces.
A visible backing wall alone is insufficient for the current rectangular matcher.
Sporadic accepted poses were not independently ground-truth validated, and map/
odom drift prevents treating pose consistency alone as an accuracy measurement.

Conclusion: the detector works in the earlier near-frontal staging setup but is
not validated for acquisition throughout this random 2 m region. The unchanged
three-face acceptance model has a limited visibility envelope; the random test
must not be reported as a general detector pass. No docking motion was tested.

Final map pose: `(-0.086090, 4.090178, yaw=-1.343188)`.
Final Gazebo world pose: `(-0.130005, 4.023100, yaw=-1.339700)`; two consecutive
queries agreed, confirming settling. The experiment-owned detector exited.

Persistent results:
`/home/sergei/robot_ws/src/dock_detector/results/2026-11-05-random10/`.
This includes `README.md`, `summary.json`, `analysis.json`, `results.csv`,
`observations.jsonl`, ten scan snapshots, `coverage.png`, `scan_snapshots.png`,
configuration and source hashes, the archived motion client, and reporting script.
The client has motion commands and a fixed output directory; review and select
fresh output paths before reusing it. Temporary execution log:
`/tmp/random_dock_validation.log`.

<!-- staging-survey:start -->
### Rough staging and reverse-approach detection envelope

On 2026-11-05 the user requested ten random staging poses within 0.5 m of the blue
cross, with Seggy's rear aimed at the final cross plus a random +/-20-degree error,
followed by motion to the final position. Status: **10/10 trials completed**.

Random seed 20261106 fixes all ten planned poses. Positions use a uniform disk
around world (-0.2, 3), rejecting footprint intersections with the backing.
Forward yaw is atan2(stage_y - 3, stage_x + 1) plus uniform +/-20 degrees.
Actual settled positions and rear-aiming errors are recorded for each trial.

Motion uses direct stamped `/cmd_vel_raw` through the existing smoother, collision
monitor, and twist mux. Linear requests are capped at 0.065 m/s repositioning and
0.035 m/s reversing; angular requests are capped at 0.08 rad/s. Gazebo ground
truth supplies the motion reference. **Detection does not steer these approaches**:
this experiment surveys perception along controlled docking paths, not autonomous
perception-driven docking. Each trial holds 5 s at staging and 5 s at the final
position. Settled final motion tolerance is 4 cm / 3 degrees.

Every scored scan is associated with simulator robot coordinates, including scans
without a detection. Detected dock poses are transformed through scan-time body/
odom TF and interpolated simulator poses, using planar projection. This separates
map/odometry drift from detector fitting. Unbracketed ground truth is accepted
only within 40 ms; reference interpolation intervals above 200 ms are rejected.

Provisional simulation ratings:

- Good: >=90% coverage, position-error p95 <=5 cm, yaw-error p95 <=3 degrees,
  maximum pose gap <=0.5 s.
- Usable: >=70% coverage, p95 <=10 cm / 5 degrees, maximum pose gap <=1 s.
- Poor: otherwise. Each individual coordinate is marked accurate only when both
  the 5 cm and 3-degree error bounds are met; missed scans remain in denominators.

These benchmarks do not establish charging hardware tolerances. Gaps before first
acquisition count against the complete approach rating. Tracking after stable acquisition is rated separately. Stable acquisition requires
five accurate estimates in six consecutive scans spanning at most 1.1 s.
Aggregate pose gaps use the largest within-trial gap, excluding repositioning
and simulator downtime.

| Trial | Actual stage XY (world m) | Rear-aiming error | Staging rating | Whole approach | Tracking after stable acquisition | Final hold |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | (-0.078, 3.075) | -6.8 deg | Poor (0%) | Poor (77%) | Good (99%) | Good (100%) |
| 2 | (-0.220, 3.384) | 4.5 deg | Poor (0%) | Poor (69%) | Poor (78%) | Good (100%) |
| 3 | (-0.133, 3.130) | 6.9 deg | Poor (0%) | Poor (79%) | Good (99%) | Good (100%) |
| 4 | (0.169, 3.056) | -2.7 deg | Poor (0%) | Poor (65%) | Good (100%) | Good (100%) |
| 5 | (-0.122, 2.999) | 14.8 deg | Poor (0%) | Poor (80%) | Good (99%) | Good (100%) |
| 6 | (0.003, 2.641) | 0.2 deg | Poor (0%) | Poor (62%) | Good (100%) | Good (100%) |
| 7 | (0.137, 3.343) | 17.3 deg | Poor (0%) | Poor (59%) | Good (99%) | Good (100%) |
| 8 | (0.060, 2.627) | 7.3 deg | Poor (0%) | Poor (60%) | Good (98%) | Good (100%) |
| 9 | (-0.439, 2.889) | -11.5 deg | Poor (27%) | Usable (96%) | Good (100%) | Good (100%) |
| 10 | (-0.133, 3.290) | 10.0 deg | Poor (7%) | Poor (69%) | Good (99%) | Good (100%) |

Staging: 10/296 scans (3.4% coverage); 10 estimates met the individual accuracy bounds.

Approach: 1545/2201 scans (70.2% coverage); 1545 estimates met the individual accuracy bounds.

Final hold: 299/299 scans (100.0% coverage); 299 estimates met the individual accuracy bounds.

The pilot controller was corrected to latch reached XY before heading alignment;
this happened before scored motion. Session 1 completed trial 1, then the user
closed the simulator during trial 2 positioning. The controller stopped on stale
reference data. Session 2 resumes the same unfinished random poses after the
restart; previous scored data are preserved. Session 2 completed poses 2–8 and 10; pose 9
needed a positioning retry because a long in-place turn was counted as a stall.
Session 3 counted measured angular progress and completed pose 9. Detector source/configuration stayed
unchanged. Session interruptions and retries must not be counted as perception
failures or silently discarded.

Persistent artifacts:
`/home/sergei/robot_ws/src/dock_detector/results/2026-11-05-staging10/`:
`README.md`, `analysis.json`, `rated_coordinates.csv`, `detection_envelope.png`,
`trial_quality.png`, `good_coordinates.csv`, `spatial_quality.csv`, fixed planned poses, and per-session observations, reference
streams, and motion results. The spatial plot shows every scored robot coordinate;
green means an accurate estimate, red an inaccurate estimate, grey no estimate.
The second panel bins the accurate-scan fraction in 5 cm cells with at least five
scans. Empty areas are untested; bins combine headings and approach directions.

Archived clients contain motion commands and fixed output paths; review before
reusing them. No production docking controller or detector settings were changed
for this experiment.
Practical outcome: all ten simulator-reference approaches reached the final pose,
with at most 2.40 cm settled robot XY error. Actual stage radius was at most
0.480 m, and rear-aiming error at most
17.27 degrees. All initial staging holds rated Poor; all final holds rated Good.
Returned approach estimates had p95 error 1.27 cm / 0.47 degrees.
Tracking after stable acquisition rated Good in 9/10 approaches; one suffered a
multi-second detection loss. The current detector is suitable for further
close-range refinement experiments, but does not reliably acquire throughout
the requested rough staging region. Reaching the cross with simulator-reference
control does not establish autonomous detector-driven docking.

<!-- staging-survey:end -->

## Nav2 integration proposal — 2026-11-07

Assessment only: no runtime configuration or controller code changed for this proposal.
The experimental `dock_controller` remains a test tool. Production docking should
use Nav2's DockRobot/UndockRobot actions and existing approach controller.

### Source and compatibility

Reviewed `/home/sergei/nav2_compat_ws/src/navigation2`, revision
`1.5.3-21-g4cc5cae3`, particularly `nav2_docking/opennav_docking/src/`
`simple_non_charging_dock.cpp`, `docking_server.cpp`, and `controller.cpp`.
This differs from the previously assessed system package 1.5.2. Before implementation,
check `ros2 pkg prefix opennav_docking` in the actual bringup environment and inspect
its effective parameters; do not assume the local source is the running binary.
No changes to the compatibility workspace are proposed.

### Architecture and pose contract

LaserScan + timestamped TF -> dock_detector -> detected_dock_pose ->
SimpleNonChargingDock -> DockingServer -> cmd_vel_raw -> velocity smoother ->
collision monitor -> cmd_vel_nav -> twist_mux -> diff_cont/cmd_vel.
Nav2 navigates to the database-derived staging pose, acquires the LiDAR target,
reverses using refined odom-frame poses, handles failures/retries, then undocks
forward. Only one task owns motion at a time; never run the experimental controller
concurrently with DockRobot or navigation.

The detector publishes desired base_link parking XY with yaw pointing OUT of the
bay. The reviewed Nav2 controller projects its target 0.25 m along dock yaw and
adds pi to target orientation for backward control. Therefore the Nav2 dock pose
must point INTO the bay: detector yaw + pi. Keep the detector interface unchanged;
configure plugin translation x/y = 0, rotation roll/pitch = 0, yaw = pi.
The earlier blanket advice to use identity detection transforms needs this yaw
exception for Nav2. Do not apply the landmark-to-parking translation a second time.
Use dock_direction: backward, rotate_to_dock: false; remove the explicit deprecated
server dock_backwards: false because it overrides the plugin direction.
With staging_x_offset: -0.8 and staging_yaw_offset: pi, database dock yaw points
inward and staging robot yaw points outward. Verify both docking AND undocking.

Current profiles/world: trapezoid parking (-1,3,0 outward yaw), staging (-0.2,3);
V parking (0,6,-pi/2 outward yaw), staging (0,5.2). The V's older result report
lists y=7; current SDF and seggy_v.yaml use y=6. These are WORLD coordinates;
calibrate map alignment before populating database poses. Corresponding Nav2
database headings would be pi and pi/2, respectively, if map/world align.

### Proposed changes

- `src/articubot_one/launch/navigation_launch.py`: remap docking server cmd_vel
  to cmd_vel_raw in BOTH standalone and composable branches. Server lifecycle
  management already exists; do not launch a second server.
- `src/articubot_one/robots/seggy/config/nav2_params.yaml`: configure a named
  SimpleNonChargingDock type and dock database; reverse direction and pose offsets
  above; odom fixed frame; stamped commands; explicit collision-checker costmap
  and footprint topics matching Seggy. Start with linear maximum 0.035 m/s,
  a lower positive minimum (e.g. 0.01 m/s), angular maximum 0.08 rad/s, and approach
  timeout about 90 s rather than the current 0.15 m/s minimum/maximum and 30 s.
  Set perception timeout against measured acquisition and freshness timeout against
  measured scan latency (initial candidate 0.5 s). Choose a tighter prestaging
  tolerance, initially 0.1 instead of 0.5, and confirm reliable acquisition there.
- `src/dock_detector/launch/seggy_docking.launch.py` (new): modular detector bringup
  with profile, namespace, and use_sim_time arguments, separate from navigation
  bringup. First integrate ONE bay/profile; existing detector.launch.py can be used
  directly for the first trial. Hardware must use use_sim_time:=false.
- `src/dock_detector/README.md`: document detector-vs-Nav2 heading conventions,
  profile selection, DockRobot/UndockRobot commands and validated limitations.
- `src/dock_detector/test/` and `results/`: add pose/staging convention regression
  checks and action-based simulation evidence, including failure cases.

No changes to geometry fitting or Nav2 source are required for the first single-bay
integration. The existing detector profiles retain their calibrated shapes/offsets.

For BOTH bays, existing plugins subscribe to the same relative detected_dock_pose
name, not a separate parameterized topic for each plugin. Do not have two detectors
publish competing poses there. A small selection adapter is appropriate: separate
namespaced detector topics, a per-plugin SetBool detector_service_name service,
subscribe_toggle enabled, and one selected output into Nav2. It must fail closed
when deselected or the active input is stale, preserve measurement timestamps,
clear acquisition state on selection, and never replay the previous bay's pose.
Stage this after successful one-bay operation. A custom C++ docking plugin is only
needed if tests establish unmet requirements, such as stable yaw-qualified arrival
or dock-specific charging/contact semantics.

### Testing and acceptance

In the actual sourced bringup shell, inspect the resolved build and interfaces:

```bash
ros2 pkg prefix opennav_docking
ros2 interface show nav2_msgs/action/DockRobot
ros2 interface show nav2_msgs/action/UndockRobot
ros2 param dump /docking_server
ros2 topic info /cmd_vel_raw --verbose
```

After the proposed configuration is implemented, test one selected named bay:

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: sim_trapezoid_bay, navigate_to_staging_pose: true}" --feedback
```

For undocking, inspect the installed UndockRobot action and use its configured
dock_type (the plugin type ID, not the database bay ID). Log detected/raw/filtered
dock poses, TF, all velocity stages, collision monitor state, action feedback/results,
and independent simulation truth. Check the pi conversion and staging geometry
before commanding motion. Repeat approaches from realistic staging offsets and
heading errors, then test absent/stale detections, TF loss, cancellation, obstacles,
retry exhaustion, timeouts, and forward undocking. Verify zero commands on failure
and actual stopping through the downstream pipeline.

Keep Nav2 trajectory collision checks and Collision Monitor enabled. Check physical
footprint clearance, inflation, rear scan coverage and backing-wall observations;
Nav2's near-dock collision threshold is not permission to disable the safety chain.
The stock noncharging plugin declares arrival from XY distance alone, without a yaw
or dwell requirement. Independently measure final heading and settled position;
its success does not demonstrate charging or acceptable contact alignment.
Stock detection loss causes approach failure/retry: the experimental script's
three-second cached-goal grace is NOT automatically part of Nav2 docking.

Results: source/configuration assessment completed; no DockRobot/UndockRobot trial
performed for this integration. First approval scope should be the single-bay
SimpleNonChargingDock integration and simulation tests. Battery-aware autonomy
and SimpleChargingDock follow only after docking/undocking are validated; actual
charging must be confirmed using the real BatteryState semantics.

## Inward dock-heading convention — 2026-11-07

Implemented the requested Nav2 pose convention, targeting source build
`1.5.3-21-g4cc5cae3`. This supersedes the previous proposal's pi plugin correction.

- `dock_detector` publishes parking XY with heading INTO the bay; timestamps and
  output frame are unchanged. The RViz dock arrow also points inward.
- `expected_dock_yaw` now uses the same inward convention. Supplied profiles are
  migrated: trapezoid pi, V pi/2. External profiles must add pi to old outward yaw.
- Internal geometry retains the opening-axis convention; node boundaries convert
  between it and the public Nav2 convention. Landmark offsets and XY are unchanged.
- The experimental controller converts detected dock yaw to desired robot yaw:
  reverse adds pi, forward keeps dock yaw. Explicit --goal still specifies robot yaw.
- Nav2 integration should now use identity external detection transforms, with
  dock_direction: backward, rotate_to_dock: false. Remove the deprecated server
  dock_backwards override. Database headings must be inward too; with -0.8 staging
  X offset and pi staging yaw offset, the robot stages facing outward.

Runtime Nav2 launch/configuration are not changed by this detector-only update.
Restart rebuilt detector and experimental controller together; do not mix old and
new pose consumers/profiles. Historical observations retain their original yaw
convention. Geometry, node-output, controller-acquisition and world-clearance tests
cover the conversion; no motion test is performed for this change.

## Human-friendly detector parameters — 2026-11-07

Detector configuration now groups shape-specific controls under `trapezoid` and
`v` YAML subtrees. ROS 2 exposes these as dotted parameter names. Equal panel
widths are assumed within each shape; lengths are metres and public angles are
degrees. Current runnable profiles are `src/dock_detector/config/seggy.yaml` and
`seggy_v.yaml`; historical result snapshots remain unchanged.

```yaml
trapezoid:
  panel_width: 0.50
  flare_angle_deg: 32.5
  parking_offset: 0.425
  max_line_gap: 0.30
  dimension_tolerance: 0.05
  max_corner_gap: 0.10
  joint_refinement: true
v:
  panel_width: 0.70
  flare_angle_deg: 55.0
  parking_offset: 0.60
  max_apex_gap: 0.25
```

Flare is measured per panel from the opening centreline. V opening angle is twice
flare. Trapezoid rear width equals panel width; depth is derived from panel width
times cosine of flare, preserving the measured 0.4216957 m depth. V panel width
bounds visible support (with two line-distance tolerances); complete outer-endpoint
visibility is not required. The geometric APIs continue to use radians internally.

Common angles are `expected_dock_yaw_deg` (inward Nav2 heading),
`angle_tolerance_deg`, and `yaw_tolerance_deg`. Flat shape parameters and radian
angle overrides are replaced, not aliased. Migrate external YAML/CLI overrides
and restart after rebuilding. Earlier configuration snippets on this page describe
the old schema; use current package profiles for deployment.

Validation covers derived dimensions, invalid widths/angles/offsets, ROS YAML
subtree parsing, geometry, node output, controller and world-clearance checks.
No motion was commanded for this change.

## V joint refinement — 2026-11-07

Implemented `v.joint_refinement`, default true in the node and both supplied
profiles, independent of `trapezoid.joint_refinement`. Existing independent-line V
matching supplies the seed. A shared bounded robust SE(2) solver now supports both
the two-panel V and three-panel trapezoid templates. V equal panel width and
opening angle remain fixed; only X/Y/yaw are optimized. Corrections are limited
to 5 cm and 0.10 rad. Both panels must retain enough support, acceptable residual
and conditioning; fits must converge and stay within the prior. Failure produces
no pose. Partial panels remain permitted; a missing panel cannot be recovered.

The V node exposes the same refinement/confidence diagnostics as the trapezoid.
Set `v.joint_refinement: false` to compare the old baseline. Pure geometry API
calls retain opt-in refinement for compatibility; pass panel_width and
joint_refinement=True explicitly. Public Nav2 inward heading remains unchanged.

Paired deterministic offline LiDAR benchmark: 135 scans, 0.70 m panels, 55 degree
flare, five ranges, three lateral offsets, three headings and three noise seeds.
Both modes detected the same 132 scans. On paired detections p95 position error
improved from 11.12 to 6.54 mm and p95 yaw error from 1.082 to 0.486 degrees.
P95 total detection time increased from 30.27 to 36.26 ms on this machine.
Results and reproducible script: `src/dock_detector/results/2026-11-07-v-refinement/`.
This is a synthetic sensor comparison, not a motion trial or hardware validation.

```bash
python3 src/dock_detector/results/2026-11-07-v-refinement/compare.py
```

Verification: 66 tests passed, covering existing geometry and controller behavior,
V bounded pose correction/equal panel lengths, missing-panel rejection, prior
rejection, and the refinement switch. Package rebuilt successfully. No robot
motion commanded. Further real scan and docking comparisons remain necessary.

## Multiple docks and profile rename — 2026-11-07

Renamed the trapezoid profile from `seggy.yaml` to `seggy_t.yaml`. Updated default
launch, current README, tests and offline sweep tools. Historical result snapshots
retain their original paths. Sweep tools now convert the nested degree-based
schema into internal geometric units.

Nav2's dock database supports many named docks selected by dock_id, but the
current detector instance tracks one startup-configured shape/prior. It does not
consume dock_id, change target at runtime, or uniquely identify identical bays.
For multiple selectable docks per robot, a selected-dock interface or a selector
between separate detector instances is still needed. Stock plugins share a
relative detected_dock_pose subscription; never publish competing bays there.
Selection must clear stale state and preserve original measurement timestamps.

Each robot can run an isolated detector/docking server under its own namespace.
Scan, pose, velocity and TF topics must be isolated; frame IDs need explicit
configuration because topic namespaces do not rename frames. Fleet operation has
not been validated. Neither the detector nor Nav2's dock database provides shared
bay reservations, occupancy or assignment: mission/fleet coordination must do so.

```bash
ros2 launch dock_detector detector.launch.py params_file:=/home/sergei/robot_ws/src/dock_detector/config/seggy_t.yaml
```

This change renames the profile and documents existing capabilities; no multi-dock
selector or fleet reservation implementation is added, and no motion commanded.

## Named-dock Nav2 plugin implementation — 2026-11-07

Implemented two new packages in robot_ws/src:

- dock_detector_interfaces: SelectDock service and DockDetection message.
- dock_detector_nav2: pluginlib-exported C++ LidarDock, derived from Nav2's
  SimpleNonChargingDock and linked against the installed compatibility overlay.

The Python detector now loads dock_ids and per-dock configuration from
config/seggy_docks.yaml. Nonempty catalogues start idle; the plugin selects a
named dock during getRefinedPose(pose,id), after Nav2 staging. Existing standalone
single-profile mode remains available. Per-dock shape, prior and geometry inherit
common robot settings; selection clears pending scans and requires measurements
newer than the selection timestamp. Named output carries both dock_id and a
random acquisition token, retaining the original scan timestamp.

The plugin performs asynchronous acknowledged selection, verifies identified
measurements and gates on ROS age and steady receipt age. Duplicate stamps cannot
refresh freshness. Filters reset per acquisition and update once per measurement.
Unknown/empty IDs fail explicitly. Stop/cancel clears local state and sends a
best-effort conditional release; delayed releases cannot cancel a newer token.
A missing detector may prevent remote release, but local pose/arrival gates close.
This is per-robot acquisition selection, not shared physical bay reservation.

Important source detail: Nav2 passes the database entry's optional id field to
getRefinedPose, not the lookup key. The generator explicitly sets each entry's id
to its catalogue key; handwritten databases must do the same. A regression test
uses the real Nav2 database parser to verify identity forwarding.

No custom BT node or Nav2 source edits: ordinary DockRobot dock_id requests use
Nav2's staging, approach, retries and action feedback. Inherited arrival is XY
threshold only; charging/contact/yaw/dwell semantics remain outside this plugin.
Detected heading is inward; external detection transforms must be identity,
dock_direction is backward and rotate_to_dock is false for continuous detection.

The generate_nav2_docking_config executable derives a full Nav2 configuration
from the same catalogue and the existing robot params. Its exclusive-created
output is reviewed before activation. Seggy's generic navigation wrapper now
accepts nav2_params_file; its default still uses the existing robot configuration.
Docking cmd_vel routes into cmd_vel_raw in both standalone and composable launches,
preserving smoother -> Collision Monitor -> mux -> differential controller.

```bash
source /opt/ros/lyrical/setup.bash
source ~/nav2_compat_ws/install/setup.bash
cd ~/robot_ws
colcon build --packages-select dock_detector_interfaces dock_detector dock_detector_nav2 articubot_one
source install/setup.bash
ros2 run dock_detector generate_nav2_docking_config \
  --base ~/robot_ws/src/articubot_one/robots/seggy/config/nav2_params.yaml \
  --catalogue ~/robot_ws/src/dock_detector/config/seggy_docks.yaml \
  --output /tmp/seggy-nav2-lidar-docks.yaml
ros2 launch dock_detector detector.launch.py \
  params_file:=$HOME/robot_ws/src/dock_detector/config/seggy_docks.yaml use_sim_time:=true
```

After validating map/world alignment and restarting normal Seggy bringup with
nav2_params_file:=/tmp/seggy-nav2-lidar-docks.yaml (no second Nav2 stack):

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: sim_trapezoid_bay, navigate_to_staging_pose: true}" --feedback
ros2 action send_goal /undock_robot nav2_msgs/action/UndockRobot \
  "{dock_type: lidar_dock, max_undocking_time: 60.0}" --feedback
```

These action commands are commissioning instructions, not completed motion tests.
Detailed architecture, parameters and test commands:
/home/sergei/robot_ws/src/dock_detector_nav2/README.md.

Validation results: 68 Python tests, six C++ pluginlib tests, actual detector
service integration (including legacy single-profile startup), two namespaced detector launch/selection isolation, and real
DockingServer configure/activate/deactivate/cleanup all passed. Communication tests
used isolated domains 87–90 and no action goals. Generated Nav2 YAML passed ROS's
parameter parser. Four workspace packages rebuilt. CMake resolved opennav_docking
from ~/nav2_compat_ws/install; Nav2 source revision 1.5.3-21-g4cc5cae3 was not edited
or rebuilt. Evidence: src/dock_detector/results/2026-11-07-named-nav2/.

Still unvalidated: full docking/undocking and BT execution, braking under motion,
obstacle/retry behavior, map calibration and hardware. Namespaced service isolation
is not a multi-robot docking or fleet-reservation trial. The running Seggy simulator
was not moved or reconfigured during implementation.

## Seggy simulation bringup and action trials — 2026-11-07

Docking is now integrated into normal Seggy simulation bringup. Persistent files
in articubot_one/robots/seggy/config are docking_sim.yaml (named detector catalogue)
and docking_nav2.yaml (server/controller tuning). Standard nav2_params.yaml remains
the base. The launch helper derives named Nav2 dock entries from the catalogue and
merges the tuning at each launch, producing an automatically managed temporary
runtime file rather than a manually maintained full snapshot. Later base navigation
edits are included automatically on the next launch.

Seggy defaults enable_docking=true with simulation time, false on hardware.
The detector starts with navigation after the existing delay. The ordinary
simulation command needs no manual parameter-file override:

```bash
source /opt/ros/lyrical/setup.bash
source ~/nav2_compat_ws/install/setup.bash
cd ~/robot_ws
colcon build --packages-select dock_detector_interfaces dock_detector dock_detector_nav2 articubot_one
source install/setup.bash
ros2 launch articubot_one seggy_sim.launch.py
```

Use enable_docking:=false for the previous setup. Optional docking_catalogue and
docking_params_file arguments select alternative persistent files; nav2_params_file
still overrides the base navigation configuration. Namespace and simulation clock
are propagated. Existing velocity smoother, Collision Monitor and mux remain in
both launch modes. This is noncharging parking, with no hardware changes.

### Staging and tuning

The initial 0.8 m staging distance caused detection gaps exceeding the unchanged
0.5 s freshness bound. That action exhausted retries and stopped. Final simulation
tuning stages 0.5 m from parking: trapezoid (-0.5,3), V (0,5.5) in aligned map/world
coordinates. Floor crosses remain at their original 0.8 m positions. Controller
frequency is 20 Hz, reverse speed cap 0.035 m/s, angular cap 0.08 rad/s, approach
timeout 90 s and max_retries 2. Costmap/footprint collision checking remains enabled.
No stale-pose grace or safety bypass was introduced.

The normal Nav2 general goal checker retains its existing 0.3 m XY tolerance and
latched arrival behavior. It can therefore finish staging with lateral error,
which affected initial perception in the trapezoid trial. The retry succeeded;
tighter dock-specific staging remains a possible future improvement. These
trials do not establish reliability for all initial poses or obstacle scenarios.

### Actual Nav2 action results

After the user restarted normal Seggy simulation with the installed changes:

| Trial | Result | Retries | Settled world XY error | Heading error |
|---|---|---:|---:|---:|
| Trapezoid dock | Success | 1 | 2.68 cm | 3.26 degrees |
| Trapezoid undock | Success, forward departure | — | — | — |
| V dock | Success | 0 | 2.94 cm | 4.05 degrees |
| V undock | Success, forward departure | — | — | — |
| V repeat dock | Success | 0 | 2.92 cm | 2.61 degrees |

These used the normal DockRobot/UndockRobot actions, with Nav2 navigating to staging
and controlling the final approach. One detector instance switched between named
trapezoid and V targets through acquisition tokens. No manual cmd_vel approach
controller or Gazebo-reference steering was used. Gazebo poses were read only for
independent measurement. Errors are relative to world (-1,3,0) and (0,6,-pi/2),
measured after a two-second settling window. Action-result-time poses are earlier
because the robot coasts during downstream command/drive deceleration.

All completed runs ended with zero commands on cmd_vel_raw, cmd_vel_smoothed,
cmd_vel_nav and diff_cont/cmd_vel. Repeat V parking ended at world
(-0.0052494,5.9712381,yaw=-1.6162818); final half-second XY span was zero.
Seggy was left parked at the V bay with normal simulation bringup owning the stack.
Success remains the inherited XY-only criterion, not charging/contact/yaw/dwell
verification. No hardware trial or fleet reservation test was performed.

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: sim_trapezoid_bay, navigate_to_staging_pose: true}" --feedback
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: sim_v_bay, navigate_to_staging_pose: true}" --feedback
ros2 action send_goal /undock_robot nav2_msgs/action/UndockRobot \
  "{dock_type: lidar_dock, max_undocking_time: 60.0}" --feedback
```

### Evidence and remaining issues

Evidence: /home/sergei/robot_ws/src/dock_detector/results/2026-11-07-seggy-nav2-sim/
contains run summaries, command/TF/detection/diagnostic observations, independent
Gazebo poses, parameter snapshots, trajectories.png, analysis.json, commission.py
and report.py. Initial run 01 has no in-process final truth because its observer
failed on a protobuf integer string; a separate raw truth capture is retained.
The recorder was fixed for runs 02 onward. Failed trials remain in the record.

Validation: 71 unit/launch/geometry/controller tests passed, four packages built,
normal sim launch advertised the new arguments, and live parameters confirmed
lidar_dock plus the -0.5 m staging offset. The first standalone navigation reload
also exposed and fixed a missing default namespace in the generic wrapper.

Both the original standard and docking-enabled composed Nav2 containers exited
with code -6 on temporary shutdown; the docking-enabled log showed a class-loader/
invalid-pointer error. This shutdown issue was not diagnosed or fixed. The normal
full-simulation restart succeeded and no process crashed during the recorded
motion actions. Nav2 source was not modified and no packages were installed.

Feature instructions: /home/sergei/robot_ws/src/articubot_one/docs/seggy_docking/README.md.

## Real Seggy staging assessment — 2026-11-07

Read-only assessment on real Seggy using saved-map AMCL, live /scan and TF. No
motion, detector selection service or parameter change was issued. Sixty scans
were recorded; base_link<-laser_frame is (+0.05,0,+0.26 m), with no rotation.

Normal V detection accepted 0/60 scans. The real scan has no returns around
162–197 degrees, hiding the apex and near-apex panel support. The active scan
publisher's node identity/crop settings could not be confirmed. Workspace hardware
launch specifies a 170–190 degree crop; physical occlusion and upstream filtering
may also contribute. Do not assume the simulation's five-degree rear gap exists
on the real robot.

An offline hypothesis using the known 0.70 m panels and 55-degree flare per arm,
with max_apex_gap relaxed from 0.25 to 0.60 m, accepted 52/60 scans. One panel had
only about 0.15 m visible support; example confidence was 0.20. Runtime detector
configuration was not changed. Constrained versus independent-line fits differ
by a few centimetres, so the inferred poses are provisional, not certified docking
poses or proof of automatic acquisition.

Using the existing 0.60 m parking offset and 0.50 m staging distance, ideal
base_link staging is 1.10 m outward from the V apex along its bisector, with the
robot facing outward (its rear toward the V). Approximate saved-map poses:

| Reference | Map X | Map Y | Robot outward heading |
|---|---:|---:|---:|
| Current robot | 1.709 | 1.143 | 173.1 degrees |
| Estimated ideal staging | 1.815 | 1.034 | 169.4 degrees |
| Estimated parking reference | 2.306 | 0.942 | 169.4 degrees |

The corresponding Nav2 inward dock heading is -10.6 degrees. Relative to current
base_link, the estimated staging point is 11.8 cm behind and 9.6 cm left, with a
3.7-degree clockwise heading adjustment. Current placement is approximately
12.4 cm too far outward along the bay axis and 8.8 cm right of centre. These are
pose differences, not a collision-checked driving instruction. Normal detection
must be established before hardware docking; missing rear support remains unresolved.

Evidence and fitted geometry: src/dock_detector/results/2026-11-07-real-staging/,
including capture.json, fits.json, assessment.json and staging_assessment.png.
Map coordinates use the latest stationary map<-base_link TF. AMCL covariance was
not received during capture; localization/extrinsic uncertainty remains. No real
robot docking action has been tested by this assessment.

## Real Seggy move to staging — 2026-11-07

At the user's request, moved real Seggy using stamped cmd_vel_raw through the
existing smoother, Collision Monitor and mux. No Nav2 docking action was sent.
The controller checked active collision monitoring, competing actions, fresh TF,
travel/time bounds and motion progress. No controller or robot configuration changed.

The first map-frame manoeuvre stopped at the 0.40 m accumulated-travel guard
before final heading alignment; localization corrections contributed to measured
travel. The second run used the original LiDAR-derived target in the original
odometry frame: (1.879356,0.394577,yaw=2.924738). It used speed cap 0.01 m/s,
angular cap 0.06 rad/s, travel budget 0.25 m and wall timeout 100 s. It completed
and sent zero commands for two seconds. A brief stale-TF interval caused a stopped
wait, followed by reacquisition; the freshness guard was preserved.

Post-move stationary LiDAR assessment using the same provisional partial-V fit:

- Axis distance from V apex: 1.126 m; staging target is 1.100 m.
- Lateral offset: 2.2 cm left of the centreline.
- Heading error relative to opening bisector: approximately 0.12 degrees.
- Remaining geometric staging displacement: approximately 3.4 cm.
- Latest map pose: (1.840,1.016), robot heading 169.33 degrees.

AMCL updated map alignment during motion; the original map coordinate estimate
shifted. The relative LiDAR assessment is the basis for the final alignment claim,
not proximity to the original numeric map goal. Forty-one of 41 post-move scans
fit with offline max_apex_gap=0.60 m; normal 0.25 m settings still fit 0/41.
Rear visibility/vertex support remains unresolved. This is rough staging, not
validated automatic hardware docking. Robot left stopped.

Saved experiment staging reference (latest post-move LiDAR/AMCL estimate):
map X=1.870010, Y=1.032779, outward robot yaw=169.207 degrees. This supersedes
the earlier pre-move map estimate (1.815,1.034). The stopped robot pose
(1.840,1.016) is distinct from the estimated ideal staging point. Persisted as
src/dock_detector/results/2026-11-07-real-staging/experiment_reference.yaml.
The user will disable the LiDAR angle crop and restart; verify this provisional
reference against fresh scans before further motion. Odom goals do not survive
robot restart. No robot parameters were changed by the assistant for this step.

Evidence: src/dock_detector/results/2026-11-07-real-staging/motion_to_staging_01.jsonl,
motion_to_staging_02.jsonl, staging_goal_odom.json and after_move/ capture/fits.

### Draggy bar comparison — 2026-11-08

Read-only measurement on Draggy with a different LiDAR and a 2 cm bar positioned
8 cm from LiDAR centre, slightly left of forward. Forty /scan frames showed a
consistent missing-return sector near +20 to +35 degrees in laser_frame.
Median occupied-bin angular width was 15.75 degrees; observed widths ranged
15.03–16.46 degrees. Median centre was +27.20 degrees; scan resolution was
approximately 0.716 degrees. All 40 frames contained this gap. This agrees
approximately with the 14.25-degree geometric prediction, allowing beam resolution
and filtering/edge effects; no no-bar baseline was captured for causal separation.
No motion or parameter changes. Evidence:
src/dock_detector/results/2026-11-08-draggy-blind-sector/scans.json and measurement.json.

### Seggy rear-bar baseline — 2026-11-08

After Dragger was turned off and Seggy started, captured 60 stationary /scan
frames without motion or parameter changes. The rear affected region is split:
two missing-return bands with typical widths 14.81 and 15.73 degrees, separated
by two to three valid beams (about 2–3 degrees) near 180 degrees. Representative
missing beam centres are 163.8–177.7 and 181.4–196.2 degrees. The total outer
sector envelope has median width 33.32 degrees and range 32.39–34.24 degrees.
Resolution is 0.925 degrees/beam. The split pattern occurred in all 60 frames;
central returns span about 1.03–1.12 m, so it is not a continuous blind wedge.

Frozen experiment reference: src/dock_detector/results/2026-11-08-seggy-rear-baseline/
baseline.json with raw scans under capture_01/. This is the published-scan baseline;
active crop/filter settings and physical bar geometry were not reverified in this
capture. Keep environment and filtering fixed for subsequent geometry comparisons.

Comparison capture 02 on 2026-11-08: 60/60 scans retain the split rear pattern.
Median affected envelope 34.70 degrees (33.32–36.09), compared with baseline
33.32 degrees. Missing bands have median widths 15.73 and 16.66 degrees and a
2.78-degree central valid window. No reduction observed; raw baseline remains
unchanged. Data: 2026-11-08-seggy-rear-baseline/capture_02/. Read-only, no motion
or parameter changes; active filtering/geometry cause not determined.

Comparison capture 03: all 60 scans have a continuous rear missing-return
sector. Median width 54.60 degrees (range 53.68–56.45); median missing beam
centres extend 150.85–204.52 degrees. The central valid window has disappeared.
This is substantially wider than baseline (33.32-degree split envelope) and
capture 02 (34.70-degree split envelope). No motion/parameter changes by the
assistant. Geometry/filter cause was not determined. Data: capture_03/.

Comparison capture 04: original rear obstruction and a new right-rear bar
were present together. Across 60 scans, original rear affected envelope median
37.94 degrees (35.17–40.72), centred about 180 degrees; missing-return coverage
36.09 degrees with typical central window 1.85 degrees. Split pattern in 54/60.
New right-rear sector centred about 246 degrees: envelope median 28.69 degrees
(27.76–29.61), approximately 231–260 degrees; missing-return coverage 21.29
degrees with typical central window 7.40 degrees. Split pattern in 57/60; windows
occasionally closed. Sectors are separate, not overlapping. New placement has
about 24 percent narrower affected envelope. Distance/orientation/material/filter
settings were not independently established, so no shape-only attribution.
Read-only capture, no motion or configuration changes. Evidence: capture_04/.

Comparison capture 05 (60 scans): original rear affected envelope median
59.23 degrees (57.38–62.01), roughly 152–211 degrees, retaining a typical
1.85-degree valid central window. Previous envelope was 37.94 degrees.
Right-rear envelope median 27.76 degrees (26.84–28.69), roughly 231–258 degrees,
versus 28.69 previously. However its central viewing window fell from 7.40 to
zero degrees median: 58/60 scans were continuous gaps, two had brief windows up
to 1.85 degrees. Total missing-return coverage rose from 21.29 to 27.76 degrees.
No motion or parameter changes; geometry/filter causes not attributed. Evidence:
2026-11-08-seggy-rear-baseline/capture_05/. Original baseline preserved.

Comparison capture 06: user thinned the rear bar and removed the added
right-rear bar. Sixty read-only scans show rear envelope median 18.51 degrees
(range 17.58–19.43), around 170–189 degrees, centred about 179.5 degrees.
This is about 44 percent narrower than the original 33.32-degree baseline and
69 percent narrower than capture 05's 59.23-degree rear envelope. Most frames
show one continuous narrow gap; five had a small central interruption.
The old right-rear sector (231–260 degrees) is about 96.8 percent valid median;
its largest remaining per-scan dropout is at most 1.85 degrees. The large added-bar
shadow has disappeared. No motion or parameter changes by the assistant. Frozen
baseline preserved; raw measurements and summary saved under capture_06/.

## Real Nav2 staging and docking attempt — 2026-11-08

After the network repair and user localization in RViz, root `NavigateToPose`
succeeded to the saved staging goal: map x=1.87001 m, y=1.03278 m,
robot yaw=169.207 degrees. Settled TF was (1.86031, 0.97634) m,
yaw=167.216 degrees, about 5.7 cm from the goal.

A separate local `/real_dock_trial/docking_server` used the compiled LiDAR
plugin and `/real_v_detector`, with real V geometry (0.70 m panels, 55 degree
flare), normal 0.25 m apex-gap limit, reverse docking, 0.50 m staging offset,
1.5 cm/s linear command cap, 0.05 rad/s angular cap and zero configured retries.
Its output fed `/cmd_vel_raw` through the existing smoother, Collision Monitor
and mux. The hardware root docking server was not used. DockRobot used
`use_dock_id: true`, `dock_id: real_v_bay`,
`navigate_to_staging_pose: false`, after actual Nav2 staging success.

Stationary preflight: 60 accepted detections, maximum receipt gap 0.209 s,
maximum measured pose age 0.129 s. Initial docking acquisition succeeded.
The approach aborted after about 2.3 s: action status 6, error 904,
`Failed dock detection`. The result reports num_retries=1 despite zero configured
retries; no second approach was requested. Odometry displacement was about
6.4 cm. Final odom pose: (1.32760, 0.94063) m, robot yaw about 174.18 degrees.
The last accepted dock pose was (1.78475, 0.89821) m in odom; this is a stale
reference, not evidence of current docking accuracy. A stationary follow-up
recorded zero detections and 60 `no_v_candidate` diagnostics. Cause remains
unconfirmed; inspect the saved scan geometry before another motion trial.

The goal was aborted, zero commands were sent through the normal route,
the trial server was deactivated, and temporary local trial processes stopped.
Seggy remains near staging, not docked. No charging/contact claim is made.

Reproducibility: trial_01/detector.yaml and server.yaml preserve parameters;
execution.jsonl contains action feedback and TF; preflight_* and post_attempt_*
JSON files preserve scans, detections and diagnostics. nav_to_staging.jsonl
contains the successful staging action and earlier readiness attempts.
Temporary supervisor scripts were `/tmp/seggy_nav_to_staging.py`,
`/tmp/seggy_execute_real_dock.py`, and `/tmp/seggy_real_dock_postcheck.py`.
Do not rerun motion commands without checking localization, geometry and safety.

## Local real-robot detector survey — 2026-11-08

At the user's request, Seggy was moved around the failed docking pose while
recording raw LaserScan, detector poses and diagnostics, odom TF, and stamped
commands at raw, smoothed, navigation and differential-drive topics.
The detector configuration remained unchanged from trial_01: V panels 0.70 m,
flare 55 degrees, apex-gap limit 0.25 m, joint refinement enabled. No docking
action was sent. Manual survey commands entered cmd_vel_raw and retained the
existing smoother, Collision Monitor and mux. Command caps were 0.012 m/s
and 0.035 rad/s, with live scan/TF/lifecycle watchdogs and an 0.18 m radius limit.

The survey sampled nominal headings 0, -5, -10, +5 and +10 degrees, then repeated
them after a nominal 0.10 m forward move away from the dock. Turning introduced
translation: the second row actually spans about 0.13–0.17 m from the origin.
Use measured poses rather than nominal targets. Eleven four-second stationary
windows were completed, including the final repeated zero heading. Main data
contain 803 scans and 74 accepted poses, including movement and settling periods.

| Window | Actual yaw offset | Accepted scans | Accepted-pose XY RMS scatter |
| --- | ---: | ---: | ---: |
| row0_yaw0_hold | +0.00° | 0/24 (0.0%) | — |
| row0_yaw-5_hold | -5.78° | 16/24 (66.7%) | 2.51 mm |
| row0_yaw-10_hold | -11.16° | 0/24 (0.0%) | — |
| row0_yaw5_hold | +4.34° | 0/24 (0.0%) | — |
| row0_yaw10_hold | +10.23° | 0/24 (0.0%) | — |
| row1_yaw0_hold | +0.94° | 0/24 (0.0%) | — |
| row1_yaw-5_hold | -2.68° | 17/24 (70.8%) | 2.89 mm |
| row1_yaw-10_hold | -7.37° | 0/24 (0.0%) | — |
| row1_yaw5_hold | +3.39° | 0/24 (0.0%) | — |
| row1_yaw10_hold | +8.85° | 0/24 (0.0%) | — |
| row1_yaw0_hold | +1.86° | 0/24 (0.0%) | — |

The two successful windows had maximum internal accepted-pose gaps of 0.352 s
and 0.465 s. These are short observations, not guarantees of continuous detection.
The millimetre-scale scatter measures repeatability only, not physical accuracy.
The narrow and intermittent acceptance region is insufficient evidence for reliable
docking. The data support further offline investigation of segmentation, occlusion
and fit rejection; they do not establish which mechanism caused the failures.

The first readiness attempt timed out with no motion. The first motion helper
alternated zeros with movement commands and timed out with negligible turning;
it was corrected. The first main row later timed out while returning to zero
heading. The resumed second row used a 1.5-degree tolerance and minimum turning
command to accommodate low-speed deadband; the main first row used 0.7 degrees.
All partial data are retained. Final return completed and zero commands were
published. Final odom pose: (1.264313, 0.943804) m, yaw 172.907 degrees,
about 6.34 cm from the survey origin and -0.594 degrees in heading. This residual
reflects translation during turns; the robot was not restored exactly to origin.
Temporary survey and detector processes exited; normal robot bringup stayed running.

Evidence directory: src/dock_detector/results/2026-11-08-real-docking/local_survey/.
`row0_data.jsonl` and `row1_data.jsonl` contain the main records; `metrics.json`
contains per-window quality; `detector.yaml` freezes configuration. `survey.py`
and `survey_row1.py` preserve the actual motion helpers, including the first-row
return timeout. `readiness_attempt.jsonl` and `first_motion_attempt.jsonl` preserve
earlier attempts. `detection_survey.png` plots measured motion and acceptance.

To regenerate metrics and plot without moving the robot:

```bash
MPLCONFIGDIR=/tmp/seggy-real-staging-mpl python3 /home/sergei/robot_ws/src/dock_detector/results/2026-11-08-real-docking/local_survey/report.py
```

The survey scripts command a physical robot and use the recorded named dock and
fixed experiment origin. Inspect and adapt them before a future motion experiment.

## Manual forward-facing detection recording — 2026-11-08

The user manually drove Seggy to emulate forward docking and investigate the
rear-bar blind spot. The assistant only recorded data: the recorder has no
velocity publisher and no motion action client. The named V detector used the
unchanged trial_01 configuration, including panel width 0.70 m, flare 55 degrees,
apex gap limit 0.25 m, and joint refinement. Detector dock headings continue to
point inward regardless of the robot's direction of travel.

Recording lasted 172.44 seconds and saved 1,017 raw scans, 983 accepted dock
poses, diagnostics, robot poses in map/odom at about 1 Hz, and 3,048 observed
stamped commands on `/diff_cont/cmd_vel`. The subscribed raw, smoothed, navigation,
and tablet command topics produced no recorded messages during this manual drive.
This is a passive observation of routing, not a claim that the manual drive used
the same velocity route as the earlier docking action.

| Measure | Result |
| --- | ---: |
| Accepted scans | 983/1,017 = 96.7% |
| Accepted diagnostic updates | 983/1,012 = 97.1% |
| Commanded movement diagnostic acceptance | 526/544 = 96.7% |
| Stationary/low-command diagnostic acceptance | 457/468 = 97.6% |
| Longest accepted-pose receipt gap | 0.646 s |
| Gaps over docking plugin freshness limit of 0.5 s | 5 |
| Maximum recorded pose age on receipt | 0.288 s |
| Dock XY RMS about median in odom | 7.97 cm |
| Dock radial deviation, 95th percentile, in odom | 12.06 cm |
| Dock XY RMS about median in map, 965 paired samples | 4.10 cm |
| Dock radial deviation, 95th percentile, in map | 7.36 cm |

Diagnostics: 983 matched, 26 no_v_candidate, two refinement_not_converged, and
one waiting_for_tf. Movement classification uses the most recent received drive
command within 0.6 s, with thresholds |v| > 0.005 m/s or |w| > 0.02 rad/s;
it is not a ground-truth motion measurement. All rates include startup and the
stationary time before/after manual movement. The robot covered roughly 12.0 m
according to the 1 Hz odom path approximation; this is not precise travelled distance.

Forward-facing coverage was much better than in the small rear-facing survey.
This supports investigating the rear view/occlusion, but the experiments had
different paths and poses, so they do not isolate the bar as the sole cause.
Five gaps still exceed the current docking plugin timeout. Pose spread across
the drive is appreciable and combines perception errors, odometry and localization;
it is not physical dock accuracy. No automated forward docking was attempted.

Recording limitation: immediate exact-time odom<-laser TF lookup failed for all
1,017 scans (the recorder did not wait for TF to catch up). Raw scans, detector
outputs, static base<-laser transforms and 1 Hz robot poses remain saved, but a
complete exact-time TF history was not recorded. Map<-odom lookup was available
for most frames (23 scan lookups failed); 965 detections had a scan-stamp-matched
map transform for the map statistics. Future capture should record full /tf and
/tf_static or defer exact-time lookups. The detector itself separately waited for
TF and produced the successful observations above.

The recorder was stopped on the user's done message, its named selection released,
and its temporary detector process exited. No stop/motion command was sent to the
robot; manual control remained with the user.

Evidence: `src/dock_detector/results/2026-11-08-real-docking/manual_forward_01/`
contains `data.jsonl`, `metrics.json`, `status.json`, `detector.yaml`, `record.py`,
`analyze.py`, and `detection_summary.png`. Regenerate the analysis without ROS or
motion commands:

```bash
MPLCONFIGDIR=/tmp/seggy-real-staging-mpl python3 /home/sergei/robot_ws/src/dock_detector/results/2026-11-08-real-docking/manual_forward_01/analyze.py
```

## Forward docking configuration — 2026-11-08

Seggy's persistent robots/seggy/config/docking_nav2.yaml now explicitly sets
lidar_dock.dock_direction=forward and staging_yaw_offset=0.0. Nav2 stages
0.50 m outside the bay with the robot facing inward, then approaches forward;
undocking reverses away. Detector poses and named bay priors remain inward-facing.
No perception algorithm or C++ plugin change is required: the inspected installed
compatibility-overlay Nav2 SimpleNonChargingDock already implements this direction.
rotate_to_dock remains false, so the detector is used continuously.

The generic dock_detector generator retains its reusable backward default;
Seggy's robot settings overlay selects forward. Source simulation staging references
are now: trapezoid (-0.5, 3) yaw 180 degrees; V (0, 5.5) yaw 90 degrees.
These are simulation-map references, not real-map goals. XY staging is unchanged
from the reverse setup; robot heading changes by 180 degrees.

The earlier recorded real-map staging reference (1.87001, 1.03278) m would use
inward yaw -10.79294 degrees for forward docking, instead of outward 169.20706.
It remains a provisional saved reference and must be checked against current
localization and perception before sending a goal. No goal was sent in this change.

For the next isolated real test, forward_setup/server.yaml and detector.yaml were
prepared from the exact earlier trial_01 files, changing only docking direction
and staging yaw offset in the server. They retain 0.015 m/s, 0.05 rad/s,
zero configured retries, real_v_bay identity, private detector services, global
TF/costmaps, and the normal cmd_vel_raw safety route. These are experiment
artifacts, not a replacement for the standard robot Nav2 configuration.

Do not send a goal to the hardware root /dock_robot expecting this new plugin:
the root hardware server was not reconfigured. The isolated server parameters
are loaded on a fresh start, and need configure/activate before use. A subsequent
supervised trial should use /real_dock_trial/dock_robot and stage using Nav2 first.
For that isolated process the prepared server invocation is:

```bash
source /opt/ros/lyrical/setup.bash
source ~/nav2_compat_ws/install/setup.bash
source ~/robot_ws/install/setup.bash
ros2 run opennav_docking opennav_docking --ros-args \
  -r __ns:=/real_dock_trial \
  --params-file /home/sergei/robot_ws/src/dock_detector/results/2026-11-08-real-docking/forward_setup/server.yaml \
  -r cmd_vel:=/cmd_vel_raw -r navigate_to_pose:=/navigate_to_pose
```

This command alone launches an unconfigured lifecycle server; it does not launch
the matching real_v_detector, activate the server, stage, or request motion.
Use the paired detector configuration and a supervised action sequence for a trial.
No process was started and no robot motion commanded for this configuration change.

Validation: articubot_one build passed. All three existing docking launch-merge
tests passed with explicit assertions for forward direction, zero staging yaw,
unchanged negative staging offset and continuous detection. The first test run
could not write the default ROS log directory; rerunning with ROS_LOG_DIR in /tmp
passed. Updated Seggy feature README preserves Contents and labels previous
simulation successes as backward trials. Installed local Seggy settings match
source. Forward DockRobot/UndockRobot operation is not yet tested.

```bash
source /opt/ros/lyrical/setup.bash
source ~/nav2_compat_ws/install/setup.bash
source ~/robot_ws/install/setup.bash
ROS_LOG_DIR=/tmp/seggy-forward-config-tests python3 -m pytest -q /home/sergei/robot_ws/src/articubot_one/test/test_docking_launch.py
```

## Real forward docking action trial — 2026-11-08

After the user restarted Seggy and confirmed Nav2 goals work, the assistant
verified Collision Monitor, controller, BT navigator and root docking server
active, with live localization. The root docking plugin was not verified;
its parameter request returned no values. The tested LiDAR plugin therefore ran
in a separate local /real_dock_trial/docking_server. No root server replacement
or detector algorithm change was made.

Root NavigateToPose successfully reached the saved real-bay staging goal
(1.87001, 1.03278) m, robot yaw -10.79294 degrees. Settled map TF was
(1.89568, 0.93335) m, yaw -10.382 degrees. After staging, the stationary detector
check had 60 matched diagnostic updates and 59 received poses; maximum receipt
gap 0.214 s and pose age 0.131 s.

The private forward DockRobot goal used real_v_bay and navigate_to_staging_pose=false
after successful actual Nav2 staging. Private server parameters selected forward
docking, staging yaw zero, a 0.50 m offset, 0.015 m/s maximum speed, 0.05 rad/s
angular cap, 0.025 m arrival threshold, 0.5 s detection freshness and zero retries.
Commands passed through the normal smoother, Collision Monitor and mux. Recorded
maximum linear commands were 0.015 m/s at raw, smoothed, navigation and drive
topics; maximum angular command was 0.01635 rad/s.

**Result: aborted, not docked.** After 34.65 seconds, DockRobot returned status 6,
error 905, Failed to get control. The server log identifies the cause: collision
trajectory checking could not obtain odom<-base_link at the requested current
time within controller.transform_tolerance's default 0.1 s wait. The requested
stamp was 1794168420.800815 and the latest received transform 1794168420.800032,
a difference of about 0.783 milliseconds. This is a TF timing failure, not a
perception timeout. The result reports num_retries=1 despite zero configured
retries; no second approach was executed.

During the approach there were 203 matched detector diagnostics and one initial
waiting_for_tf; no no_v_candidate or refinement rejection was recorded. The
recorder saved 235 scans over activation, approach and cleanup. Minimum distance
at the 1 Hz robot-pose samples to the latest unfiltered detection was 2.95 cm,
just above the 2.5 cm arrival threshold. This sampling does not prove the
continuous minimum or the plugin's filtered internal error. Seggy continued
past the detected parking position without satisfying the arrival condition.
The inspected Nav2 approach code projects the control target 0.25 m beyond the
dock, relying on isDocked to stop it. Threshold/lateral alignment and stopping
behavior therefore also need review before retrying; fixing TF timing alone
does not establish reliable arrival.

Final odom robot pose was (1.62907, 1.17119) m, yaw -1.599 degrees. Last detected
parking pose was (1.51573, 1.20198) m, inward yaw about -10.96 degrees. Their
separation was 11.75 cm after stopping, with the last pose already historical;
this is not ground-truth parking accuracy or current dock detection. Zero commands
were sent through cmd_vel_raw for two seconds, the trial server deactivated,
and temporary private server/detector processes were stopped. Normal robot
navigation remains running. No immediate retry or undocking was requested.

Evidence in src/dock_detector/results/2026-11-08-real-docking/forward_trial_01/:
readiness.json, staging_goal.yaml, nav_to_staging.jsonl, staged_preflight_*.json,
server.yaml, detector.yaml, execution.jsonl, server.log, metrics.json and
forward_trial.png. stage.py and execute.py preserve motion supervisors. The plot
shows odom trajectory and distance to raw detected poses. Its errors differ from
Nav2's filtered docking decision and are sampled at about 1 Hz.

To regenerate the plot without ROS or robot motion:

```bash
MPLCONFIGDIR=/tmp/seggy-real-staging-mpl python3 /home/sergei/robot_ws/src/dock_detector/results/2026-11-08-real-docking/forward_trial_01/plot.py
```

## Persistent real-bay Nav2 integration — 2026-11-08


The hardware launch selects docking_real.yaml (real_v_bay) and
docking_nav2_real.yaml when use_sim_time is false. Hardware docking stays disabled
unless you add enable_docking:=true to your normal Seggy launch command.
This starts the named detector and merges the LiDAR plugin/database into the
normal docking_server; /dock_robot then recognizes real_v_bay. A separate trial
server is no longer needed.

Build all four packages on the computer that actually runs Seggy's Nav2 process,
using its matching Nav2 compatibility overlay. A build on a desktop does not
install the plugin on a remote robot. With updated source in that robot workspace:

```bash
source /opt/ros/lyrical/setup.bash
source ~/nav2_compat_ws/install/setup.bash
cd ~/robot_ws
colcon build --packages-select dock_detector_interfaces dock_detector dock_detector_nav2 articubot_one
source install/setup.bash
ros2 pkg prefix dock_detector_nav2
```

Stop the previous normal bringup, then restart with the same saved map and
localization arguments you already use, adding enable_docking:=true. For example,
replace the placeholder map path below with your actual saved map:

```bash
ros2 launch articubot_one seggy.launch.py localizer_type:=amcl \
  map:=/path/to/your/saved_map.yaml enable_docking:=true
```

After localization and lifecycle activation, verify the effective database/plugin:

```bash
ros2 param get /docking_server docks
ros2 param get /docking_server lidar_dock.plugin
ros2 param get /docking_server lidar_dock.dock_direction
ros2 param get /docking_server lidar_dock.staging_yaw_offset
ros2 lifecycle get /docking_server
```

Expected: real_v_bay, dock_detector_nav2::LidarDock, forward, 0.0, and active.
Then one action performs both Nav2 staging and the detector-guided approach:

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: real_v_bay, navigate_to_staging_pose: true}" --feedback
```

The real catalogue's map prior is (2.36116, 0.93915) m, inward yaw -10.79294 degrees,
from the saved real staging survey. Recalibrate it when changing maps or moving
the bay. Real approach limits remain 0.015 m/s, 0.05 rad/s and zero retries.
Arrival remains XY-only at 0.025 m. This integration fixes the missing database
entry; the previous TF control failure and arrival overshoot remain unresolved
and are recorded in the wiki. No hardware action has validated this new normal
bringup integration yet.

Implementation: new robots/seggy/config/docking_real.yaml is a detector
catalogue containing only real_v_bay, with the same map prior and geometry used
in the private hardware tests. docking_nav2_real.yaml is a tuning overlay and
contains no duplicated detector catalogue. seggy.launch.py chooses real versus
simulation catalogue/settings from use_sim_time; explicit overrides remain
supported. Hardware enable_docking remains false by default, simulation true.
Existing merge logic preserves the normal navigation configuration and routes
commands through cmd_vel_raw. No private trial service/topic names are present
in the new persistent configs.

Validation: seven launch/config merge tests passed, covering hardware/simulation,
root/namespaced robots, database/plugin identities, hardware command limits,
clock propagation, disabled integration and launch defaults. articubot_one built
successfully; installed local hardware files match source. No remote build,
restart, navigation or docking action was performed for this change. Building
on this desktop alone does not deploy ARM plugin binaries to the robot.

### Incomplete hardware startup investigation

After the first enable_docking hardware restart, /dock_detector appeared but
/docking_server, smoother_server, planner_server, bt_navigator, velocity_smoother,
Collision Monitor and the Nav2 lifecycle manager were absent. Read-only component
listing confirmed only /controller_server loaded in /nav2_container. Its GetState
service did not answer within ten seconds. Retained /rosout capture showed drive
command-timeout braking messages but no Nav2 startup exception. No motion,
activation, component loading, or restart was attempted during diagnosis. This
is an incomplete Nav2 startup, not another unknown dock ID result. Cause remains
unconfirmed pending the robot's main launch terminal output. The user was asked
to cancel the CLI waiting for /dock_robot so it cannot send a goal upon recovery.
Evidence: src/dock_detector/results/2026-11-08-real-docking/startup_review/rosout.json.

### Successful forward docking through the normal server

After another Seggy restart, the user verified `/docking_server docks` returned
`['real_v_bay']`, then reported a successful normal DockRobot action. Final
feedback showed state 3 at about 20.775 seconds with zero retries. The action
returned success=true, error_code=0, num_retries=0, empty error_msg, and terminal
status SUCCEEDED. This is the first user-reported successful forward docking
through the persistent normal server/database integration.

Evidence is the user-pasted CLI output; no assistant telemetry capture or physical
parking measurement accompanied this attempt. The final feedback duration is not
an exact final action duration. Physical contact, charging, XY/yaw accuracy and
repeatability have not been established. The earlier startup stall cleared after
restart; its cause is still unconfirmed. This successful run also does not establish
that the earlier intermittent TF timing issue is resolved.

## Approach and arrival tracing — 2026-11-09

Set `trace_enabled: true` under `docking_server.ros__parameters.lidar_dock`
in the selected docking settings overlay, then restart the docking server.
The default is false. Watch the docking server log for `LiDAR dock approach`
and `LiDAR dock arrival`.

The plugin logs approach samples at up to 2 Hz when a fresh refined pose is
available. At arrival it logs the robot's planar and heading deviation from the
latest LiDAR detection, the distance to the filtered parking target, and the
arrival threshold. Coordinates are in metres with three decimal places. Position
deviations and the threshold are in centimetres, and heading deviation is in
degrees. `scan_age_ms` reports the elapsed ROS time since the LiDAR scan.
The trace uses a separate latest TF lookup at the arrival check. For parked
accuracy after settling, record a separate pose after the robot stops.

## Real Seggy docking endurance test

Start with the normal hardware bringup, AMCL localized, and Seggy in view of the
bay. The installed script samples map-frame positions along the pre-staging
segment and interpolates the endpoint headings along the shortest arc. Preview
the sampled goals and replay them with the same seed.

```bash
ros2 run articubot_one seggy_docking_endurance.sh 10 --seed 42 --dry-run
ros2 run articubot_one seggy_docking_endurance.sh 10 --seed 42 --log-dir /tmp
```

Each cycle navigates to the sample, docks at real_v_bay with Nav2 staging enabled,
monitors charging for 60 seconds and undocks with a 60-second server limit.
A retry reuses the same sampled pose. The default budget is two extra attempts
for navigation failures and known docking failures before insertion. The script
cancels timed-out actions and waits for a terminal result. After a failed cycle,
the next cycle navigates to a fresh sample on the pre-staging line. A failure
after the approach may have started, or a failed undock, gets one recovery
undock before navigation resumes. The runner checks stationary odometry and
observed action states before recovery. Unconfirmed Nav2 state, unconfirmed
stationary odometry and failed recovery stop the run. If all scheduled cycles
are attempted and any failed, the script returns exit status 1 at the end.

Each run writes cycles.csv, attempts.csv and events.jsonl. The event stream
records the seed, goals, action feedback, results, dock traces available on
/rosout, battery samples, and odometry snapshots at results and recovery.
The cycle summary retains the original failure and whether recovery succeeded.
Attempt records include timings, retry outcomes and charging, noncharging and
unknown dwell times. Mocked checks covered continuation after failed cycles and
stopping on unconfirmed Nav2 state or failed recovery.

### Hardware staging and approach guards

The hardware overlay checks the first fresh LiDAR target before starting the
position approach. The staging limits are 5 cm of lateral error and 5 degrees of
heading error in the dock frame. At least 20 cm of remaining longitudinal distance
is required for automatic staging correction. The log records signed longitudinal,
lateral and heading error. Negative longitudinal error means the robot is outside
the parking plane.

When Nav2 reports a LiDAR staging rejection, the public docking action can
send up to two corrections to the staging pose computed from the detected dock.
It checks for stationary odometry and active velocity safety nodes before sending
the correction. The hardware overlay temporarily uses 7 cm XY and 5 degrees yaw
navigation goal tolerances and retains the goal checker’s XY latching setting. These settings
are configurable through restaging_xy_goal_tolerance in metres and
restaging_yaw_goal_tolerance in degrees. The wrapper restores
the saved controller parameters when the correction ends. The next position
attempt checks fresh LiDAR geometry again before moving toward the dock.

During the final 8 cm, lateral error at or above the docking threshold aborts
the approach. At or beyond the parking plane, a position outside the arrival
radius also aborts. This produces a control failure rather than a staging
rejection. The endurance runner records a failed cycle and attempts a recovery
undock before advancing to the next pre-staging sample. It retries the same
cycle only for detector failures identified during initial acquisition or other
pre-approach failures.

### Per-bay charging stop delay

Set `charging_to_stop_delay` in seconds alongside `insertion_max_travel` under
each dock in docking_real.yaml or docking_sim.yaml. Launch forwards the value
to docking_alignment as docks.<dock_id>.charging_to_stop_delay. An omitted value
defaults to 0.0 seconds. The explicit Seggy catalogue values start at 0.0.

The first fresh CHARGING report during insertion starts a monotonic timer.
The wrapper continues its bounded insertion command until the delay expires,
then commands zero. The timer continues through charging-status flicker.
The braking travel threshold can command zero earlier. Battery freshness,
drift checks and insertion timeout also apply during the delay.
Success still requires stationary odometry and a current charging report.
The insertion_charge_detected trace records the selected delay.

Build and 84 Python tests passed, including immediate stop, delayed stop,
contact flicker, earlier travel-limit stopping, per-bay isolation and invalid
delay validation. Hardware timing validation is pending.

## Later phases

- Phase 2: SimpleChargingDock, existing BatteryState topic, Gazebo recharge control;
  verify charging current semantics, retries, failures, and timeouts.
- Phase 3: verify Lyrical availability of apriltag_ros; establish Arducam image,
  CameraInfo, calibration, optical TF, and detected dock PoseStamped integration.
  No apriltag_ros package or source was found in the inspected installation/workspace.
  Checked-in Seggy camera files currently describe OAK-D, with its sensor launch disabled.
- Phase 4: existing docking BT nodes, battery-aware return, undocking, and mission resumption;
  preserve velocity arbitration and safety behavior.

## Direct firmware square test — 2026-11-18

Added `articubot_one/scripts/seggy_firmware_square.py` to investigate the wheel
firmware independently of Nav2, velocity smoothing, and ROS odometry. Run it
on Seggy with ROS and other serial clients stopped. It uses `/dev/ttyACM0`,
115200 baud, the firmware's `m LEFT RIGHT` percent commands, and `e` encoder
replies. No firmware upload or code change is required.

```bash
# Preview only; the port is not opened.
python3 ~/robot_ws/src/articubot_one/scripts/seggy_firmware_square.py \
  --linear-percent 15 --angular-percent 20

# Explicitly execute one 1-metre square.
python3 ~/robot_ws/src/articubot_one/scripts/seggy_firmware_square.py \
  --linear-percent 15 --angular-percent 20 --side 1 --cycles 1 --execute
```

The linear parameter applies equal forward wheel percentages; the angular
parameter applies equal opposite wheel percentages. With 3.5 rad/s maximum
wheel speed and Seggy's geometry, these example values correspond nominally
to 0.064 m/s and 0.361 rad/s. The ROS `wheels_pwm_factor` does not participate.
Four encoder-controlled straights alternate with four 90-degree turns, with
zero commands and encoder-settling checks between segments. Whole-count
quantization and mechanical stopping distance can cause overshoot.

The timestamped JSONL records configuration, commands/replies, counts, local
estimated trajectory, velocity response, segment errors, and final closure.
Counter wraparound is handled. Communication errors, wrong-direction movement,
stalls, and segment timeouts abort and attempt a stop. Direct serial control
bypasses ROS collision monitoring; use a clear area and retain physical stop
access. The two-second firmware command watchdog remains the fallback for
communication failure. Wheel-count silence is not proof of a physical stop
when sensors fail; wheel odometry also cannot independently measure slip.

Validation: six offline tests passed, covering both square directions, signed
counter rollover, acknowledgments, malformed/missing replies, and stop cleanup
after an injected communication error. Preview validated without accessing a
serial device. No physical square test has been run yet. Full settings and
commands are documented in `articubot_one/robots/seggy/README.md`.

## Per-wheel low-speed enforcement — 2026-11-18

Direct firmware square tests were reported successful at 15% linear and 20%
angular commands. Subsequent physical trials found straight movement hesitant
at low percentages, nearly smooth at 9%, and smooth at 10%.

Added the optional initialization-time hardware parameter
`wheel_min_command_percent` to `diffdrive_arduino`; its default `0` disables the
filter. Seggy's `config/hardware.yaml` sets it to `9`, and
`description/ros2_control.xacro` passes it into the hardware plugin. Rebuild
the driver and robot description package and restart Seggy to load the changes.

The driver scales each wheel command to firmware percent, rounds to an integer,
saturates to ±100, then replaces magnitudes below the threshold with zero.
At threshold 9, ±1..8 become zero; ±9..100 pass unchanged. Wheels are handled
independently, and zero is sent through normal serial writes without waiting
for the firmware's two-second watchdog. No firmware change is needed. Encoder
feedback and odometry remain unchanged. There is no hysteresis.

At `wheels_pwm_factor: 28.5714`, the 9% wire command corresponds to approximately
0.315 rad/s per wheel, 0.038 m/s straight, or 0.163 rad/s in-place. Curves can
become pivots when the slower wheel is suppressed. Current precision docking
speeds can become zero: 0.015 m/s pure insertion is about 4%. Docking speeds
were left unchanged; re-tune and validate them before docking with the filter
enabled, or disable the filter using `wheel_min_command_percent: 0` and restart.

Validation: a complete isolated driver build succeeded. The new wheel-command
regression test passed, covering signs, rounded boundaries, disabled behavior,
independent wheels, zero/nonfinite commands, saturation, and invalid thresholds.
Existing serial, encoder/controller-odometry, and battery regression tests also
passed. The existing, unchanged tracer-format test fails because it expects
three summary lines and receives four. Seggy hardware YAML and Xacro syntax
checks passed. No live motion or installed-workspace rebuild was performed.

## Nav2 and docking speed minimums — 2026-11-18

Seggy's shared Nav2 configuration and real/simulation docking overlays now use
approximately 9.5% of the firmware 3.5 rad/s wheel maximum: 0.0406 m/s straight
and 0.1716 rad/s in-place. The driver retains its separate 9% rounded per-wheel
filter. Firmware integer percentages round the new nominal requests to about 10%.

Nav2 enables its installed `VelocityDeadbandCritic` with weight 35 and deadband
velocities `[0.0406, 0.0, 0.1716]` to discourage low-speed MPPI trajectories.
The velocity smoother uses the same body-axis deadband and replaces subminimum
components with zero. Recovery minimum speed is 0.0406 m/s and minimum rotation
is 0.1716 rad/s. Reverse velocity limits and odometry noise thresholds retain
their previous meaning; they are not nonzero speed floors. Body-axis settings
do not guarantee a minimum per-wheel speed on curves.

Both docking overlays set controller linear minimum/maximum to 0.0406 m/s and
angular maximum to 0.172 rad/s. The wrapper sets insertion speed and the new
`insertion_min_speed` to 0.0406 m/s, preventing the previous taper into the
hardware deadband. Its new `minimum_angular_speed_deg` is 9.84 degrees/s,
with existing `angular_speed` maximum 0.172 rad/s, keeping moving yaw commands
above the smoother's threshold. Both new wrapper parameters default to zero
for compatibility and must not exceed their respective maximums. Stops,
charging/travel-limit braking, cancellation, and tolerance settling still
command zero.

Insertion is faster than the previous real-robot 0.015 m/s. Travel limits,
charging delays, and braking margins were preserved. A two-second charging delay
allows roughly 8 cm of nominal motion at the new speed, subject to the travel
limit and braking stop. Live docking needs validation at the new speed.

Validation: 38 targeted speed-floor, charging-delay, controller, and docking
launch tests passed. YAML checks confirmed minimum/maximum consistency in both
overlays and the angular floor clears the smoother threshold. No robot motion
was commanded. Rebuild `dock_detector` and `articubot_one` on Seggy and restart
to load the wrapper code and configuration together.

## Alignment angular parameter names — 2026-11-18

The docking alignment wrapper now uses `min_angular_speed_deg` and
`max_angular_speed_deg`, both in degrees per second. These replace
`minimum_angular_speed_deg` and the rad/s-valued `angular_speed`; old keys are
not compatibility aliases. Both real and simulation YAMLs now specify:

```yaml
min_angular_speed_deg: 9.84
max_angular_speed_deg: 9.855
```

The maximum converts to approximately the previous 0.172 rad/s. Conversion to
radians happens inside the wrapper when producing ROS angular velocity commands.
The default minimum remains zero; the default maximum preserves the previous
0.05 rad/s equivalent. Minimum/maximum validation compares values in degrees/s.
The real YAML also had insertion minimum 0.0407 m/s above maximum 0.0406 m/s;
the maximum was raised to 0.0407 m/s to preserve the selected minimum and allow
startup. Documentation and launch tests were updated. No robot motion was run.

## Relaxed lateral approach guard — 2026-11-18

A reported docking failure at longitudinal -7.69 cm, lateral +3.32 cm,
and yaw -1.03 degrees triggered the previous 2.5 cm lateral limit in the
last 8 cm before parking. Added `approach_guard_lateral_tolerance` to the
LiDAR plugin (meters, default 0 means inherit `docking_threshold`). Seggy
real sets it to 0.04; simulation explicitly keeps the compatible 0.0 default.

The real approach corridor now permits lateral error below 4 cm inside the
existing 8 cm guard distance. At or beyond the parking plane the original
2.5 cm radial guard still applies. Final arrival, heading alignment, insertion
corridor, charging, and travel-limit checks are unchanged. Rejection messages
now include both the lateral and parking limits in centimeters. This plugin
setting is read during configuration; rebuild and restart to apply it.

A regression test exercises acceptance at 3.32 cm before parking, rejection
above 4 cm, and rejection at the parking plane with 3.32 cm radial error.
The plugin and robot package built successfully; all nine plugin regression
tests passed on an isolated DDS domain. No live motion was commanded for this change.

## References

- [Lyrical SimpleNonChargingDock API](https://api.nav2.org/nav2-lyrical/html/classopennav__docking_1_1SimpleNonChargingDock.html)
- [Lyrical SimpleChargingDock API](https://api.nav2.org/nav2-lyrical/html/classopennav__docking_1_1SimpleChargingDock.html)
- Installed plugin manifest: `/opt/ros/lyrical/share/opennav_docking/plugins.xml`.
- Installed actions: `/opt/ros/lyrical/share/nav2_msgs/action/DockRobot.action` and `UndockRobot.action`.
