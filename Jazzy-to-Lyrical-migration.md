> - This is **not** a quick and painless process. You've been warned! ;-)
> - To set up a machine from scratch, see [this guide](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README.md).
> - Instructions apply to a Workstation or Raspberry Pi
> - When upgrading a *headless* Raspberry Pi, connect a keyboard and monitor.
> A mouse is also needed if you're running the Desktop version of Ubuntu.
> - An Ethernet connection is highly recommended. The Raspberry Pi's built-in Wi-Fi isn't your best option during an upgrade.

---------------------------------

Contents:
- [Upgrading Ubuntu 24.04 to 26.04.1](#upgrading-ubuntu-2404-to-26041)
- [Setting up ROS 2 Lyrical Luth](#setting-up-ros-2-lyrical)
- [Tips & Gotchas](#tips--gotchas)
- [ROS Lyrical Breaking Changes](#ros-lyrical-breaking-changes)

---------------------------------

## Upgrading Ubuntu 24.04 to 26.04.1

Here are commands to perform **in-place** upgrade:

**1. Clean up ROS (Jazzy, Kilted...):**
```
sudo apt update &&  sudo apt upgrade
sudo apt purge "^ros-jazzy-.*" -y
```

**2. Clean up build tools:**
```
sudo apt remove python3-colcon* python3-catkin*
sudo apt autoremove --purge -y
```

**3. Remove ROS sources used by `apt`:**
```
cd /etc/apt/sources.list.d
sudo rm ros2.list 
sudo apt update && sudo apt upgrade
```

**4. Clean up your `.bashrc`:**
```
cd
vi .bashrc
```

**5. Final checks:**
```
lsb_release -a
df -k
```

**6. Run the upgrade:**
> Use Console, not "headless" ssh login!
```
sudo do-release-upgrade
```
- It will take a while
- There will be a couple of splash screens waiting for your input (just press Enter)
- Keeping your current configuration files is generally safe

**After the upgrade**

You may want to clean your machine:
```
sudo apt autoremove
```
In the process the over-zealous *apt* might wipe out your *avahi-daemon*

Restore it, make sure your machine appears on the LAN by name:
```
sudo apt install avahi-daemon
```
See [Tips & Gotchas](#tips--gotchas) below.

> You can now use "headless" ssh login

## Setting up ROS 2 Lyrical

> - **Lyrical** means poetic, musical, or expressing emotion in a beautiful way.
> - **Luth** is a French word for lute, a stringed musical instrument resembling a small guitar.
> 
> Together, *Lyrical Luth* evokes the idea of a musical, poetic lute. Tell me about it... ;-)

**1. Follow this guide to install ROS2 Lyrical Luth:**

- https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html
  - Consider using plain default DDS at least at the beginning, it works fine.
  - Don't expect to see your "Lyrical" topics from a "Jazzy" workstation. They are not compatible.

**2. In your project directories run Rosdep:**
```
cd ~/robot_ws
rm -rf install/ build/ log/
source /opt/ros/$ROS_DISTRO/setup.bash
#sudo rosdep init    - do it only once
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```
This might take a while, as all dependencies are pulled.

> **Tip:** you can always check which dependencies are not met:
> ```
> cd ~/robot_ws
> rosdep check --from-paths src --ignore-src --rosdistro lyrical
> ```

If using GPS, install generic driver package:
```
sudo apt install ros-${ROS_DISTRO}-nmea-navsat-driver
```

**3. Now you can build your packages:**
```
colcon build
```

## Tips & Gotchas

### The "apt" magic:

Use `sudo apt clean` and `sudo apt update` if in doubt about your current cache state.

- `sudo apt clean` clears out the local repository cache of downloaded package files (*.deb* files stored in `/var/cache/apt/archives/`). It forces apt to fetch fresh packages from the remote mirror on your next install or upgrade, which is great for clearing corrupted downloads or freeing up disk space.
- `sudo apt update` re-downloads the package index files from your configured repositories, giving apt a fresh list of available packages and dependencies.
- Reset package indexes completely:
  - `sudo rm -rf /var/lib/apt/lists/* && sudo apt clean && sudo apt update` - clears corrupted index files if apt update throws hash sum mismatch or sync errors.

### An unlikely *"kernel reverts to 6.8"* problem

Check your kernel after reboots, it should *always* be 7.0.*:
```
ros@seggy:~$ uname -a
Linux seggy 7.0.0-1020-raspi #20-Ubuntu SMP PREEMPT_DYNAMIC Fri Sep 11 16:02:28 UTC 2026 aarch64 GNU/Linux
```
If you start seeing "Linux seggy 6.8.0-1065-raspi..." - here is a brute force fix:
```
sudo apt install --reinstall \
    linux-image-7.0.0-1020-raspi \
    linux-raspi \
    piboot-try
```
- **Problem:** After upgrading a Raspberry Pi 5 (*Seggy*) to Ubuntu 26.04.1, it kept booting the old Linux 6.8 kernel instead of the installed Linux 7.0. The `piboot-try` A/B boot mechanism repeatedly marked the new kernel as bad and reverted to 6.8.
- **Fix:** Reinstalling the kernel and boot-management packages resolved the issue. This likely regenerated the boot assets and reset the kernel upgrade process, allowing Linux 7.0 to boot successfully.

### RViz blinking fix:
```
export QT_ENABLE_HIGHDPI_SCALING=0
```
### Fixing RQT:
```
export QT_QPA_PLATFORM=xcb
```

## ROS Lyrical Breaking Changes

Here are some code changes that you need to apply to your packages. 

Nav2 *Kilted to Lyrical* migration info: https://docs.nav2.org/rolling/configuration_and_development/migration_guides/kilted/Kilted/

#### CMakefile changes:

Lyrical `ament_cmake` changed.
In Jazzy, `ament_target_dependencies()` was supplied by `ament_cmake` and commonly used like this:
```
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)

add_executable(bno08x_driver src/bno08x_driver.cpp)

ament_target_dependencies(bno08x_driver
  rclcpp
  sensor_msgs
)
```

In Lyrical, the `ament_target_dependencies` legacy macro has been removed from the normal `ament_cmake` interface.

Preferred Lyrical fix: replace
```
ament_target_dependencies(bno08x_driver
  rclcpp
  sensor_msgs
  geometry_msgs
)
```
with modern CMake target linking:
```
target_link_libraries(bno08x_driver PRIVATE
  rclcpp::rclcpp
  ${sensor_msgs_TARGETS}
  ${geometry_msgs_TARGETS}
)
```

The exact target names depend on your dependencies. For ROS interface packages, Lyrical commonly exports `${package_TARGETS}`, whereas libraries such as `rclcpp` provide proper namespaced targets such as `rclcpp::rclcpp`.

#### New Nav2 Follower *motion_model* plugin:

The `robots/seggy/config/nav2_params.yaml`, for example, specifies a new plugin:

```
      motion_model: "DiffDrive"
      # Lyrical loads motion models as plugins under the selected namespace.
      DiffDrive:
        plugin: "mppi::DiffDriveMotionModel"
```

#### The `rviz_attitude_plugin`

The [rviz_attitude_plugin](https://github.com/amgaber95/rviz_attitude_plugin/pull/3) doesn't come in binaries, it needs minor tweaks, so I created a fork:
```
cd ~/robot_ws/src
git clone https://github.com/slgrobotics/rviz_attitude_plugin.git

# Lyrical only: for rviz_attitude_plugin:
sudo apt-get install -y qt6-base-dev
```
<img alt="Attitude plugin" src="https://github.com/user-attachments/assets/7dcba0bc-e391-46ba-b64e-804cb69323c0" />

#### DepthAI 2.x / 3.x incompatibility

OAK-D cameras support is installed by:
```
sudo apt install ros-${ROS_DISTRO}-depthai-ros
    Installing:                     
      ros-lyrical-depthai-ros
    Installing dependencies:
      ros-lyrical-depthai-examples  ros-lyrical-depthai-filters
```

The old *Jazzy* DepthAI 2.x version is now replaced by:
- DepthAI [version: 3.10.0](https://docs.luxonis.com/software-v3/depthai/)
- DepthAI CMake directory: /opt/ros/lyrical/lib/aarch64-linux-gnu/cmake/depthai
- `depthai_bridge`: 3.4.0

This issue is under investigation.

---------------------------------

Back to the [Top](jazzy-to-lyrical-migration)
