## MockBots Initiative

**Contents:**

- [MockBots and the articubot_one Codebase](#mockbots-and-the-articubot_one-codebase)
- [Why bother?](#why-bother)
- [How to start - Lyrical challenge](#how-to-start---lyrical-challenge)
  - [Prerequisites](#prerequisites)
  - [ROS2 Lyrical installation](#ros2-lyrical-installation)
  - [Set up the robot](#set-up-the-robot)

-------------

The MockBots project was initiated by members of the HomeBrew Robotics [club](https://www.hbrobotics.org/)
to create instructions for building a better, modern version of the TurtleBot.
These *MockBots* can be built using various vacuum cleaner bases, such as iRobot Create, Roomba, or Neato, and can integrate different sensors.

The builders' experiences are detailed in a book available on [Amazon](https://www.amazon.com/MockBOT-Over-shoulder-instructions-personal/dp/B0GK1TS39N).

## MockBots and the *articubot_one* Codebase

While the book introduces ROS2 and walks you through the initial robot setup, builders must still do considerable extra work to make their code manageable.
This is where using an established codebase with an organized collection of *config*, *launch* and *description* files becomes valuable.

The *articubot_one* repository already features *Turtle* — a robot layout very similar to the MockBots design.

*Turtle* features include:
- An iRobot *Create 1* base driven by the ROS 2 *Autonomous Labs* driver
- Customizable *description* files
- A comprehensive collection of *configuration* files (URDF, Nav2 etc.)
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

Here is a quick no-nonsense guide to get your Roomba-based MockBot up to speed.

### Prerequisites
- you have a Roomba-based robot with a LIDAR and an IMU
- it is driven by a Raspberry Pi 4 or 5
- your Workstation can run Ubuntu 26.04.1 and ROS2 Lyrical Luth (dual boot maybe?)
- you want to find yourself running a Nav2-capable robot with the latest ROS2 LTS

It takes less than a day.

### ROS2 Lyrical installation

You have to run Ubuntu 26.04.1 on both your workstation and your robot's Pi.

#### The Workstation

- the Workstation, obviously, has a Desktop version; I prefer the Server version for the Pi
- if your current Ubuntu 24.04 workstation has plenty of disk space, you can:
  - use `gparted` to shrink an existing partition and allocate a new one for the 26.04 OS
  - install Ubuntu 26 on the new partition from a flash drive
- or, take the red pill and just `do-release-upgrade` on your current 24.04 system.
- install ROS2 Lyrical - instructions here. Obviously, the Desktop version.

Initialize *rosdep* once if you haven't done it before:
```bash
sudo rosdep init
```

Create workspace directory and clone the repositories needed for Turtle SIM to work: 
```bash
rosdep update
mkdir -p ~/robot_ws/src
cd ~/robot_ws/src

git clone https://github.com/slgrobotics/articubot_one.git -b lyrical
git clone https://github.com/slgrobotics/outdoors_loc_nav.git -b lyrical
git clone https://github.com/slgrobotics/ros_battery_monitoring.git -b lyrical
git clone https://github.com/slgrobotics/map_orientation_saver.git
git clone https://github.com/slgrobotics/scan_to_range.git
git clone https://github.com/slgrobotics/slg_bt_plugins.git
```

Create a shell script `~/robot_ws/sim.sh` to run the sim:
```bash
#!/bin/bash
colcon build
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one turtle_sim.launch.py
```

Create a shell script `~/robot_ws/rviz.sh` to run the RViz for real robot:
```bash
#!/bin/bash
colcon build
source ~/robot_ws/install/setup.bash
ros2 launch articubot_one launch_rviz.launch.py use_sim_time:=false  # also runs joystick node
```

Make them executable:
```bash
chmod +x sim.sh
chmod +x rviz.sh
```

Try the build, if successful - run the sim:
```bash
cd ~/robot_ws/src
./sim.sh
```

#### The robot's Pi
- have a 16 or 32 GB SD Card ready.
- hook your Pi up to a monitor, keyboard, Ethernet and a power supply - not a battery.
- use Raspberry Pi Imager
  - choose the device - Raspberry Pi 4 or 5
  - choose "Other general purpose OS" -> Ubuntu -> Ubuntu Server 26.04.1 (64-bit) **NOT** 26.10!
  - the imager lets you customize the OS - fill out the form, set the name and WiFi credentials. User "ros" sounds right.

After booting for the first time:
- the Pi boots with LAN disabled and WiFi down. You need your monitor and keyboard.
- set up the LAN, reboot, wait.
  - if all goes right you will be able to ping around and the `unattended upgrade` will do its job.
  - use `ps -ef | grep apt` to monitor it
  - when it finishes, do `sudo apt install avahi-daemon` to be recognized by name on the LAN ("turtle.local" in my case)
  - reboot. You should be able to `ssh` into the Pi.
- with SSH working, it is a good time to set/check bells and whistles - chrony, WiFi, overclocking (Pi4) etc.
- install ROS2 Lyrical - instructions here. Match your OS - Desktop or Base version.
- verify that your `/dev/ttyUSB*` and `i2detect -y 1` show your base, LIDAR and IMU

### Set up the robot

Now that you have your Workstation and Pi on ROS2 Lyrical, let's set up the sim and the robot.

#### The Workstation

We want to rush to the point where we have a simulated Turtle running - and prepare to run properly configured RViz to monitor your real robot.

Here are the steps:
- clone and compile the *"bare sim & RViz minimum"*
- configure your joystick (preferably, a Microsoft Xbox 360 Wireless Controller or Logitech G F710 Wireless Gamepad, but any Joystick can be configured) 

#### The robot's Pi

This is not much different from the workstation's setup. You just need to choose your sensors.


First, clone the repository (the `dev` branch is preferred) and follow the setup [instructions](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README.md#build-articubot_one-robot-codebase).

Verify that you can run the *Turtle* in the Gazebo simulation, drive it using a [joystick](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/Joystick.md),
and navigate through the *Test* or *Warehouse* worlds.

Next, explore the *Turtle*'s `config`, `launch`, and `description` files to understand their structure and how they relate to the root configuration files.

Once you are ready to customize the project, fork the repository and implement your changes:
* Copy the `/robots/turtle` [directory](https://github.com/slgrobotics/articubot_one/tree/dev/robots/turtle) and rename it (for example, `/robots/my_mockbot_one`).
* Modify the `config`, `launch`, and `description` files in your new directory to match your MockBot's specific hardware (*Tip:* look for sensors used in Seggy and other robots).
* Launch your custom robot in Gazebo to ensure it can be driven by a joystick and can navigate the Test world.
* Adapt the launch files to your physical hardware (sensors, etc.) and execute the code on your robot's Raspberry Pi.

**Tip:** consult this [guide](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/MakeYourOwn) for more info.

When you are satisfied with your modifications, submit a Pull Request to the *articubot_one* repository. It will be merged following a friendly review.

TBD

