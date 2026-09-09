## LLM -> ros-mcp-server -> ROS2/Nav2

> See my notes on ROS2/Nav2 and AI integration [here](https://github.com/slgrobotics/articubot_one/wiki/ROS2-and-AI-integration).

#### Components used

- robot Seggy, a general purpose wheeled base, Raspberry Pi 5, LIDAR, Nav2, custom behaviors
- HuskyLens 2 with WiFi adapter, capable of running its built-in MCP Server (over WiFi) and connected via I2C. It provides visual recognition by running VLMs
- [ros-mcp-server](https://github.com/robotmcp/ros-mcp-server) by RobotMCP / Contoro is a broad ecosystem that connects LLMs (like Claude, ChatGPT, or Gemini) to any ROS/ROS 2 robot. It has built-in examples showing an AI agent executing high-level tasks like "Grab a Coke from the fridge and go to the living room" by stringing together Nav2 goals and MoveIt manipulation commands.
- LLM - TBD. Can be running on an Intel workstation with Nvidia 3060 video card, or in the Cloud

#### Installation

- Seggy is described [here](https://github.com/slgrobotics/robots_bringup/tree/main/Docs/Seggy).
It needs Rosbridge [installed](https://github.com/robotmcp/ros-mcp-server/blob/main/docs/install/installation.md#step-2-set-up-rosbridge-on-the-robot) to allow MCP server to connect to ROS2 over _WebSocket interface_.
- ros-mcp-server install is described [here](https://github.com/robotmcp/ros-mcp-server/blob/main/docs/install/installation.md).
- [ChatGPT Desktop for Linux](https://learn.chatgpt.com/docs/linux/linux-app) installation on the Workstation:
  - go to ChatGPT download page: https://chatgpt.com/download/ and download a `.deb` file
  - Install it:
```
cd ~/Downloads
sudo apt install ./chatgpt*.deb

# Some day you will need to upgrade it. Use package manager to install later updates:
sudo apt update
sudo apt install --only-upgrade chatgpt

```


#### Exploring examples

Examples are located in [this folder](https://github.com/robotmcp/ros-mcp-server/tree/main/examples) of the repository.

------------------

To Be Continued

Back to the [Top](https://github.com/slgrobotics/articubot_one/wiki/ROS2-and-AI-Experiments)

