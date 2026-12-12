## Notes and Current project status

This document lists my recent status reports, observations, problems, and fixes. (Updated frequently.)

<img width="256" height="384" alt="Sergei-ROS2-mad-scientist" src="https://github.com/user-attachments/assets/cdb05202-3060-4f21-9394-05a0dc8f1bcf" />

> **Note:**
> - I create and destroy *dev* branch at my convenience. You can always clone it if it is gone and was recreated.
> - Current branch is *[lyrical](https://github.com/slgrobotics/articubot_one)* - it is also default. It is in active development with all latest bells and whistles.


### 2026-12-12

Completed [Keepout Mask Publisher](https://github.com/slgrobotics/keepout_mask_publisher) package.

Figured out how to make SLAM Toolbox work outdoors with LiDAR
- https://github.com/slgrobotics/outdoors_loc_nav#slam-toolbox-and-the-scan-relay

Dragger is rock stable outdoors, maps and navigates fine.

### 2026-11-25

Completed the LiDAR-only docking (sim and live) for Seggy:
- https://github.com/slgrobotics/articubot_one/tree/lyrical/docs/seggy_docking

Working on autonomous patrol:
- https://github.com/slgrobotics/articubot_one/blob/lyrical/README_patrol.md

*lyrical* branch is nice and stable, why not sync *dev* branch with it. Done.

-----------------

<details>
<summary>Click <b>here</b> to peek into the past postings</summary>

### 2026-10-11

I am finishing the transition to ROS2 Lyrical Luth and Ubuntu 26.04.1 for all my dev machines and robots.
All is going well. Details are [here](https://github.com/slgrobotics/articubot_one/wiki/Jazzy-to-Lyrical-migration).

- Please note *"lyrical"* branch: https://github.com/slgrobotics/articubot_one/tree/lyrical - obviously, the most current and greatly improved.
- Some of my "package repositories" have new *lyrical* branches where code differences are substantial and backward compatibility cannot be assured.

### 2026-05-17

I am on a "*Grass Mowing Leave*" from ROS - periodically working on [GrassRoamer](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Lawnmower/README.md) and only occasionally on ROS2 projects.

Ubuntu 26.04 is full steam, and ROS2 [Lyrical Luth](https://docs.ros.org/en/rolling/Releases/Release-Lyrical-Luth.html) LTS is expected soon.

**Note:** it is not yet possible to do `apt release-update` 24.04 -> 26.04 - until 26.04.01 is released, likely in September. Only clean installs are supported so far.

Meanwhile, please visit [HB Robotics Knowledge Base](https://wimblerobotics.github.io/) - star it and [contribute](https://wimblerobotics.github.io/contributing/).

### 2026-03-23
Working on a "stereo streamer" (Jetson Nano/RPi 5) with dual cameras feeding ROS2 PointCloud2 for navigation.

I expect this setup to outperform LIDAR in outdoor object avoidance while offering more reliability and flexibility than off-the-shelf solutions like the OAK-D.

WIP: https://github.com/slgrobotics/jetson_nano_b01/blob/main/STEREO_SERVER.md

### 2026-03-07
A deeper dive into image inference on the old (2019) Jetson Nano.

Here is the new repository with the experiment log:
- https://github.com/slgrobotics/jetson_nano_b01

### 2026-02-26
I've been playing with my old Jetson Nano, trying to put it to work on anything AI related. Not much luck; here are my notes:
- https://github.com/slgrobotics/articubot_one/wiki/Ollama-on-Jetson-Nano
- https://github.com/slgrobotics/articubot_one/wiki/Jetson-Nano:-%22jetson%E2%80%90inference%22-container

The Ollama on a desktop machine works quite well:
- https://github.com/slgrobotics/articubot_one/wiki/Ollama-in-Docker-%E2%80%90-isolated
- https://github.com/slgrobotics/articubot_one/wiki/Docker-on-a-Desktop

More AI to explore, hopefully related to robotics.

### 2026-02-17
I finished working on [BNO08x driver](https://github.com/slgrobotics/bno08x_ros2_driver) optimizations, all checked in, submitted a [PR](https://github.com/bnbhat/bno08x_ros2_driver/pull/19) to upstream.

This is the last of the four IMU drivers, more info [here](https://github.com/slgrobotics/articubot_one/wiki/IMUs-%E2%80%90-Tips-and-Lessons).

### 2026-02-14
I finished working on [BNO055 driver](https://github.com/slgrobotics/bno055) optimizations, all checked in, submitted a [PR](https://github.com/flynneva/bno055/pull/83) to upstream.

### 2026-02-04
I’m still working on several IMU sensors, trying to get all of them to deliver reliable data.
IMUs are a fascinating area, but much of the available information is confusing, and many ROS 2 drivers are buggy.

I’m about a week away from finishing this rabbit hole and will update the code and publish my findings soon.

### 2025-12-25

Merged Dev -> Main and re-created Dev branch from Main:
- face aware [Behavior Tree](https://github.com/slgrobotics/articubot_one/wiki/Behavior-Tree-for-Gesture-and-Face-Detection-Sensor) for Seggy,
- EKF filters moved to first cycle in launch files
- Seggy, Turtle - tested fine. Dragger works [outdoors](https://photos.app.goo.gl/eAdKiD7YYnL9Vou6A), with or without GPS signal.

### 2025-12-21

Working on Nav2 Behavior Trees - trying to have Seggy do something when reacting to Face and Gesture sensor.

Details [here](https://github.com/slgrobotics/slg_bt_plugins). All code checked in and (mostly) works.

**AI helpers:** At the moment I am balancing between three AI options:
- **ChatGPT.com** - it's been very helpful, very slow and I don't seem to hit their daily limit. Maybe, with my crazy ROS2 questions - they feel like they need to pay me, not charge ;-).
- **VS Studio Code Copilot** - convenient because of its integration with VS Code, but I hit their monthly limit in about 10 days. For the remaining 20 it gives me good auto-continue help, but doesn't chat with me. I am tempted to pay $10 monthly for it though, but other AI's are too good of an alternative.
- Chrome browser "**AI Mode**" is lightning fast and often less hallucinating than ChatGPT.com. It's fun to ask one "*why this won't work*" about another's solution and feed its response back.

It will be interesting if *ChatGPT.com* becomes faster or better on the "Plus" plan - I am on a trial now, will see.
- P.S.: wow, it is fast and feels even smarter. That's what $20/month does to silicon brains. And we all thought it's more electricity... ;-) 

### 2025-12-07

Added [test worlds](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README.md#test-worlds):
*sonoma_racetrack, warehouse, baylands*

Merged the *dev* branch into *main*, deleted and re-created the *dev* branch.

Map Server and SLAM Toolbox work fine with Dragger (using [Outdoors Localization](https://github.com/slgrobotics/outdoors_loc_nav) package).

Cartographer works with [initial_pose_serv](https://github.com/slgrobotics/outdoors_loc_nav/blob/main/outdoors_loc_nav/util/initial_pose_serv.py).
Still testing.

Seggy navigating through a doorway: https://youtu.be/xpDTbzaKAi0

### 2025-11-24

Added a "slap-on" [Outdoors Localization](https://github.com/slgrobotics/outdoors_loc_nav) package.

It simplifies adding GNSS/Navsat localization to any robot, by launching pre-configured and tuned
*Navsat Transform* and *EKF (IMU + Odom + GPS)* nodes, plus one of the standard localizers (Map Server, SLAM Toolbox, AMCL).

### 2025-11-20

Merged Dev -> Main. See below for changes.

### 2025-11-17

#### Status:
- refactored most launch files. The result is a much clearer and more maintainable structure.

Here’s what I (with some ”[gentle encouragement](https://github.com/slgrobotics/articubot_one/wiki/Conversations-with-Overlords)" from our AI Overlords) ended up with:

The robot launch files are now split into:

> - drive launch — everything related to wheels, diff drive, twist_mux, etc.
> - sensors launch (IMU, LIDAR, others)
> - localizers launch  (mostly SLAM Toolbox, others optional)
> - robot launch — pulls all the above together and adds *Nav2* with the robot's configuration

Simulation is achieved simply by setting `use_sim_time: true` in the command line (and there is a wrapper for convenience)

RViz2 launches as usual on the Desktop and pulls the joystick with it.

You can see the results in my [repo](https://github.com/slgrobotics/articubot_one/tree/dev/robots/seggy/launch) 

The retired *Plucky* folder was left untouched for historical reasons, while *Seggy*, *Dragger*, and *Turtle* all received the necessary haircut.

All the above is work (fun) in progress; the dev branch will ultimately be merged into main.

- I am also trying to make my notes more readable, using GitHub Wiki: https://github.com/slgrobotics/articubot_one/wiki - the sidebar makes a huge difference.

- I picked up two [GY-BNO085](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO085%20IMU.md) IMUs and tested them on Seggy—these things are fantastic. Self-calibrating, accurate, and rock-solid reliable. Compared to all the IMUs that caused headaches over the years, these are on a different level.

#### Problems and fixes
- I had to fork and modify BNO08x driver to publish realistic orientation covariances
- Tuned the EKF to properly fuse IMU and wheel odometry
- I've got more criticism on my improved repo from the Overlords: https://chatgpt.com/s/t_691b90f26e408191b19bfca0c61cc16c

#### Plans
- there are some features of Dragger's launch files that haven't been ported yet (sonars, aerial map, navsat in sim) - that needs work

---------------

### 2025-11-09

#### Status:

- installed ROS2 [Kilted](https://docs.ros.org/en/kilted/Installation/Ubuntu-Install-Debs.html) Desktop on a spare machine (I5, Ubuntu 24.04) alongside Jazzy.
- installed Kilted Base on Turtle (RPi4 overclocked to 2GHz, Ubuntu 24.04) also alongside Jazzy
- Updated `~/bashrc` to allow switching between distributions:
```
source /opt/ros/kilted/setup.bash
#source /opt/ros/jazzy/setup.bash
```

#### Problems and fixes

On the Desktop side:
- Updated *ros_battery_monitoring* to make Jazzy code also Kilted-compatible - details [here](https://github.com/slgrobotics/ros_battery_monitoring/commit/635043eec933e5e9169ab7d871b9397979a27e05)
- Verified that:
  - `ros2 launch articubot_one seggy_sim.launch.py` runs successfully (same for *plucky, dragger, turtle*)
  - `ros2 launch articubot_one launch_rviz.launch.py use_sim_time:=false` works as expected

On-board RPi side (Turtle):
- Received warnings when running: `rosdep install --from-paths src --ignore-src --rosdistro=${ROS_DISTRO} -r -y` (related to *xv_11_driver, create_driver*)
- One parameter in *nav2_params.yaml* was renamed:
```
    error_code_names: # works for Jazzy, must be removed for Kilted
    #error_code_name_prefixes: # works for Kilted
```
- rosdep installed a number of likely unnecessary packages.
- *Turtle* works, navigates, and appears stable and happy.

Interoperability:
- Turtle running under Kilted successfully appeared in RViz2 on a Jazzy desktop and was controllable via its joystick.

#### Plans
- Resolve the remaining build warnings (UPD: done - [here](https://github.com/slgrobotics/xv_11_driver/commit/a92dd1c91fdbcae7ce79b05e6181f89473943884) and [here](https://github.com/slgrobotics/create_robot/commit/01d3fbadfa4f10977eb4b0846dcb0fd1611e1113)).
- Continue using Jazzy as the main environment, while keeping Kilted installed for compatibility testing and future-proofing.

--------------------

### 2025-11-04

#### Status:
- Create 1 "_Turtle_" now runs on a Raspberry Pi 4, overclocked to 2 GHz. [Documentation](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Create1) has been updated.
- *articubot_one* code has been cleaned, the _dev_ branch was merged into _main_, and both were tested - everything works.
Use [_dev_](https://github.com/slgrobotics/articubot_one/tree/dev), as it usually includes a few potentially useful tweaks.
- Enabling *composition* and *use_intra_process_comms* in Nav2 launch file seems to work fine.
- [Seggy](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Seggy) is a new reference platform (a.k.a. "guinea pig"). Plucky has been retired (and graciously donated some of his parts to Seggy).
- Seggy's BLDC *[Motor wheels](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/MakeYourOwn#bill-of-materials-bom)* are awesome; even with only 60 ticks per revolution from the Hall sensors, control is stable.
- Both of my [52Pi Power Expansion Boards](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/README-Extra.md#properly-feeding-your-raspberry-pi-5) are working well (one on Seggy and one on a spare RPi 5).
- Ubuntu [real-time](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/UbuntuRealTime.md) is running reliably — now deployed on Turtle’s RPi 4.

#### Problems and fixes
- after the October ROS2 update, the "*diff_cont/odom*" topic appears with empty *child_frame* and *frame_id* fields. Thankfully, EKF2 correctly consumes this topic and republishes a properly formatted */odometry/local*, which is now used system-wide.
- Enabling the compass (*yaw*) component in the IMU configuration for *Nav2* may or may not improve navigation. It’s tricky on Seggy — the MPU9250 needs some tuning — but the BNO055 works fine on Turtle.

#### Plans
- Teach Seggy to squeeze through doorways — requires additional tuning.
- Give Dragger some outdoor exercise; it hasn’t been tested in a while.
- Behavior Trees seem like a nice area to explore.
- Integrate the [Gesture sensor](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/FaceGesture.md) for robot control — a logical next step.
- Put OAK-D Lite on Seggy to work; its point cloud should be tested with Nav2.

</details>

_“…but it’s no use going back to yesterday, because I was a different person then.”_ - Lewis Carroll, Alice’s Adventures in Wonderland

----------------

**Back to** [Home](https://github.com/slgrobotics/articubot_one/wiki)
