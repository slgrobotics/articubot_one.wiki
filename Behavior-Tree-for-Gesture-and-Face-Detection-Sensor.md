**Back to** [Wiki](https://github.com/slgrobotics/articubot_one/wiki)

## Behavior Tree for Gesture and Face Detection Sensor

**Contents:**

- [Example Behavior Tree](#example-behavior-tree)
- [Here are some ChatGPT.com thoughts about this example tree.](#here-are-some-chatgptcom-thoughts-about-this-example-tree)
- [Useful Links](#useful-links)

-------------

To connect the sensor [driver](https://github.com/slgrobotics/face_gesture_sensor) to ROS2/Nav2 *Behavior Trees* (BTs), the system uses two components:

- a [perception_adapter](https://github.com/slgrobotics/face_gesture_sensor/blob/main/face_gesture_sensor/perception_adapter.py) node - publishes the */bt/face_gesture_detect* topic consumed by custom BT Plugins

- a [slg_bt_plugins](https://github.com/slgrobotics/slg_bt_plugins) package containing custom BT plugins

The *perception_adapter* converts the driver’s raw output (*/face_gesture_detections*, a Detection2DArray) into a small set of BT-friendly topics:

- */bt/face_detected*    (Bool)     published continuously while a face is in view
- */bt/face_yaw_error*   (Float32)  radians from camera center; positive means “turn left”
- */bt/gesture_command*  (String)   "STOP", "OK", "YES", "LIKE", "SIX"
- */bt/face_gesture_detect* (Illuminance) - a combination of the above. Yes, using *sensor_msgs::msg::Illuminance* is a hack, but it works.

These topics are consumed by custom BT *Condition* and *Action* plugins.

This design cleanly separates perception, decision-making, and motion control, allowing gesture and face awareness to be added without modifying Nav2 itself.

**Note:** There are two ways to compile the *slg_bt_plugins* package, depending on the [CMakeLists.txt](https://github.com/slgrobotics/slg_bt_plugins/blob/main/CMakeLists.txt) *USE_RCLCPP_SUBSCRIPTIONS* definition:
- if defined (not recommended), each plugin subscribes to its corresponding topic and reacts by returning FAILURE, SUCCESS or managing RUNNING state.
- if not defined (default) a single *FgsTopicToBlackboard* BT node (a.k.a."*Data Pump*") is responsible for pumping data on the *BT Blackboard*, making the information available to all BT nodes of the tree at runtime. Other BT Nodes use *Input Ports* to get this data.

(The *[BT Blackboard](https://www.behaviortree.dev/docs/tutorial-basics/tutorial_02_basic_ports/)* is a central *key-value store*, a shared memory space accessible by all nodes in the behavior tree) 

The "*Data Pump*" configuration is more architecturally sound and robust and simplifies plugin code. It requires use of the "Parallel" pattern in the Behavior Tree [code](https://github.com/slgrobotics/articubot_one/blob/dev/robots/seggy/behavior_trees/face_aware_nav.xml).

The "USE_RCLCPP_SUBSCRIPTIONS" configuration is more fragile but works with simple [no-pump trees](https://github.com/slgrobotics/slg_bt_plugins/tree/main/behavior_trees/no_pump). 

### Example Behavior Tree

The file *[robots/seggy/behavior_trees/face_aware_nav.xml](https://github.com/slgrobotics/articubot_one/blob/dev/robots/seggy/behavior_trees/face_aware_nav.xml)*
demonstrates how these plugins are used to implement face-aware navigation behavior. 

What this tree does:

- **No face detected:**
> - The tree behaves exactly like an unmodified Nav2 behavior tree
> - Uses Nav2’s standard *[navigate_to_pose_w_replanning_and_recovery](https://docs.nav2.org/behavior_trees/overview/detailed_behavior_tree_walkthrough.html)* tree

- **Face detected:**
> - Turns the robot toward the detected person (keeps turning towards the face as long as a face is detected)
> - Navigation resumes when the face goes out of view

- **STOP gesture:**
> - Immediately cancels the current Nav2 goal. Robot stops until a new goal is set
> - Works even while the robot is actively moving/navigating

- **When robot reaches the goal:**
> - it stays there, not reacting to a face

**Note:**
- Gestures are recognized by the device only when a face is detected
- Behavior is identical to stock Nav2 when no gestures or faces are detected

Below is a cropped version of the tree (rendered using Nav2 `bt2img.py --behavior_tree face_aware_nav.xml --image_out  face_aware`).

The Nav2 default Subtree is cropped out, leaving the Pump and Face-reacting nodes:

<img width="1515" height="1047" alt="face_aware" src="https://github.com/user-attachments/assets/6cb66948-a30d-4d29-ba16-fbfb2ae38458" />

Watch a short [video](https://youtu.be/aAKnvJkJoJo) of my *[Seggy robot](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Seggy)* running an earlier version of this tree during debugging.

### Here are some ChatGPT.com thoughts about this example tree.

- BT Tree [explanation](https://chatgpt.com/s/t_694b6c98e4388191b05db9f826384906)
- Why is there a need to use `failure_count="2" success_count="2"` in the Parallel node of that tree? [answer](https://chatgpt.com/s/t_69496d466ed48191ae25e414e485544f)
- Could you suggest improvements to that code? [answer](https://chatgpt.com/s/t_694b6f1c03548191987baefbd50c4723) 

Let me know in *[issues](https://github.com/slgrobotics/slg_bt_plugins/issues)* if you have any suggestions.

### Useful Links
- https://www.behaviortree.dev/docs/learn-the-basics/BT_basics - Introduction to BTs
- https://docs.nav2.org/behavior_trees/index.html - Nav2 Behavior Trees
- https://github.com/slgrobotics/robots_bringup/blob/main/Docs/ROS-Jazzy/README-BT.md - my notes about BTs

----------------

**Back to** [Wiki](https://github.com/slgrobotics/articubot_one/wiki) or [Docs Folder](https://github.com/slgrobotics/robots_bringup/tree/main/Docs)
