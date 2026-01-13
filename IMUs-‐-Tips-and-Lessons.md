**Back to** [Home](https://github.com/slgrobotics/articubot_one/wiki)

## IMU, AHRS, and their role in ROS 2

An IMU (Inertial Measurement Unit) is a sensor that provides data about a robot’s orientation, angular velocity, and linear acceleration—acting like the robot’s inner ear for balance and motion tracking. The three axes of the accelerometer and the three axes of the gyroscope together provide six measured values (six degrees of freedom, or 6DOF). This data is fused into a relatively stable orientation representation, typically expressed as a quaternion or as Euler angles (*roll, pitch, yaw*).

In ROS 2, an *IMU driver node* typically publishes data using the sensor_*msgs/Imu* message type on topics such as `/imu/data_raw` or `/imu/data`.

Many IMUs also include a built-in magnetometer - these are commonly referred to as 9DOF IMUs. A stable Earth magnetic field vector allows the orientation estimate to be further stabilized by providing heading (North) information, which helps correct gyro drift and long-term precession.

A 9DOF IMU paired with a good sensor-fusion algorithm becomes an AHRS (Attitude and Heading Reference System). An AHRS provides continuous, drift-free estimates of a robot’s 3D orientation: roll, pitch, and yaw (heading), expressed in a reference frame such as ENU.

The data published by a ROS 2 *IMU driver node* is essential for sensor fusion with other sources (such as wheel encoders) to improve localization and state estimation. An EKF (Extended Kalman Filter) node is commonly used to perform this fusion.

Below are some “Lessons Learned” while troubleshooting and debugging various ROS 2 IMU drivers.

To see setup instructions, follow the links:
- [BNO085](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO085%20IMU.md)
- [BNO055](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO055%20IMU.md)
- [ICM20948](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/ICM20948%20IMU.md)
- [MPU9250](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/MPU9250.md)

## IMUs with and without DMP

Some modern IMUs come with Digital Motion Processor.

"Raw" IMUs without DMP

- Output raw sensor data only: accelerometer, gyroscope (and sometimes magnetometer).
- Sensor fusion (Madgwick, Mahony, EKF, etc.) runs on the host CPU.
- More flexible and transparent: you control filtering, frames, covariances, and ROS 2 conventions.
- Requires more CPU and careful tuning, but ideal for robotics and research.

IMUs with DMP

- Include an on-chip processor that performs sensor fusion internally.
- Can *output orientation* (quaternion / RPY) directly, often at low power.
- Less CPU load on the host, simpler integration.
- Limited configurability, sometimes opaque behavior, and may not follow ROS frame conventions exactly.

In short:
DMP IMUs are convenient and low-power, while non-DMP IMUs are more flexible and better suited for custom ROS 2 pipelines and precise control.

For practical reasons some ROS2 drivers do not use available DMP, or can be configured by a parameter not to use it. A ROS2 driver node developer has a choice:
1. Read device registers, convert data to SI units, rotate to ENU reference frame and output as `/imu/data_raw` and `/imu/mag` topics
2. Do all the above, and call a fusing algorithm (usually Madgwick filter) to derive orientation. Output as `/imu/data` topic.

In the first case you have to run additional node (usually Madgwick filter from `imu_tools` package) to derive orientation.

## Measurement Units and Frame Conventions

In ROS 2, IMU data is standardized through the [sensor_msgs/msg/Imu](https://docs.ros2.org/foxy/api/sensor_msgs/msg/Imu.html) message type.

The conventions are set in [REP 103](https://www.ros.org/reps/rep-0103.html):
- Linear Acceleration: Measured in *meters per second squared* m/s^2.
- Angular Velocity: Measured in *radians per second* rad/s.
- Orientation: Represented as a *Quaternion (x,y,z,w)*. This is a unitless representation.
- Magnetic Field must be in *tesla* (T). Caution: some drivers report *microTesla*.

**Tips:**
- to find Earth magnetic field strength in your area use [this link](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml?#igrfwmm)
- to convert Quaternion to Euler (roll, pitch, yaw) use [this calculator](https://www.andre-gaschler.com/rotationconverter/)

Important Conventions Coordinate System:
- ROS 2 uses a Right-Handed System. For IMUs, the standard is usually X-forward, Y-left, and Z-up.
- Map reference frame is ENU (+X=East, +Y=North, +Z=Up)
- RViz normally shows frames in X=Red, Y=Green, Z=Blue)

Covariance: The message includes *covariance* arrays for each data type, which are measured in the square of the base units (e.g., (m/s^2)^2 for acceleration). A "-1" in the array means "*covariance (precision) unknown*". Small numbers (e.g. 0.1) means good precision. All zeroes are usually a bad sign.

Gravity: By convention, an IMU at rest on a flat surface should report a positive acceleration of approximately +9.81 m/s^2 on the Z-axis.



**This is work in progress, to be continued soon**

----------------

**Back to** [Home](https://github.com/slgrobotics/articubot_one/wiki)
