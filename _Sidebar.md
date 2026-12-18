  * [[Introduction|Home]]
  * [[Notes and Status|Notes-and-Status]]
  * Machine Setup
    * [[Jazzy to Lyrical migration|Jazzy-to-Lyrical-migration]]
    * Desktop
      * [Installation](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README.md)
      * [Simulation (Gazebo)](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README.md#bringing-up-robot-simulation-in-gazebo)
      * [WIFi Benchmarking](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/WiFi_Logger_Visualizer.md)
      * [Joystick Setup](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/Joystick.md)
    * Robot's Raspberry Pi
      * [[Properly feeding your RPi-5|Properly-feeding-your-Raspberry-Pi-5]]
      * [Installation](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/README.md)
      * [Persistent USB](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/PersistentUSB.md)
      * [Time-sync using chrony](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/README-Extra.md#optional-time-sync-using-chrony)
      * [Extra Steps](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/README-Extra.md)
      * [RealTime Kernel](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/UbuntuRealTime.md)
      * [Graceful Shutdown](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/GracefulShutdown.md)
      * [Linux Service](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/LinuxService.md)
      * [NVM-SSD](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Ubuntu-RPi/NVM-SSD.md)
      * [Overclocking RPi 4](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Create1/README.md#optional-overclocking-raspberry-pi-4-to-2-ghz)
  * My Robots
    * [Seggy](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Seggy) (indoors)
    * [Dragger](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Dragger) (outdoors, GPS)
    * [Turtle (Create 1)](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Create1)
    * [Plucky (retired)](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Plucky)
  * Make Your Own Robot
    * [How To](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/MakeYourOwn)
    * [[MockBots|MockBots-Initiative]]
  * Sensors
    * IMUs
      * [[Tips and Lessons|IMUs-‐-Tips-and-Lessons]]
      * [BNO085](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO085%20IMU.md)
      * [BNO055](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO055%20IMU.md)
      * [ICM20948](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/ICM20948%20IMU.md)
      * [MPU9250](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/MPU9250.md)
    * LIDARs
      * [LD14 / STL-19P](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/LD14.md)
      * [XV11](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/XV11_LIDAR.md)
    * Cameras
      * [Native RPi Camera](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/Camera.md)
      * [RPi5 as Stereo Camera with YOLO](https://github.com/slgrobotics/ros2_inference_stereo)
      * [FPV Analog](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/Camera_FPV.md)
      * [Face & Gesture](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/FaceGesture.md)
      * [OAK-D Lite](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/OAK-D_Lite.md)
      * [HUSKYLENS 2 Plus Kit](https://github.com/slgrobotics/articubot_one/wiki/ROS2-and-AI-Experiments#querying-huskylens-2-built-in-mcp-server)
    * Other
      * [Battery State](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BatteryStateBroadcaster.md)
      * [Current Sensors](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/CurrentSensors.md)
      * [GPS](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/GPS.md)
  * Wheels and Actuators
    * [miniPRO BLDC Base](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/miniPRO)
    * [Traditional (Arduino)](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/MakeYourOwn/README.md#bill-of-materials-bom)
    * [RoboClaw](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Actuators/RoboClaw.md)
    * [[Mecanum and Omni wheels|Mecanum-and-Omni-wheels]]
    * [Other](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Actuators/README.md)
  * My ROS2 Packages and Forks
    * Robot components
      * [articubot_one](https://github.com/slgrobotics/articubot_one)
      * [diffdrive_arduino](https://github.com/slgrobotics/diffdrive_arduino)
      * [ros_arduino_bridge](https://github.com/slgrobotics/ros_arduino_bridge)
      * [Arduino Sketchbook](https://github.com/slgrobotics/Misc/tree/master/Arduino/Sketchbook)
      * [create_robot](https://github.com/slgrobotics/create_robot.git) - Roomba Driver
      * [libcreate](https://github.com/slgrobotics/libcreate) - Roombas interface
      * [outdoors_loc_nav](https://github.com/slgrobotics/outdoors_loc_nav)
      * [keepout_mask_publisher](https://github.com/slgrobotics/keepout_mask_publisher)
      * [cartographer](https://github.com/slgrobotics/cartographer)
      * [cartographer_ros](https://github.com/slgrobotics/cartographer_ros) see [README](https://github.com/slgrobotics/cartographer_ros/blob/lyrical/README_Lyrical.md)
      * [ros_battery_monitoring](https://github.com/slgrobotics/ros_battery_monitoring)
      * [slg_bt_plugins](https://github.com/slgrobotics/slg_bt_plugins) - Behavior Trees
      * [rviz_satellite](https://github.com/slgrobotics/rviz_satellite) - Aerial map fixes
      * [dock_detector](https://github.com/slgrobotics/dock_detector) LiDAR Docking
      * [dock_detector_interfaces](https://github.com/slgrobotics/dock_detector_interfaces)
      * [dock_detector_nav2](https://github.com/slgrobotics/dock_detector_nav2)
      * [turtlebot3-autonomous-patrol](https://github.com/slgrobotics/turtlebot3-autonomous-patrol)
      * [frontier_exploration_ros2](https://github.com/slgrobotics/frontier_exploration_ros2)
    * Sensors
      * [ldlidar_sl_ros2](https://github.com/slgrobotics/ldlidar_sl_ros2)
      * [xv_11_driver](https://github.com/slgrobotics/xv_11_driver)
      * [depthai-ros](https://github.com/slgrobotics/depthai-ros) - OAK-D
      * [depthai_rospi](https://github.com/slgrobotics/depthai_rospi)
      * [huskylens2_ros2](https://github.com/slgrobotics/huskylens2_ros2)
      * [camera_publisher](https://github.com/slgrobotics/camera_publisher)
      * [face_gesture_sensor](https://github.com/slgrobotics/face_gesture_sensor)
      * [ros2_inference_stereo](https://github.com/slgrobotics/ros2_inference_stereo)
      * [scan_to_range](https://github.com/slgrobotics/scan_to_range)
      * [bno08x_ros2_driver](https://github.com/slgrobotics/bno08x_ros2_driver)
      * [bno055](https://github.com/slgrobotics/bno055)
      * [ros2_icm20948](https://github.com/slgrobotics/ros2_icm20948)
      * [mpu9250](https://github.com/slgrobotics/mpu9250)
    * AI
      * [image_to_3d](https://github.com/slgrobotics/image_to_3d)
    * Other
      * [wifi_logger_visualizer](https://github.com/slgrobotics/wifi_logger_visualizer)
      * [map_orientation_saver](https://github.com/slgrobotics/map_orientation_saver)
  * Lawnmowers (under PX4 Autopilot)
    * [Crazed Rhino (retired)](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Lawnmower/CrazedRhino.md)
    * [GrassRoamer](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Lawnmower/README.md)
    * [Path Planner](https://github.com/slgrobotics/path_planner/blob/main/README.md)
  * Useful ROS2 packages
    * [robot_operator_webpage](https://github.com/wimblerobotics/robot_operator_webpage)
  * AI and Docker
    * [[ROS2/Nav2 and AI|ROS2-and-AI-integration]] - MCP Server
    * [[ROS2/MCP and AI Experiments|ROS2-and-AI-Experiments]]
    * [[Trying Depth Anything V2|Depth-Anything-V2]]
    * [[Docker on a Desktop|Docker-on-a-Desktop]]
    * [[Ollama-in-Docker - isolated|Ollama-in-Docker-‐-isolated]]
    * [[Ollama on Jetson Nano|Ollama-on-Jetson-Nano]]
    * [["jetson inference" on Jetson Nano|jetson‐inference-container]]
    * [Experiments with Jetson Nano B01](https://github.com/slgrobotics/jetson_nano_b01)
    * [ROS2: image inference on Nano](https://github.com/slgrobotics/ros2_jetson_nano_inference)
  * Random Notes
    * [[Conversations with Overlords|Conversations-with-Overlords]]
    * [[The AI / Embodiments Interface|The-AI---Embodiments-Interface]]
    * [Behavior Trees in Nav2](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README-BT.md)
    * [[Behavior Tree for Gesture and Face Detection Sensor|Behavior-Tree-for-Gesture-and-Face-Detection-Sensor]]
    * [[Docking with LiDAR in ROS2|Docking-in-ROS2]]
    * [Husarnet Global VPN](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README-Husarnet.md)
    * [[Visual SLAM with RTAB Map|Visual-SLAM-with-RTAB‐Map]]
    * [Autonomous Patrol](https://github.com/slgrobotics/articubot_one/blob/lyrical/README_patrol.md)
