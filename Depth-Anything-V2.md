## Trying Depth Anything V2

Depth Anything V2:
- https://github.com/DepthAnything/Depth-Anything-V2
- https://huggingface.co/depth-anything/Depth-Anything-V2-Metric-Indoor-Base-hf

### Requirements

In my case it is Intel I7 machine with Nvidia Geforce RTX 3060 8GB, Ubuntu 24.04

It requires CUDA (installed below).

### Installation
```
mkdir -p ~/depth_anything_test
cd ~/depth_anything_test
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install torch torchvision
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'NONE')"
pip install "transformers>=4.45" pillow opencv-python
```

### Running the test

<details>
<summary>Click <b>here</b> to expand code</summary>

```
import time
import cv2
import numpy as np
import torch
from PIL import Image
from transformers import AutoImageProcessor, AutoModelForDepthEstimation

MODEL_NAME = "depth-anything/Depth-Anything-V2-Metric-Indoor-Base-hf"

device = "cuda" if torch.cuda.is_available() else "cpu"

print(f"Device: {device}")

if device == "cuda":
    print(f"GPU: {torch.cuda.get_device_name(0)}")

print("Loading model...")

processor = AutoImageProcessor.from_pretrained(MODEL_NAME)

model = AutoModelForDepthEstimation.from_pretrained(
    MODEL_NAME
).to(device)

model.eval()

print("Model loaded.")

#image = Image.open("test.png").convert("RGB")
image = Image.open("test.jpeg").convert("RGB")

inputs = processor(images=image, return_tensors="pt")
inputs = {k: v.to(device) for k, v in inputs.items()}

# Warm up GPU
with torch.no_grad():
    _ = model(**inputs)


torch.cuda.synchronize() if device == "cuda" else None

start = time.perf_counter()

with torch.no_grad():
    outputs = model(**inputs)

torch.cuda.synchronize() if device == "cuda" else None

elapsed = time.perf_counter() - start


depth = outputs.predicted_depth.squeeze().cpu().numpy()

print(f"Inference time: {elapsed * 1000:.1f} ms")
print(f"Depth shape: {depth.shape}")
print(f"Minimum depth: {depth.min():.2f} m")
print(f"Maximum depth: {depth.max():.2f} m")
print(f"Center depth: {depth[depth.shape[0] // 2, depth.shape[1] // 2]:.2f} m")

# Produce a visualization.
depth_vis = depth.copy()

depth_vis -= depth_vis.min()

if depth_vis.max() > 0:
    depth_vis /= depth_vis.max()

depth_vis = (depth_vis * 255).astype(np.uint8)
depth_vis = cv2.applyColorMap(depth_vis, cv2.COLORMAP_INFERNO)

cv2.imwrite("depth.jpg", depth_vis)

print("Saved depth.jpg")
```
</details>

```
cd ~/depth_anything_test
source venv/bin/activate
vi test_depth.py
...
(venv) xxx@xxx:~/depth_anything_test$ python3 test_depth.py
Device: cuda
GPU: NVIDIA GeForce RTX 3060 Ti
Loading model...
Warning: You are sending unauthenticated requests to the HF Hub.
         Please set a HF_TOKEN to enable higher rate limits and faster downloads.
Loading weights: 100%|███████████████████████| 287/287 [00:00<00:00, 4887.33it/s]
Model loaded.
Inference time: 87.9 ms
Depth shape: (518, 686)
Minimum depth: 0.76 m
Maximum depth: 7.61 m
Center depth: 1.74 m
Saved depth.jpg
```

Here is a scene outdoors (2129x1602) with processed depth representation (686x518):

<img alt="cannon-scene" src="https://github.com/user-attachments/assets/697b1b16-e537-4ee7-b5d9-72d9e35e29a0" />

<img alt="cannon-depth" src="https://github.com/user-attachments/assets/237976bd-fabb-4dcb-8902-3ae14aa89c56" />

A staged indoors 640x480 image retrieved via MCP Server from HuskyLens 2 camera with processed depth representation (686x518):

<img alt="ducky_cone" src="https://github.com/user-attachments/assets/9d8f530c-1654-42a2-b355-1a01a5b28e05" />

<img alt="ducky_cone_depth" src="https://github.com/user-attachments/assets/dbbc6f44-269b-4cac-b5c1-9b825a769511" />


------------------

To Be Continued

Back to the [Top](https://github.com/slgrobotics/articubot_one/wiki/Depth-Anything-V2)

