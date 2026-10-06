## Jazzy to Lyrical migration

### Upgrading Ubuntu 24.04 to 26.04.1

Here are commands to perform in-place upgrade:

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

**5. Final checks and running the upgrade:**
```
lsb_release -a
df -k
sudo do-release-upgrade
```

**6. Make sure your machine appears on the LAN by name:**
```
sudo apt install avahi-daemon
```

**7. Follow this guide to install ROS2 Lyrical:**

- https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html


**8. In your project directories run Rosdep:**
```
cd ~/robot_ws
rm -rf install/ build/ log/
rosdep install --from-paths src --ignore-src --rosdistro=${ROS_DISTRO} -r -y
```

**9. Now you can build your packages:**
```
colcon build
```


---------------------------------

Back to the [Top](jazzy-to-lyrical-migration)
