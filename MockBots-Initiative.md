## MockBots Initiative

**Contents:**

- [MockBots and the articubot_one Codebase](#mockbots-and-the-articubot_one-codebase)
- [Why bother?](#why-bother)
- [How to start - Lyrical challenge](#how-to-start---lyrical-challenge)
  - [Prerequisites](#prerequisites)
  - [The Workstation](#the-workstation)
  - [The robot's Pi](#the-robots-pi)
  - [Set up your robot](#set-up-your-robot)
- [Next steps - save your changes](#next-steps---save-your-changes)

-------------

The MockBots project was initiated by members of the HomeBrew Robotics [club](https://www.hbrobotics.org/)
to create instructions for building a better, modern version of the TurtleBot.
These *MockBots* can be built using various vacuum cleaner bases, such as iRobot Create, Roomba, or Neato, and can integrate different sensors.

The builders' experiences are detailed in a book available on [Amazon](https://www.amazon.com/MockBOT-Over-shoulder-instructions-personal/dp/B0GK1TS39N).

## MockBots and the *articubot_one* Codebase

While the book introduces ROS2 and walks you through the initial robot setup, builders must still do considerable extra work to make their code manageable.
This is where using an established codebase with an organized collection of *config*, *launch* and *description* files becomes valuable.

The *articubot_one* repository already features *Turtle* — a robot layout very similar to the MockBots design.

*Turtle*’s features include:
- An iRobot *Create 1* base driven by the ROS 2 *Autonomous Labs* driver
- Customizable *description* files
- A comprehensive collection of *configuration* files (URDF, Nav2, etc.)
- Structured *launch* files easily adaptable to different sensors and localizers (AMCL, SLAM Toolbox, etc.)
- Support for both Gazebo simulation and physical hardware deployment
- Support for ROS2 *Jazzy* and *Kilted* releases, and *Lyrical* as soon as its Nav2 and other packages are released.

## Why bother?

While running "raw" *TurtleBot 4* code on your hardware can be exciting initially, you may quickly find yourself overwhelmed by editing files directly in the `/opt` directory and losing track of your changes.

Furthermore, the standard *TurtleBot 4* code functions primarily as a sample and does not fully align with modern ROS 2 patterns and practices.
Transitioning to `ros2_control` provides a much more robust foundation for your project.

Having a fully functional simulation of your robot in Gazebo simplifies debugging and saves development time.

Turtle and especially Seggy feature custom Behavior Trees — a powerful tool you may want to explore further.

## How to start - Lyrical challenge

Here is a quick, no-nonsense guide to get your Roomba-based MockBot up to speed.

### Prerequisites
- you have a Roomba-based robot with a LIDAR and an IMU
- it is driven by a Raspberry Pi 4 or 5
- your Workstation can run Ubuntu 26.04.1 and ROS2 Lyrical Luth (dual boot maybe?)
- you want to find yourself running a Nav2-capable robot with the latest ROS2 LTS

You have to run Ubuntu 26.04.1 on both your workstation and your robot's Pi.

### The Workstation

We want to rush to the point where we have a simulated Turtle running - and prepare to run properly configured RViz to monitor your real robot.

Here are the steps:
- clone and build the *"bare sim & RViz minimum"* 
- configure your joystick (preferably, a Microsoft Xbox 360 Wireless Controller or Logitech G F710 Wireless Gamepad, but any joystick can be configured)
- try the Gazebo simulation to make sure everything works on this side.

#### ROS2 Lyrical installation

- the Workstation, obviously, needs a Desktop version; I prefer the Server version for the Pi
- if your current Ubuntu 24.04 workstation has plenty of disk space, you can:
  - use `gparted` to shrink an existing partition and allocate a new one for the 26.04 OS
  - install Ubuntu 26 on the new partition from a flash drive - see https://ubuntu.com/download/desktop
- or, take the red pill and just '[do-release-upgrade](https://github.com/slgrobotics/articubot_one/wiki/Jazzy-to-Lyrical-migration#upgrading-ubuntu-2404-to-26041)' on your current 24.04 system.
- install ROS2 Lyrical - instructions [here](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html). Obviously, the Desktop version.

#### Running Turtle sim

Let's run Turtle sim on the workstation as a readiness test of the environment.

Initialize *rosdep* once if you haven't done it before:
```bash
sudo rosdep init
```
Ensure QT6 is installed - `rviz_attitude_plugin` needs it:
```
sudo apt-get install -y qt6-base-dev
```

Create a workspace directory and clone the repositories needed for Turtle SIM to work:
```bash
mkdir -p ~/robot_ws/src
cd ~/robot_ws/src

git clone https://github.com/slgrobotics/articubot_one.git -b lyrical
git clone https://github.com/slgrobotics/outdoors_loc_nav.git -b lyrical
git clone https://github.com/slgrobotics/ros_battery_monitoring.git -b lyrical
git clone https://github.com/slgrobotics/map_orientation_saver.git
git clone https://github.com/slgrobotics/scan_to_range.git
git clone https://github.com/slgrobotics/slg_bt_plugins.git
git clone https://github.com/slgrobotics/rviz_attitude_plugin.git
```

Install dependencies and try building:
```
cd ~/robot_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build
```

Create a shell script `~/robot_ws/sim.sh` to run the sim:
```bash
echo '#!/bin/bash
colcon build
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one turtle_sim.launch.py' > ~/robot_ws/sim.sh; chmod +x ~/robot_ws/sim.sh
```

Create a shell script `~/robot_ws/rviz.sh` to run RViz for the real robot:
```bash
echo '#!/bin/bash
colcon build
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_rviz.launch.py use_sim_time:=false  # also runs joystick node' > ~/robot_ws/rviz.sh; chmod +x ~/robot_ws/rviz.sh
```

If the build was successful, run the sim:
```bash
cd ~/robot_ws
./sim.sh
```

The file that launches and configures the joystick is [launch/joystick.launch.py](https://github.com/slgrobotics/articubot_one/blob/lyrical/launch/joystick.launch.py).

If your joystick / gamepad needs configuring, follow [this guide](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/Joystick.md).

### The robot's Pi

- have a 16 or 32 GB SD card ready (my Turtle has a 32 GB card that is 40% full, so 16 GB is adequate).
- hook your Pi up to a monitor, keyboard, Ethernet and a power supply - not a battery.
- use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) (`sudo snap install rpi-imager`)
  - choose the device - Raspberry Pi 4 or 5
  - choose *"Other general purpose OS" -> Ubuntu -> Ubuntu Server 26.04.1 (64-bit)* **NOT** 26.**10**!
  - the Imager lets you customize the OS - fill out the form, set the name and WiFi credentials. User "ros" sounds right.

After booting for the first time:
- the Pi boots with LAN disabled and WiFi down. You need your monitor and keyboard.
- set up the LAN (see below), reboot, wait.
  - if all goes right, you will be able to ping around and the `unattended upgrade` will do its job.
  - use `ps -ef | grep apt` to monitor it
  - when it finishes, do `sudo apt install avahi-daemon` to be recognized by name on the LAN ("turtle.local" in my case)
  - reboot. You should be able to `ssh` into the Pi.
- with SSH working, it is a good time to set/check bells and whistles - chrony, WiFi, overclocking (Pi4), etc.
- install ROS2 Lyrical - instructions here. Match your OS - Desktop or Base version.
- verify that your `/dev/ttyUSB*` and `i2detect -y 1` show your base, LIDAR and IMU

**Tip:** this is what you put in `/etc/netplan/50-cloud-init.yaml` from the console to enable `eth0`:
```
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}

network:
  version: 2
  ethernets:
    eth0:
      dhcp6: false
      dhcp4: true
      optional: true
      routes:
        - to: default
          via: <your router IP>
      nameservers:
        addresses:
          - <your router IP>
```
Leave the `wifis:` section untouched. Use `sudo netplan try` and see if the Pi can be pinged from the workstation.

### Set up your robot

Now that you have your Workstation and Pi on ROS2 Lyrical, let's set up your robot.
This is not much different from the workstation's setup. You just need to choose your robot's sensors.

You may need to install Nav2 packages, if they are missing:
```
sudo apt update
sudo apt install ros-lyrical-navigation2 ros-lyrical-nav2-bringup
```

Initialize *rosdep* once if you haven't done it before:
```bash
sudo rosdep init
```

Create a workspace directory and clone the repositories needed for your robot to work.
Consult my notes [here](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Sensors) for sensors.
```bash
mkdir -p ~/robot_ws/src
cd ~/robot_ws/src

# Robot code - config, description, launch files:
git clone https://github.com/slgrobotics/articubot_one.git -b lyrical
git clone https://github.com/slgrobotics/map_orientation_saver.git

# Roomba USB-to-serial driver components:
git clone https://github.com/slgrobotics/create_robot.git -b lyrical
git clone https://github.com/slgrobotics/libcreate.git -b lyrical

# Sensors - uncomment what you actually have on the robot:
#git clone https://github.com/slgrobotics/ldlidar_sl_ros2.git
#git clone https://github.com/slgrobotics/xv_11_driver.git -b lyrical
#git clone https://github.com/slgrobotics/depthai_rospi.git -b lyrical # OAK-D for Raspberry Pi
#git clone https://github.com/slgrobotics/huskylens2_ros2.git
#git clone https://github.com/slgrobotics/camera_publisher.git    # Arducam or FPV-USB receiver
#git clone https://github.com/slgrobotics/face_gesture_sensor.git
#git clone https://github.com/slgrobotics/bno08x_ros2_driver.git  # best IMU choice
#git clone https://github.com/slgrobotics/bno055.git
#git clone https://github.com/slgrobotics/mpu9250.git
#git clone https://github.com/slgrobotics/ros2_icm20948.git
```

Next, explore the *Turtle*'s `config`, `launch`, and `description` files under `~/robot_ws/src/articubot_one/robots/turtle`.

You probably will have to modify the `launch/turtle.sensors.launch.py` to ensure that it launches the correct sensors that you actually have on your robot. If in doubt, look at the similar files for *Seggy* and *Dragger* - copy and paste relevant sensor segments from there.

Install dependencies and try building:
```
cd ~/robot_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build
```

Create `~/launch/bootup_launch.sh`:
```bash
mkdir ~/launch
echo '#!/bin/bash
#!/bin/bash
source /opt/ros/lyrical/setup.bash
cd /home/ros/robot_ws
colcon build
cd /home/ros/launch
source /home/ros/robot_ws/install/setup.bash
ros2 launch articubot_one turtle.launch.py
' > ~/launch/bootup_launch.sh
```

If the build was successful, run your robot:
```bash
cd ~/launch
./bootup_launch.sh
```

On the workstation, run RViz2 and the joystick node:
```bash
cd ~/robot_ws
./rviz.sh
```

You should be able to control the robot with the joystick and set goals for Nav2.


## Next steps - save your changes

Once your robot works all right, save the files that you customized.

Fork the *[articubot_one](https://github.com/slgrobotics/articubot_one/tree/lyrical)* repository using the *lyrical* branch and implement your changes:
* Copy the `/robots/turtle` [directory](https://github.com/slgrobotics/articubot_one/tree/lyrical/robots/turtle) and rename it (for example, `/robots/my_mockbot_one`).
* Modify the `config`, `launch`, and `description` files in your new directory to match your MockBot's specific hardware.
* Launch your custom robot in Gazebo to ensure it can be driven by a joystick and can navigate the Test world.
* Adapt the launch files to your physical hardware (sensors, etc.) and execute the code on your robot's Raspberry Pi.

**Tip:** consult this [guide](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/MakeYourOwn) for more info.

When you are satisfied with your modifications, submit a Pull Request to the *articubot_one* repository. It will be merged following a friendly review.


