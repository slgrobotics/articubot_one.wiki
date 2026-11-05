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
- [Testing commands](#testing-commands)
  - [Environment and bringup](#environment-and-bringup)
  - [Inspect interfaces, lifecycle, routing, and battery](#inspect-interfaces-lifecycle-routing-and-battery)
  - [Dock and undock after configuration approval](#dock-and-undock-after-configuration-approval)
  - [Acceptance checks](#acceptance-checks)
- [Results log](#results-log)
- [Later phases](#later-phases)
- [References](#references)

-------------

## Status

As of 2026-11-05: assessment complete; Phase 1 implementation awaits approval.
No robot code or configuration has been changed for docking, and no docking or undocking motion tests have been run.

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
`[x, y, yaw]`. Choose coordinates after checking the active world, map, footprint,
and staging clearance. Use `odom` for local docking control and `base_link` as base.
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

## Results log

| Date | Check | Observed result |
| --- | --- | --- |
| 2026-11-05 | OS and installed packages | Ubuntu 26.04.1; Lyrical docking packages and both simple plugins installed |
| 2026-11-05 | Installed interfaces | DockRobot/UndockRobot action definitions and plugin headers inspected |
| 2026-11-05 | Static launch/configuration review | Docking server already launched and lifecycle-managed; external detection required; no dock instances defined |
| 2026-11-05 | Static velocity routing review | Docking lacks remap into navigation smoother/collision-monitor path |
| 2026-11-05 | ROS discovery, domain 0 | No robot nodes found; only `/rosout` and `/parameter_events` observed |
| 2026-11-05 | Live battery/TF/routing | Not verified: robot graph unavailable during assessment |
| 2026-11-05 | Dock/undock motion tests | Not run; implementation pending approval |

Record future results here, including failures and configuration changes. Do not mark
planned commands as passed until their output and robot behavior have been checked.

## Later phases

- Phase 2: SimpleChargingDock, existing BatteryState topic, Gazebo recharge control;
  verify charging current semantics, retries, failures, and timeouts.
- Phase 3: verify Lyrical availability of apriltag_ros; establish Arducam image,
  CameraInfo, calibration, optical TF, and detected dock PoseStamped integration.
  No apriltag_ros package or source was found in the inspected installation/workspace.
  Checked-in Seggy camera files currently describe OAK-D, with its sensor launch disabled.
- Phase 4: existing docking BT nodes, battery-aware return, undocking, and mission resumption;
  preserve velocity arbitration and safety behavior.

## References

- [Lyrical SimpleNonChargingDock API](https://api.nav2.org/nav2-lyrical/html/classopennav__docking_1_1SimpleNonChargingDock.html)
- [Lyrical SimpleChargingDock API](https://api.nav2.org/nav2-lyrical/html/classopennav__docking_1_1SimpleChargingDock.html)
- Installed plugin manifest: `/opt/ros/lyrical/share/opennav_docking/plugins.xml`.
- Installed actions: `/opt/ros/lyrical/share/nav2_msgs/action/DockRobot.action` and `UndockRobot.action`.
