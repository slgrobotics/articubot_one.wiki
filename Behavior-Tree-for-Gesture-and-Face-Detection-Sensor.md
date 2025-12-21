**Back to** [Wiki](https://github.com/slgrobotics/articubot_one/wiki)

## Behavior Tree for Gesture and Face Detection Sensor

To connect the sensor driver to Behavior Trees (BTs), the system uses two components:

- a [perception_adapter](https://github.com/slgrobotics/face_gesture_sensor/blob/main/face_gesture_sensor/perception_adapter.py) node - publishes */bt/face_gesture_detect* topic consumed by custom BT Plugins

- a [slg_bt_plugins](https://github.com/slgrobotics/slg_bt_plugins) package containing custom BT plugins

The *perception_adapter* converts the driver’s raw output into a small set of BT-friendly topics:

- */bt/face_detected*    (Bool)     published continuously while a face is in view
- */bt/face_yaw_error*   (Float32)  radians from camera center; positive means “turn left”
- */bt/gesture_command*  (String)   "STOP", "OK", "YES", "LIKE", "SIX"

These topics are consumed by custom BT *Condition* and *Action* plugins.

Each plugin subscribes to its corresponding topic and writes the latest value into the *[BT Blackboard](https://www.behaviortree.dev/docs/tutorial-basics/tutorial_02_basic_ports/)*, making the information available to the tree at runtime.

**Note:** The *BT Blackboard* is a central *key-value store*, a shared memory space accessible by all nodes in the behavior tree. 

### Example Behavior Tree

The file *[robots/seggy/behavior_trees/face_aware_nav.xml](https://github.com/slgrobotics/articubot_one/blob/dev/robots/seggy/behavior_trees/face_aware_nav.xml)*
demonstrates how these plugins are used to implement face-aware navigation behavior.

What this tree does:

**STOP gesture:**
- Immediately cancels the current Nav2 goal
- Works even while the robot is actively moving
- Normal navigation
- Uses Nav2’s standard *[NavigateToPose](https://docs.nav2.org/behavior_trees/overview/detailed_behavior_tree_walkthrough.html)* action

**Face detected:**
- Temporarily turns the robot toward the detected person
- Does not block navigation indefinitely

**No face detected:**
- The tree behaves exactly like an unmodified Nav2 behavior tree

**Note:**
- Gestures are recognized only when a face is detected
- Behavior is identical to stock Nav2 when no gestures or faces are detected

This design cleanly separates perception, decision-making, and motion control, allowing gesture and face awareness to be added without modifying Nav2 itself.

### Useful Links
- https://www.behaviortree.dev/docs/learn-the-basics/BT_basics - Introduction to BTs
- https://docs.nav2.org/behavior_trees/index.html - Nav2 Behavior Trees

----------------

**Back to** [Wiki](https://github.com/slgrobotics/articubot_one/wiki) or [Docs Folder](https://github.com/slgrobotics/robots_bringup/tree/main/Docs)
