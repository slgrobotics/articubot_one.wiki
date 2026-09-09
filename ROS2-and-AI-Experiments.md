## Experimenting with pipeline: LLM -> ros-mcp-server -> ROS2/Nav2

> See my notes on ROS2/Nav2 and AI integration [here](https://github.com/slgrobotics/articubot_one/wiki/ROS2-and-AI-integration).

#### Components used

- robot Seggy, a general purpose wheeled base, Raspberry Pi 5, LIDAR, Nav2, custom behaviors
- HuskyLens 2 with WiFi adapter, capable of running its built-in MCP Server (over WiFi) and connected via I2C. It provides visual recognition by running VLMs
- [ros-mcp-server](https://github.com/robotmcp/ros-mcp-server) by RobotMCP / Contoro is a broad ecosystem that connects LLMs (like Claude, ChatGPT, or Gemini) to any ROS/ROS 2 robot. It has built-in examples showing an AI agent executing high-level tasks like "Grab a Coke from the fridge and go to the living room" by stringing together Nav2 goals and MoveIt manipulation commands.
- LLM - TBD. Can be running on an Intel workstation with Nvidia 3060 video card, or in the Cloud

#### Using ChatGPT Desktop and other LLM options

Here are some helpful facts about ChatGPT Desktop (AI assisted research)

<details>
<summary>Click <b>here</b> to expand</summary>

- What is ChatGPT Desktop and what does it do?
[answer](https://chatgpt.com/s/t_6aa1700f50cc8191a237aba1c2c4d48d)
- Is there a way to run ChatGPT Desktop on Ubuntu?
[answer](https://chatgpt.com/s/t_6aa170e0debc81918c0a2e728b5fad9b)
- Can I restrict what ChatGPT Desktop can do on my computer?
[answer](https://chatgpt.com/s/t_6aa171562f148191921cf61fe9f31399)
- Does ChatGPT Desktop use online ChatGPT models, or I can restrict it to local models?
[answer](https://chatgpt.com/s/t_6aa171b4a0a88191b8bec91053830701)

Other options - Claude, Gemini, Ollama
- Compare ChatGPT/Codex vs. Ollama + local models vs. Claude Code/Gemini CLI specifically for my Ubuntu ROS2 development machine.
I intend to drive my Seggy robot which runs *ros-mcp-server by RobotMCP / Contoro*,
while keeping LLM strategy functions on an Intel desktop with Nvidia Geforce RTX 3060 card.
I don't mind using online models initially for experiments, but having models local may be beneficial for cost and latency.
[answer](https://chatgpt.com/s/t_6aa17616fa788191a7430f7720bded84)

So, the data flow is as follows:
```
                         ┌───────────────────┐
                         │   Strategy API    │
                         │  model-agnostic   │
                         └─────────┬─────────┘
                                   │
                     ┌─────────────┼──────────────┐
                     │             │              │
                     ▼             ▼              ▼
                  GPT/Claude    Ollama        Gemini
                   cloud        local          cloud
                                 RTX 3060
                     │             │              │
                     └─────────────┼──────────────┘
                                   │
                                  MCP
                                   │
                         ┌─────────▼─────────┐
                         │  ros-mcp-server   │
                         │      Seggy        │
                         └─────────┬─────────┘
                                   │
                                  ROS2
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
             Nav2              perception          behaviors
              │                    │                    │
              └────────────────────┼────────────────────┘
                                   │
                              robot hardware
```
- In my case perception is delegated to an MCP server running on a dedicated camera device - HuskyLens 2 with WiFi adapter,
capable of running its built-in MCP Server (over WiFi) and connected via I2C.
It provides visual recognition by running VLMs. How does it fit into my architecture?
[answer](https://chatgpt.com/s/t_6aa177b82b288191b6213a94dcb89849)
```
                    AI SERVICES
                        │
          ┌─────────────┼─────────────┐
          │             │             │
       Strategy      Vision        Future AI
         LLM           VLM           services
          │             │             │
          └─────────────┼─────────────┘
                        │
                       MCP
                        │
             ┌──────────┴──────────┐
             │                     │
        ROS-MCP                Vision-MCP
             │                     │
             ▼                     ▼
           ROS2                HuskyLens
             │
             ▼
           Seggy
```
- So, will the reasoning layer have to poll Vision-MCP often? How does it receive perceived info from Vision AI?
[answer](https://chatgpt.com/s/t_6aa17b5b6d4881918ca5a4731201032b)

</details>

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

