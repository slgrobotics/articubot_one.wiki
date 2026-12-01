# Docking in ROS 2

Use this guide to configure and operate Seggy's LiDAR-based docking in Gazebo or on the real robot. It covers the Nav2 integration, named docks, final alignment, and charging insertion. Charging hardware design is outside its scope.

Back to [Main Project Home](https://github.com/slgrobotics/articubot_one/wiki)

**Contents:**

- [Architecture](#architecture)
  - [Components and responsibilities](#components-and-responsibilities)
  - [Docking sequence](#docking-sequence)
  - [Velocity routing and safety](#velocity-routing-and-safety)
  - [Frames and pose convention](#frames-and-pose-convention)
- [Build and launch](#build-and-launch)
  - [Prerequisites](#prerequisites)
  - [Start simulation or hardware](#start-simulation-or-hardware)
- [Define docks](#define-docks)
  - [Catalogue and geometry](#catalogue-and-geometry)
  - [Detection and named selection](#detection-and-named-selection)
- [Configure docking behavior](#configure-docking-behavior)
  - [Staging, approach, and arrival](#staging-approach-and-arrival)
  - [Re-staging and final alignment](#re-staging-and-final-alignment)
  - [Charging insertion](#charging-insertion)
- [Dock and undock](#dock-and-undock)
  - [Select a named dock](#select-a-named-dock)
  - [Undock](#undock)
- [Diagnose common problems](#diagnose-common-problems)
  - [Inspect the running configuration](#inspect-the-running-configuration)
  - [Read detection and approach diagnostics](#read-detection-and-approach-diagnostics)
  - [Resolve failures](#resolve-failures)
- [Implementation reference](#implementation-reference)
- [Further documentation](#further-documentation)

-------------

## Architecture

The implementation uses Nav2 for navigation to staging, dock approach, and undocking. A LiDAR detector supplies the measured parking pose. A wrapper completes heading alignment and, when enabled for the selected bay, moves forward to engage charging contacts.

### Components and responsibilities

| Component | Responsibility |
|---|---|
| `dock_detector` | Detects the selected V-shaped or trapezoidal bay in `sensor_msgs/msg/LaserScan`. Publishes its parking pose and diagnostics. It does not drive the robot. |
| `dock_detector_interfaces` | Defines `SelectDock.srv` and `DockDetection.msg`, which identify both the named dock and the acquisition session. |
| `dock_detector_nav2::LidarDock` | Thin C++ Nav2 plugin derived from `opennav_docking::SimpleNonChargingDock`. Selects the detector target, validates incoming poses, filters measurements, and enforces approach/arrival checks. |
| `/docking_server` | Nav2 lifecycle server. Owns staging navigation, approach control, its configured retries, and `/undock_robot`. Its docking action is remapped to `/dock_robot_position` when the wrapper is enabled. |
| `/docking_alignment` | Owns the public `/dock_robot` action. Calls Nav2 positioning, handles eligible LiDAR re-staging requests, then performs yaw alignment and optional forward insertion with charging confirmation. |
| Seggy bringup | Loads the catalogue and docking overlay, merges them with the normal Nav2 configuration, and connects the nodes to the existing velocity pipeline. |

```mermaid
flowchart TD
    Client[CLI or mission controller] -->|DockRobot: dock ID| Wrapper[docking_alignment: /dock_robot]
    Wrapper -->|positioning| Nav2[docking_server: /dock_robot_position]
    Nav2 -->|staging| Navigation[Nav2 navigation]
    Nav2 --> Plugin[LidarDock plugin]
    Plugin -->|SelectDock| Detector[dock_detector]
    Scan[LaserScan and TF] --> Detector
    Detector -->|DockDetection: ID, token, pose| Plugin
    Detector -->|fresh acquisition for alignment| Wrapper
    Battery[BatteryState] --> Wrapper
    Client -->|UndockRobot| Nav2
```

### Docking sequence

1. The caller sends a **named dock ID** to `/dock_robot`, normally with `navigate_to_staging_pose: true`.
2. Nav2 navigates to the staging pose derived from that dock's map prior and configured staging offsets. It can skip this trip when already within `dock_prestaging_tolerance`.
3. The plugin selects that dock in the detector. Fresh LiDAR measurements replace the prior for close-range control. On hardware, the staging gate checks lateral offset, heading, and distance outside the parking plane. An eligible staging rejection can trigger the wrapper's bounded re-staging procedure.
4. Nav2 drives toward the measured parking pose while the plugin checks the approach geometry. Reaching the position radius completes the **positioning phase**, not the public docking action.
5. The wrapper waits for the positioning action to release control and the robot to settle, reacquires the same dock, and turns in place until heading and position satisfy its alignment checks.
6. With `insertion_max_travel: 0`, docking succeeds after alignment. With a positive limit, the wrapper performs forward insertion and requires charging confirmation before reporting success.

When the wrapper is enabled, launch intentionally sets the plugin's runtime yaw acceptance to 180° for the position handoff. The configured final yaw tolerance is retained by the wrapper and tracing. This allows one controller to finish positioning before the other corrects heading.

### Velocity routing and safety

Navigation, Nav2 docking, and the alignment wrapper use the same stamped velocity path:

```text
Nav2 controller / behavior / docking server / docking_alignment
  -> cmd_vel_raw
  -> velocity_smoother
  -> cmd_vel_smoothed
  -> collision_monitor
  -> cmd_vel_nav
  -> twist_mux
  -> diff_cont/cmd_vel
  -> ros2_control differential-drive controller
  -> diffdrive_arduino and wheel firmware, or Gazebo
```

The messages are `geometry_msgs/msg/TwistStamped`. The smoother limits velocity and acceleration, Collision Monitor can reduce or stop motion, and `twist_mux` preserves command priorities and locks. `diff_cont` applies its own limits and converts body velocity into wheel commands. On hardware, `diffdrive_arduino` converts wheel rad/s into firmware commands.

Do not run independent motion actions or the standalone `dock_controller` alongside an active docking action. The wrapper checks competing Nav2 actions, pipeline lifecycle state, odometry, and TF during its own control phases. Mission software should wait for a terminal docking result before requesting another movement.

### Frames and pose convention

- **`map`** holds the named dock priors. Localization must match the saved map; changing the map can require updating those priors.
- **`odom`** is the continuous frame for detector output and local docking control.
- **`base_link`** is the robot reference point used for parking and alignment.
- The LiDAR scan frame must have valid timestamped TF into the control frame.

A dock pose represents the desired **parking position of `base_link`**, not the V apex or the charging-contact location. Its yaw always points **into the bay**, regardless of whether the robot approaches forward or backward. `parking_offset` places the parking pose outside the backing geometry along the bay centerline.

The current Seggy configurations use forward docking. For the real V bay, the parking offset is 0.60 m from the apex, with staging another 0.50 m outward. Nominal `base_link` distances from the apex are therefore 0.60 m at parking and 1.10 m at staging, before charging insertion.

## Build and launch

### Prerequisites

Use the Lyrical-compatible Nav2 installation or compatibility overlay used by the robot. The docking server packages are named `opennav_docking` and `opennav_docking_core`; the ROS actions come from `nav2_msgs`. Do not substitute configuration from another ROS distribution without checking its interfaces.

Seggy needs working navigation and localization, a current `/scan`, odometry, and the `map -> odom -> base_link -> laser` TF chain. Charging insertion also needs fresh battery status. Confirm that the configured staging pose and approach are physically accessible.

Build the docking packages and robot integration in the existing workspace:

```bash
cd ~/robot_ws
source /opt/ros/lyrical/setup.bash
# If this deployment uses the Nav2 compatibility workspace:
source ~/nav2_compat_ws/install/setup.bash
colcon build --packages-up-to dock_detector_nav2 articubot_one
source install/setup.bash
```

Source the same overlays in shells used to operate the robot. Rebuild and restart the affected nodes after changing package code or packaged configuration.

### Start simulation or hardware

For Gazebo:

```bash
ros2 launch articubot_one seggy.launch.py use_sim_time:=true enable_docking:=true
```

For the real robot, add docking to the usual Seggy launch command, preserving its map and localization arguments:

```bash
ros2 launch articubot_one seggy.launch.py use_sim_time:=false enable_docking:=true
```

Docking defaults to enabled in simulation and disabled on hardware. The normal launch starts the detector, wrapper, and lifecycle-managed docking server; do not start another copy manually.

The launch arguments `docking_catalogue` and `docking_params_file` can select alternate files. Their defaults depend on `use_sim_time`:

| Purpose | Real robot | Simulation |
|---|---|---|
| Named dock catalogue | `robots/seggy/config/docking_real.yaml` | `robots/seggy/config/docking_sim.yaml` |
| Server and alignment settings | `robots/seggy/config/docking_nav2_real.yaml` | `robots/seggy/config/docking_nav2_sim.yaml` |

The launch merges the normal `nav2_params.yaml`, the catalogue, and the selected docking settings into a temporary `/tmp/seggy-nav2-docking-*.yaml`. This generated file is the combined runtime configuration, not a separate source to maintain. Edit the persistent source files; normal launch removes its generated file on shutdown.

## Define docks

### Catalogue and geometry

Edit the selected catalogue under `dock_detector.ros__parameters`. Shared detector settings apply to that robot; each entry under `docks` overrides its shape, pose prior, and geometry. Every named entry must also appear in `dock_ids`.

The supplied IDs are `real_v_bay` on hardware, and `sim_trapezoid_bay` and `sim_v_bay` in simulation. To add a dock, add a new ID and matching entry. For example, this is the structure of a V-bay entry; supply coordinates valid for the robot's map:

```yaml
dock_detector:
  ros__parameters:
    expected_frame: map
    fixed_frame: odom
    dock_ids: [real_v_bay]
    docks:
      real_v_bay:
        target_shape: v_shaped_bay
        expected_dock_x: 1.469614
        expected_dock_y: 1.272556
        expected_dock_yaw_deg: 7.983637
        insertion_max_travel: 0.16
        charging_to_stop_delay: 2.0
        v_shaped_bay:
          panel_width: 0.70
          flare_angle_deg: 55.0
          parking_offset: 0.60
          max_apex_gap: 0.25
          joint_refinement: true
```

This is an entry example, not a replacement for the complete catalogue. Keep the shared scan, association, and freshness settings from the selected file.

| Setting | Meaning |
|---|---|
| `target_shape: v_shaped_bay` | Two equal-width panels forming a V. |
| `target_shape: trapezoid_bay` | Equal-width rear and flared side panels forming a trapezoidal backing. |
| `panel_width` | Width measured along each panel, in meters. |
| `flare_angle_deg` | Each side panel's angle from the outward opening centerline. A V opening is twice this angle. |
| `parking_offset` | Distance outward from the backing reference to the parking pose, in meters. |
| `expected_dock_x`, `expected_dock_y`, `expected_dock_yaw_deg` | Parking-pose association prior in `expected_frame`; yaw points into the bay. |
| `position_tolerance`, `yaw_tolerance_deg` | Limits for associating a measured parking pose with the expected dock. These are detection limits, not arrival tolerances. |
| `angle_tolerance_deg` | Allowed error in the detected shape's opening angle. |
| `joint_refinement` | Fits the supported panels together using the configured geometry. |

Keep shape-specific settings inside `v_shaped_bay` or `trapezoid_bay`. The detector does not infer an arbitrary bay shape: dimensions and heading must match its configured model.

### Detection and named selection

The detector crops scan points around the expected dock, extracts line segments, forms shape candidates, and applies geometry and prior-association checks. Optional joint refinement fits the panels together with fixed dimensions and opening angle. Both V panels need adequate support; the detector cannot reconstruct a reliable V from only one visible panel.

In catalogue mode the detector starts idle. The plugin requests a dock through `dock_detector/select_dock`, supplying a unique acquisition token. The resulting `DockDetection` contains the pose, dock ID, and token. The plugin rejects measurements from another dock/session, measurements preceding selection, and stale or invalid poses. Filtering resets between acquisitions and runs once per new scan. A release request only releases its matching session.

The standalone `detected_dock_pose` topic is useful for visualization; the named Nav2 integration consumes the identified `dock_detector/detection` stream. Keep external detection translations and rotations at identity: the detector already publishes the parking pose, so a camera-style offset would move the target twice.

For multiple robots, run a separate detector and docking stack in each namespace. Configure TF frame names explicitly as well as topic namespaces. Named dock selection does not reserve a physical bay; shared-dock allocation belongs to the mission or fleet layer.

## Configure docking behavior

The following values describe the checked-in **real Seggy** settings. Use the selected YAML as the authority for a deployment; runtime overrides and local configuration can differ.

### Staging, approach, and arrival

Set these under `docking_server.ros__parameters` in `docking_nav2_real.yaml`:

| Parameter | Value | Role |
|---|---:|---|
| `dock_prestaging_tolerance` | 0.10 m | Distance within which Nav2 can skip initial staging navigation. |
| `lidar_dock.staging_x_offset` | −0.50 m | Staging offset outward from the parking pose. |
| `lidar_dock.staging_lateral_tolerance` | 0.08 m | Initial LiDAR gate's lateral allowance relative to the dock axis. |
| `lidar_dock.staging_yaw_tolerance` | 5° | Initial LiDAR gate's heading allowance. |
| `lidar_dock.staging_min_distance` | 0.20 m | Minimum distance outside the parking plane when starting the local approach. |
| `lidar_dock.approach_guard_distance` | 0.08 m | Starts the near-dock guard this far before the parking plane. |
| `lidar_dock.approach_guard_lateral_tolerance` | 0.05 m | Near-dock lateral allowance. Zero inherits `docking_threshold`. |
| `lidar_dock.docking_threshold` | 0.025 m | Final planar arrival radius and parking-plane guard radius. |
| `lidar_dock.docking_threshold_yaw` | 5° | Final heading tolerance, enforced by the alignment wrapper. |
| `lidar_dock.external_detection_timeout` | 0.5 s | Accepted detection/transform freshness for local docking. |
| `controller.v_linear_min` / `v_linear_max` | 0.0406 / 0.0407 m/s | Nav2 dock-approach linear speeds. |
| `controller.v_angular_max` | 0.172 rad/s | Maximum angular speed during the Nav2 approach. |

The approach guard uses dock-relative coordinates: negative longitudinal displacement is outside the parking plane; lateral displacement is perpendicular to the dock axis. In the last 8 cm, absolute lateral error at or above 5 cm aborts. **At or past the parking plane**, distance outside the 2.5 cm parking radius also aborts, even if the 5 cm lateral allowance is satisfied. There is no longitudinal overshoot allowance in this implementation.

Changing `approach_guard_lateral_tolerance` relaxes the approach corridor independently. Changing `docking_threshold` also changes arrival, the parking-plane guard, and the base position allowance passed to the wrapper. Simulation currently disables the staging and approach guards with zero-valued settings.

### Re-staging and final alignment

Set these under `docking_alignment.ros__parameters`:

| Parameter | Real Seggy value | Role |
|---|---:|---|
| `restaging_goal_checker` | `general_goal_checker` | Nav2 goal checker temporarily adjusted for LiDAR re-staging. Empty disables this procedure. |
| `restaging_xy_goal_tolerance` | 0.07 m | Temporary re-staging position tolerance. |
| `restaging_yaw_goal_tolerance` | 5° | Temporary re-staging heading tolerance. |
| `max_restaging_retries` | 2 | Maximum wrapper re-staging attempts for eligible staging failures. |
| `alignment_position_margin` | 0.02 m | Added to `docking_threshold` during yaw alignment: 4.5 cm combined allowance. |
| `min_angular_speed_deg` | 9.84°/s | Minimum nonzero yaw-alignment command. Zero disables the floor. |
| `max_angular_speed_deg` | 9.855°/s | Maximum yaw-alignment command. |
| `alignment_timeout` | 12 s | Time allowed for final alignment after reacquisition. |

A staging rejection can carry a corrected staging pose derived from the LiDAR measurement. The wrapper stops the previous motion, temporarily applies the configured goal-checker tolerances, requests a Nav2 move, restores the original tolerances, and retries positioning. It does not override the goal checker's `stateful` behavior. The fresh LiDAR gate remains a separate check after Nav2 finishes.

The alignment controller bounds its proportional turn command between the angular minimum and maximum while heading is outside tolerance. Within tolerance it commands zero and waits for settling. These parameters do not set the Nav2 approach controller's angular speed. Both are degrees/second; ROS velocity messages and the inherited Nav2 `v_angular_max` remain radians/second.

For backward **positioning**, keep the detector heading pointing into the bay and configure Nav2's `dock_direction: backward` with a corresponding staging heading. The inherited `staging_yaw_offset` is in radians, so an opposite-facing staging heading uses π. Keep `rotate_to_dock: false` for this plugin. The wrapper's charging insertion supports **forward docking only**; disable insertion globally and for all selected bays before configuring backward docking.

### Charging insertion

The plugin's inheritance from `SimpleNonChargingDock` describes the Nav2 **positioning phase**. Charging confirmation is implemented by the wrapper, not by switching the plugin to `SimpleChargingDock`.

Configure the selected bay's `insertion_max_travel` and `charging_to_stop_delay` in the **catalogue**. Launch passes these per-bay values to the wrapper. A zero insertion limit means position-and-align only; a positive limit enables forward insertion and requires charging confirmation. The wrapper's global insertion limit is the fallback for bays without an override.

| Setting | Real Seggy value | Role |
|---|---:|---|
| `docks.real_v_bay.insertion_max_travel` | 0.16 m | Maximum measured travel from the insertion start. |
| `docks.real_v_bay.charging_to_stop_delay` | 2 s | Delay from the first charging report before requesting a charging-triggered stop. |
| `insertion_min_speed` / `insertion_speed` | 0.0407 / 0.0407 m/s | Moving insertion floor and ceiling. |
| `insertion_stop_margin` | 0.03 m | Reserved stopping distance, plus a velocity-dependent allowance. |
| `insertion_timeout` | 15 s | Maximum insertion/confirmation duration. |
| `battery_topic` | `battery/battery_state` | `sensor_msgs/msg/BatteryState` input. |

The wrapper latches the aligned dock pose and monitors subsequent robot motion using odometry/TF. It rejects more than 1 cm lateral drift, more than 5 mm backward movement, heading outside the configured final tolerance, or travel beyond the selected bay's limit. Insertion floors never override an explicit stop.

Charging status must be fresh, with `present: true` and `power_supply_status: 1` (`CHARGING`). The delay starts on the first charging report and continues through status flicker. A travel-limit braking stop can occur before the delay expires. The wrapper succeeds only after the robot has been stationary for at least 0.3 s and charging is still confirmed. Missing/stale battery input or failure to confirm charging produces failure, not a successful dock.

Hardware battery data is converted by `battery_state_compat` from the battery broadcaster to `battery/battery_state`. In simulation, the compatibility node normalizes the bridged `battery/sim_raw_state`. A detected pose alone does not simulate electrical contact: Gazebo recharge requires its recharge controls or a mission controller that manages them. The patrol commander's `simulate_dock_recharge` option supplies that handshake when configured with simulation time and the same dock catalogue.

Keep docking-specific speed floors in the docking configuration. The shared navigation smoother currently has `deadband_velocity: [0.0, 0.0, 0.0]` to preserve small steering corrections. A body linear/angular floor does not equal a per-wheel floor on a curve. The optional hardware `wheel_min_command_percent` is an initialization-time `diffdrive_arduino` setting, not a `/diff_cont` node parameter; omission disables that filter.

## Dock and undock

### Select a named dock

On the real robot, request staging and docking in one action:

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: real_v_bay, navigate_to_staging_pose: true}" \
  --feedback
```

In simulation, use either named bay:

```bash
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: sim_v_bay, navigate_to_staging_pose: true}" \
  --feedback

# Alternatively, select the trapezoidal bay.
ros2 action send_goal /dock_robot nav2_msgs/action/DockRobot \
  "{use_dock_id: true, dock_id: sim_trapezoid_bay, navigate_to_staging_pose: true}" \
  --feedback
```

Run one action at a time. The public wrapper requires a named ID from the loaded catalogue. It chooses the detector target automatically; callers do not need to invoke `SelectDock` themselves. `/dock_robot_position` is the internal positioning action and does not provide the complete alignment/insertion workflow.

The simulation catalogue enables insertion, so a successful full docking action also needs simulated charging status. For position-only operation, use a catalogue with `insertion_max_travel: 0.0` for the selected bay rather than treating a charging error as success.

For a namespaced robot, prefix action and diagnostic names, for example `/robot1/dock_robot`. The ID identifies a catalogue entry; it is not the ROS namespace.

### Undock

After the docking action has terminated:

```bash
ros2 action send_goal /undock_robot nav2_msgs/action/UndockRobot \
  "{dock_type: lidar_dock, max_undocking_time: 60.0}" \
  --feedback
```

`dock_type` identifies the **plugin type**, not the named bay. Undocking is handled by Nav2 using the plugin's staging configuration. A mission controller should confirm the action result before resuming navigation; reconnecting charging contacts or a mission pause requires its own policy.

## Diagnose common problems

### Inspect the running configuration

```bash
ros2 node list
ros2 lifecycle get /docking_server
ros2 param get /docking_server docks
ros2 action info /dock_robot
ros2 action info /undock_robot
ros2 param get /docking_server lidar_dock.docking_threshold
ros2 param get /docking_server lidar_dock.approach_guard_lateral_tolerance
ros2 param get /docking_alignment min_angular_speed_deg
ros2 param get /docking_alignment max_angular_speed_deg
ros2 param get /docking_alignment docks.real_v_bay.insertion_max_travel
ros2 param get /docking_alignment docks.real_v_bay.charging_to_stop_delay
ros2 topic echo /battery/battery_state --once
```

Use a **space**, not `=` or `:`, between a parameter name and value in `ros2 param set`. A successful parameter-service response does not prove that a node applies the value dynamically: the detector and wrapper cache their settings at startup, and plugin settings are loaded during configuration. Edit the selected source YAML and restart to apply these settings reliably.

### Read detection and approach diagnostics

Enable `lidar_dock.trace_enabled: true` in the docking overlay and restart the docking stack. `DOCK:` reports approach geometry and `ALIGN:` reports wrapper phase changes, commands, settling, insertion, charging detection, and the final result.

Trace positions are meters; deviations are centimeters; heading errors are degrees. `scan_age_ms` shows measurement delay. Longitudinal and lateral errors are expressed along and across the dock axis. Robot-minus-dock heading in the plugin trace and target-minus-robot heading in wrapper control can have opposite signs.

The detector publishes `dock_detector/markers`, `dock_detector/diagnostics`, `dock_detector/confidence`, and `dock_detector/detected`. Add its `MarkerArray` topic to RViz to inspect the fitted target and heading. A confidence value is diagnostic information, not proof of physical docking. In catalogue mode, an idle detector without an active selection is normal.

### Resolve failures

| Symptom | What to inspect |
|---|---|
| Action waits for a server | Confirm docking was enabled and the wrapper/server started; inspect lifecycle state and launch output. |
| Dock ID is not in the database | Check `/docking_server`'s `docks` parameter and the selected catalogue. Add the ID and matching entry, rebuild if packaged, and restart. |
| No fresh dock pose | Check `/scan`, timestamps, sensor TF, matching panel geometry, dock priors, and visibility of both panels. |
| LiDAR staging rejected | Check the measured dock-relative lateral/heading error and staging distance. Check re-staging retries and Nav2 goal-checker behavior. |
| `LiDAR approach guard` | Compare `longitudinal_cm`, `lateral_cm`, `lateral_limit_cm`, and `parking_limit_cm`. Increasing the approach lateral allowance does not relax the parking-plane radius. |
| Alignment times out | Check actual wheel response, motion arbitration, odometry, pose freshness, alignment position allowance, and yaw floor/ceiling. |
| Insertion drift or travel-limit failure | Inspect the aligned starting pose, measured heading/lateral drift, travel cap, and stopping distance. The approach guard and insertion corridor are separate checks. |
| Charging not confirmed | Check the actual battery charging report, freshness, per-bay delay, contact engagement, and simulated recharge integration where applicable. |
| A new map or LiDAR changes behavior | Recheck TF/calibration and map priors. Keep physical panel dimensions unchanged unless the dock itself changed. |

Read `error_msg` as well as `error_code`: code 905 can describe several distinct control failures. An aborted action is not confirmation that charging is absent; the robot may have made contact before the failure. Resolve its physical state before issuing recovery motion.

## Implementation reference

Use these files when adapting the integration to another robot or changing docking behavior:

| Repository and file | Main implementation point |
|---|---|
| [articubot_one/articubot_one/launch_utils/docking.py](https://github.com/slgrobotics/articubot_one/blob/lyrical/articubot_one/launch_utils/docking.py) | Catalogue/overlay loading, parameter merge, namespace propagation, public/internal action routing, per-bay insertion overrides, and handoff yaw configuration. |
| [articubot_one/launch/navigation_launch.py](https://github.com/slgrobotics/articubot_one/tree/lyrical/launch/navigation_launch.py) | Lifecycle-managed docking server in composed and standalone modes; velocity remapping to `cmd_vel_raw`. |
| [articubot_one/robots/seggy/config/docking_*.yaml](https://github.com/slgrobotics/articubot_one/tree/lyrical/robots/seggy/config) | Named dock catalogues and hardware/simulation behavior settings. |
| [dock_detector/dock_detector/dock_detector_node.py](https://github.com/slgrobotics/dock_detector/blob/main/dock_detector/dock_detector_node.py) | ROS scan input, named acquisition, pose/marker/diagnostic publication. |
| [dock_detector/dock_detector/catalogue.py](https://github.com/slgrobotics/dock_detector/blob/main/dock_detector/catalogue.py) | Dock selection and acquisition-token ownership. |
| [dock_detector/dock_detector/shape_parameters.py](https://github.com/slgrobotics/dock_detector/blob/main/dock_detector/shape_parameters.py) and [core/](https://github.com/slgrobotics/dock_detector/tree/main/dock_detector/core) | Human-facing geometry schema, shape matching, transforms, and joint fitting. |
| [dock_detector/dock_detector/nav2_config_merger.py](https://github.com/slgrobotics/dock_detector/blob/main/dock_detector/nav2_config_merger.py) | Builds Nav2 dock database entries from the catalogue, including an explicit `id` matching each catalogue key. |
| [dock_detector/dock_detector/docking_alignment.py](https://github.com/slgrobotics/dock_detector/blob/main/dock_detector/docking_alignment.py) | Public action orchestration, eligible re-staging, final yaw alignment, bounded insertion, battery confirmation, and stop handling. |
| [dock_detector_interfaces/msg/DockDetection.msg](https://github.com/slgrobotics/dock_detector_interfaces/blob/main/msg/DockDetection.msg) and [srv/SelectDock.srv](https://github.com/slgrobotics/dock_detector_interfaces/blob/main/srv/SelectDock.srv) | Dock/session identity and selection protocol. |
| [dock_detector_nav2/src/lidar_dock.cpp](https://github.com/slgrobotics/dock_detector_nav2/blob/main/src/lidar_dock.cpp) | Nav2 plugin acquisition, freshness checks, pose filtering, staging/approach guards, arrival checks, and tracing. |
| [dock_detector_nav2/plugins.xml](https://github.com/slgrobotics/dock_detector_nav2/blob/main/plugins.xml) | Pluginlib export loaded by the docking server. |

The C++ plugin builds against the Nav2 headers and libraries in the selected ROS installation/overlay. The Nav2 source tree is not required at runtime. Keep the build and runtime overlays consistent to avoid interface or ABI mismatches.

Mission software can call the same public actions from a behavior tree or action client. Battery-aware dock selection, physical bay reservation, charging dwell policy, and mission resumption belong above this docking stack.

## Further documentation

- [Seggy configuration and bringup](https://github.com/slgrobotics/articubot_one/tree/lyrical/robots/seggy)
- [LiDAR dock detector](https://github.com/slgrobotics/dock_detector)
- [Nav2 LiDAR docking plugin](https://github.com/slgrobotics/dock_detector_nav2)
- [Named docking interfaces](https://github.com/slgrobotics/dock_detector_interfaces)
- [ROS 2 Lyrical docking package](https://docs.ros.org/en/lyrical/p/opennav_docking/)

Back to [Main Project Home](https://github.com/slgrobotics/articubot_one/wiki)
