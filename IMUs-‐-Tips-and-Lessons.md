**Back to** [Home](https://github.com/slgrobotics/articubot_one/wiki)

## IMU, AHRS, and their role in ROS 2

An IMU (Inertial Measurement Unit) is a sensor that provides data about a robot’s orientation, angular velocity, and linear acceleration—acting like the robot’s inner ear for balance and motion tracking. The three axes of the accelerometer and the three axes of the gyroscope together provide six measured values (six degrees of freedom, or 6DOF). This data is fused into a relatively stable orientation representation, typically expressed as a quaternion or as Euler angles (*roll, pitch, yaw*).

In ROS 2, an *IMU driver node* typically publishes data using the sensor_*msgs/Imu* message type on topics such as `/imu/data_raw` or `/imu/data`.

Many IMUs also include a built-in magnetometer - these are commonly referred to as 9DOF IMUs. A stable Earth magnetic field vector allows the orientation estimate to be further stabilized by providing heading (North) information, which helps correct gyro drift and long-term precession.

A 9DOF IMU paired with a good sensor-fusion algorithm becomes an AHRS (Attitude and Heading Reference System). An AHRS provides continuous, drift-free estimates of a robot’s 3D orientation: roll, pitch, and yaw (heading), expressed in a reference frame such as ENU.

The data published by a ROS 2 *IMU driver node* is essential for sensor fusion with other sources (such as wheel encoders) to improve localization and state estimation. An EKF (Extended Kalman Filter) node is commonly used to perform this fusion.

Below are some “Lessons Learned” while troubleshooting and debugging various ROS 2 IMU drivers:
- [BNO085](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO085%20IMU.md)
- [BNO055](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/BNO055%20IMU.md)
- [ICM20948](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/ICM20948%20IMU.md)
- [MPU9250](https://github.com/slgrobotics/robots_bringup/blob/main/Docs/Sensors/MPU9250.md)

## IMUs with and without DMP

Some modern IMUs come with Digital Motion Processor.

**This is work in progress, to be continued soon**

----------------

**Back to** [Home](https://github.com/slgrobotics/articubot_one/wiki)
