# ROS2/Nav2 and AI integration

> this page is a result of research, mostly including AI chats

## Foundation: What is MCP Server

> what is MCP server in AI?

Sources: 
[1](https://cloud.google.com/discover/what-is-model-context-protocol)
[2](https://youtu.be/cGuyrANVi4A?si=3gp_kqUvccnkIyaw)
[3](https://www.databricks.com/blog/what-is-model-context-protocol)

An MCP Server (*Model Context Protocol Server*) is a specialized backend service that acts as a universal adapter, securely connecting AI models to external data sources, APIs, and software tools. Originally introduced by [[Anthropic](https://www.anthropic.com/news/model-context-protocol)](https://www.anthropic.com/news/model-context-protocol), it functions like a "USB-C port for AI tools," giving Large Language Models (LLMs) a standardized way to read fresh data and take real-world actions without needing custom, brittle integration code for every single app.

#### 💡 Why Do We Need MCP Servers?
_Before MCP_, developers faced a massive scalability issue called the N × M integration problem. If you had 5 different AI models (like Claude, GPT-4, Gemini) and 5 external tools (like GitHub, PostgreSQL, Slack), you had to write 25 separate, custom integrations to make them all talk to each other.
_With MCP_, you write one MCP Server for your tool. Any AI client or model that understands the protocol can immediately discover and use that tool, dropping the integrations down to a simple N + M equation.

#### ⚙️ How an MCP Server Works
The architecture utilizes a straightforward client-server setup:

* The MCP **Host** / Client: This is the AI application you interact with (e.g., an AI-powered IDE like Cursor, or a chatbot). It translates your natural language requests into structured protocol commands.
* The MCP **Server**: This is a lightweight, standalone service sitting in front of your data. It tells the AI exactly what capabilities it has and handles the heavy lifting of fetching data or running commands.
* The **Communication**: They talk using standard, lightweight JSON-RPC 2.0 messages over simple command-line streams (stdio) or web connections (HTTP/SSE).

#### 🛠️ What Does an MCP Server Expose to AI?
An MCP server serves three core building blocks to an AI model:

* **Resources**: Raw, read-only data data sources that the AI can look at for context (e.g., local files, database logs, API documentation).
* **Tools**: Executable functions that allow the AI to actively do things (e.g., compile code, write a file, send a Slack message, calculate a budget).
* **Prompts**: Pre-defined templates or shortcuts that guide how the AI interacts with the tool or frames its questions.

## ROS2/Nav2 robot as an MCP Server 

> I have a full Nav2 stack ROS2 robot capable of moving around and navigating.
>
> Looks like it can present itself as an MCP server and interact (be commanded) by AI?

#### 📦 Existing Open-Source Options

Instead of building an MCP server from scratch, you can deploy a ready-made bridge that connects your running Nav2 stack to an LLM:

- [nav2_mcp_server](https://github.com/ajtudela/nav2_mcp_server) (by *Alberto Tudela*)
This is a dedicated, open-source MCP server explicitly tailored for Nav2. It sits on top of your ROS 2 workspace, interacts with rclpy, and exposes Nav2 functionalities directly to MCP clients.
- [ros-mcp-server / RobotMCP](https://github.com/robotmcp/ros-mcp-server)
   A broader ecosystem that connects LLMs (like Claude, ChatGPT, or Gemini) to any ROS/ROS 2 robot. It has built-in examples showing an AI agent executing high-level tasks like "Grab a Coke from the fridge and go to the living room" by stringing together Nav2 goals and MoveIt manipulation commands.
- [Amazing-ROS-2-MCP](https://github.com/proxi666/amazing-ros2-mcp) A native rclpy implementation that doesn't rely on rosbridge. It handles native ROS 2 graph introspection, Nav2 waypoint following, and includes built-in hardware safety guardrails (like velocity clamping so the AI can't accidentally command your robot to crash at full speed).

#### 🗺️ How the AI "Sees" and "Commands" Your Nav2 Stack

When you expose your robot via an MCP server, the protocol maps the capabilities of your robot into concepts the LLM can understand:

| MCP Concept | ROS 2 / Nav2 Equivalent | What the AI Can Do |
|---|---|---|
| Tools | nav2_msgs/action/NavigateToPose | The AI can invoke a tool like navigate_to_pose(x, y, theta) using parameters it extracts from your natural language. |
| Tools | nav2_msgs/action/FollowWaypoints | Give the AI a list of semantic points (e.g., "Patrol points A, B, and C") and it will format the waypoint sequence. |
| Tools | nav2_msgs/srv/ClearEntireCostmap | If the AI reads a status error saying the robot is stuck, it can decide to call a tool to clear the local/global costmaps. |
| Resources | /tf, /amcl_pose, or /odom | The AI can query read-only data to see where the robot currently is on the map. |
| Resources | sensor_msgs/msg/Image | If your robot has a camera, an MCP tool can convert the ROS image to a base64 JPEG. A Vision-Language Model (like Claude 3.5 Sonnet) can literally "see" through the robot's eyes to identify objects or confirm it arrived at the right spot. |

### 🔄 The Runtime Loop in Action

   1. The **User Prompt**: You tell an MCP-enabled AI client (like Claude Desktop or an AI agent framework): **_"Check if the loading dock is clear. If it's blocked, navigate to the secondary inspection bay."_**
   2. The **Discovery**: The AI checks its tools and sees it has an MCP server connected to your robot with tools like get_camera_feed(), get_robot_pose(), and navigate_to_pose().
   3. Execution Part 1 (**Observation**): The AI calls navigate_to_pose for the loading dock coordinates. It polls the action feedback until it arrives, then calls get_camera_feed().
   4. **Reasoning**: The vision model looks at the image matrix returned by MCP, notices a pallet blocking the dock, and decides: _"The loading dock is blocked."_
   5. Execution Part 2 (**Action**): The AI calls navigate_to_pose again with the coordinates for the secondary inspection bay.

### ⚠️ Crucial Caveat: AI and Physical Safety
Allowing a generative AI model to send raw commands directly to hardware is inherently risky. When setting this up on a physical robot:
- **Enforce Middleware Clamping:** Ensure your MCP server or a separate ROS node acts as a safety guardrail—clamping the maximum linear/angular velocities (cmd_vel) and checking for immediate proximity to obstacles.
- **Semantic Constraints:** Rather than letting the AI input arbitrary $(x,y)$ coordinates, consider exposing tools that only accept pre-defined semantic locations (e.g., *go_to_location(zone="kitchen"))* so the AI cannot command the robot to drive off a ledge or into a restricted area.

## Using DFRobot _HUSKYLENS 2_ as an MCP Server

> How does DFRobot HUSKYLENS 2 fit into this architecture?

The [DFRobot HUSKYLENS 2](https://www.dfrobot.com/product-2995.html) fits into this setup perfectly by serving as an edge-AI hardware accelerator and specialized sensor node for your robot. It acts as a dedicated bridge for the robot's physical perception, while your Nav2 workspace acts as the bridge for its physical actions.

Instead of your robot's main computer (like a _Raspberry Pi_ or _Jetson_) burning CPU cycles running heavy computer vision models, the HuskyLens 2 uses its onboard 6 TOPS AI processor to detect objects, faces, or gestures entirely on-device.

The device fits into your AI-commanded robot ecosystem in two distinct ways:

#### 1. The Local MCP Sensor Node (Providing "Structured" Context)
When you connect an LLM to a robot, sending a raw, continuous HD video feed over the network to the AI cloud is slow, expensive, and latency-heavy.
The HuskyLens 2 has a **built-in MCP service** designed specifically to solve this. Instead of sending a raw image snapshot, it processes the video locally and exposes structured MCP Resources to the LLM.

- The **Raw View**: A standard camera sends a massive grid of pixels.
- The **HuskyLens MCP View**: The sensor tells the LLM through the Model Context Protocol: "I currently see a delivery_box at bounding box [X, Y] and User_John standing 2 meters away."

This structured _text/JSON_ data is exactly what LLMs need to make fast, context-aware decisions.

#### 2. Upgrading the AI Robot's Runtime Loop
If you combine your _Nav2 MCP server_ with the _HuskyLens 2 MCP sensor_, you create a highly efficient, bidirectional loop where the AI can seamlessly observe and act:
```
                    ┌──────────────────────────────┐
                    │      AI Agent / LLM          │
                    │  (e.g., Claude 3.5 Sonnet)   │
                    └──────────────┬───────────────┘
                                   │
              ┌────────────────────┴────────────────────┐
       MCP Resources (Perception)                 MCP Tools (Action)
              │                                         │
   ┌──────────▼──────────┐                   ┌──────────▼──────────┐
   │    HUSKYLENS 2      │                   │  ROS 2 / Nav2 Stack │
   │  AI Vision Sensor   │                   │  Robot Movement     │
   └─────────────────────┘                   └─────────────────────┘
```

#### Example Scenario: _"Go find my keys"_

   1. The **Observation**: The LLM queries the HuskyLens 2 MCP resource: `get_visible_objects()`.
   2. The **Processing**: The HuskyLens 2 uses its local object-tracking or custom YOLO model to scan the room. It replies to the LLM: `{"objects": ["couch", "coffee_table"], "keys_detected": false}`.
   3. The **Logic**: The LLM reasons: _"I don't see the keys in the living room. I need to check the kitchen."_
   4. The **Action**: The LLM invokes your Nav2 MCP tool: `navigate_to_pose(kitchen_x, kitchen_y)`.
   5. The Loop Repeats: 🔄 Once Nav2 signals that the robot has arrived, the LLM queries the HuskyLens 2 again to scan the new room.

#### 🛠️ Hardware Integration with ROS 2
To get this hardware talking to your robot, you would typically connect the HuskyLens 2 to your main robot controller via its standard UART or I2C interface.

You can then write a lightweight ROS 2 node that reads the sensor data and exposes it to your central MCP environment.

Because the HuskyLens 2 handles all the heavy 6 TOPS AI lifting locally, your main robot CPU stays completely free to handle real-time Nav2 costmap updates, SLAM, and localization.

--------------------------

*To Be Continued*


