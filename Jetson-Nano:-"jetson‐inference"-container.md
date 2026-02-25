## Running "jetson-inference" container on a Jetson Nano V2

This guide summarizes how to successfully run GPU-accelerated AI on a Jetson Nano (JetPack 4.6 / L4T R32.7.1) using Docker, bypassing the broken Python 3.6 scripts and missing manifests.

Much of this text is AI generated, although carefully selected, reviewed and edited by an inferior life form.

### The machine

I have an official Jetson Nano DevKit V2 (with two camera connectors) which I used for the experiment:
```
sudo lshw -short
H/W path  Device  Class          Description
-----------------------------------------------------------------
                  system         NVIDIA Jetson Nano Developer Kit
/0                bus            Motherboard
/0/0              processor      cpu  ( 4 each )
/0/8              memory         3956MiB System memory  (4GB)
/0/1/0    wlan0   network        Wireless 8265 / 8275
/0/2/0    eth0    network        RTL8111/8168/8411 PCI Express Gigabit Ethernet Controller
/1/2              bus            4-Port USB 2.1 Hub
/1/3              communication  Bluetooth wireless interface
/2/1              bus            4-Port USB 3.1 Hub
/2/1/2            bus            USB3.2 Hub
```
The OS installation process is described [here](https://github.com/slgrobotics/articubot_one/wiki/Ollama-on-Jetson-Nano#the-os-installation-process).

### The Task

"*AI inference is the operational phase where a trained machine learning model applies learned patterns to new, unseen data to make predictions, decisions, or generate content.*"

The task is to find a way to run any AI on the now outdated Jetson Nano. 
As a proof-of-concept we try to run the following Docker image: `dustynv/jetson-inference:r32.7.1` 
(see [this](https://github.com/dusty-nv) repository)

If it works and uses Nano's GPU (and it does) - that proves that there is a working AI stack for this machine.

## The Stack

here is the stack from the Inference Runner down to the Jetson Nano hardware.

**1. The Application Layer (Inference Runner)**

*Component:* imagenet (C++ / Python)

*Role:* This is the high-level code. It loads the image, talks to the camera, and handles the input/output logic. It doesn't "know" how to do math; it just asks the next layer to do it.

**2. The Optimization Layer (TensorRT)**

*Component:* NVidia TensorRT V8.2.1 (The "Engine Builder")

*Role:* This is the most important layer for Jetson. It takes a generic model (Caffe, ONNX, or TensorFlow) and re-writes it into a .engine file optimized specifically for the Nano’s Maxwell architecture.
Why it's unique: It chooses the fastest "tactics" (math paths) for your specific GPU memory and core count.

**3. The Math Libraries (CUDA / cuDNN)**

*Component:* CUDA Toolkit V10.2.460 & cuDNN V8.2.1 (Deep Neural Network library)

*Role:* These are the "primitives." If the model says "multiply these two massive matrices," CUDA provides the thousands of small programs (kernels) that run in parallel to do that math.

**4. The Bridge (NVIDIA Container Runtime)**

*Component:* nvidia-container-runtime V1.1.4-0 (The Docker "Glue")

*Role:* Standard Docker containers cannot see hardware. This layer acts as a "portal," mapping the GPU device drivers from your Ubuntu host into the isolated environment of the container so imagenet can see the GPU.

When you run a container with `--runtime nvidia`, the Jetson automatically mounts these files from your Host into the Container at runtime:
- *CUDA 10.2 / cuDNN 8.2.1 / TensorRT 8.2.1*: These are actually installed on your Jetson's local disk, but the container "links" to them so it doesn't have to carry 2GB of math libraries inside the image.

If this version is older than 3.0 (and it is), many modern Docker images (even those for Jetson) will fail to see the GPU entirely.

**5. The Driver Layer (L4T R32.7.1 / Linux for Tegra)**

*Component:* NVIDIA Display Driver & CUDA Driver (on host)

*Role:* This is part of your JetPack 4.6 install. It communicates directly with the Linux kernel to manage power, clocks (frequency), and memory allocation for the GPU.

**6. The Hardware (The "Silicon")**

*Component:* Tegra X1 SoC (Maxwell Architecture, 2019, up to 921 MHz, 472 Gigaflops of FP16 AI performance)

*Role:* 128 CUDA cores. This is where the actual electricity moves. It processes the instructions provided by the CUDA kernels to classify your polar bear.
 
**Why this specific stack matters for you**

- The *"Ollama"* Problem: Most ollama Docker images are built for CUDA 11.x or 12.x. Jetson Nano hardware is physically capped at CUDA 10.2. This is why without extra agruments the manifest will be "unknown"—the image was built for a newer "language" than the Nano speaks.
- The "Python" Problem: This stack (JetPack 4.6) is hard-coded to Python 3.6. Newer AI tools require Python 3.8+, creating the "dependency hell".

**The Path Forward:** To run a Large Language Model (LLM) on this stack, you need a runner that specifically supports CUDA 10.2. **llama.cpp** is currently the best (and only) reliable way to do that on this specific version of the stack on Nano.

-------------------------

#### TODO:

- *Howto:* https://www.caplaz.com/jetson-nano-running-llama-cpp/
- *CPP Patch:* https://gist.github.com/FlorSanders/2cf043f7161f52aa4b18fb3a1ab6022f
- *Llama.cpp* binaries: https://github.com/FlorSanders/Smart_Offline_LLM_Assistant/raw/jetson-nano/models/llm/llama_binaries.zip

-------------------------

Back to [Home](https://github.com/slgrobotics/articubot_one/wiki)
