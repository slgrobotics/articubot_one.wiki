## Trying Depth Anything V2

Depth Anything V2:
- https://github.com/DepthAnything/Depth-Anything-V2
- https://huggingface.co/depth-anything/Depth-Anything-V2-Metric-Indoor-Base-hf

### Requirements

In my case it is Intel I7 machine with *Nvidia Geforce RTX 3060 Ti 8GB*, Ubuntu 24.04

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
#MODEL_NAME = "depth-anything/Depth-Anything-V2-Metric-Outdoor-Base-hf"
#MODEL_NAME = "depth-anything/Depth-Anything-V2-Base-hf"

print(f"MODEL_NAME: {MODEL_NAME}")

device = "cuda" if torch.cuda.is_available() else "cpu"

print(f"Device: {device}")

if device == "cuda":
    print(f"GPU: {torch.cuda.get_device_name(0)}")

print("Loading model...")

processor = AutoImageProcessor.from_pretrained(MODEL_NAME)

print("==================================================")
print("Processor size    :", processor.size)
print("keep_aspect_ratio :", processor.keep_aspect_ratio)
print("ensure_multiple_of:", processor.ensure_multiple_of)
print("==================================================")

model = AutoModelForDepthEstimation.from_pretrained(
    MODEL_NAME
).to(device)

model.eval()

print("Model loaded.")

image = Image.open("test.png").convert("RGB")
#image = Image.open("test.jpeg").convert("RGB")

orig_width, orig_height = image.size
print(f"Original shape: {orig_width}x{orig_height}")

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

# if not resizing:
#depth = outputs.predicted_depth.squeeze().cpu().numpy()

# Keep it as a torch Tensor for resizing
depth_tensor = outputs.predicted_depth.unsqueeze(1)

print(f"Inference time: {elapsed * 1000:.1f} ms")
print(f"Depth shape: {depth_tensor.shape}")
print(f"Minimum depth: {depth_tensor.min():.2f} m")
print(f"Maximum depth: {depth_tensor.max():.2f} m")

print(f"Resized depth shape: {depth_tensor.shape}")

depth_tensor = torch.nn.functional.interpolate(
    depth_tensor,
    size=(orig_height, orig_width),
    mode="bicubic",
    align_corners=False,
)

# Convert to NumPy only after resizing
depth = depth_tensor.squeeze().cpu().numpy()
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

> **Note:**
> - To ensure loading from local cache (`~/.cache/huggingface/hub/`): `HF_HUB_OFFLINE=1 python3 test_depth.py`
> - Standard *relative* model operates in *"depth pixel A is closer than pixel B"* terms.
"Metric" [models](https://huggingface.co/depth-anything/Depth-Anything-V2-Metric-Indoor-Base-hf) estimate pixel distances in meters.
> - The Hugging Face image processor for that model is configured to resize every input toward a 518×518 target while preserving aspect ratio and forcing both dimensions to be multiples of 14
> - The "518" number is coded in the model's config file (`~/.cache/huggingface/hub/.../preprocessor_config.json`)
> - the script above performs resizing the 518×518 depth image to the original image size. Depth images below are NOT resized to illustrate the raw model output. 

Here is a scene outdoors (2129x1602) with processed depth representation (686x518):

<img alt="cannon-scene" src="https://github.com/user-attachments/assets/697b1b16-e537-4ee7-b5d9-72d9e35e29a0" />

<img alt="cannon-depth" src="https://github.com/user-attachments/assets/237976bd-fabb-4dcb-8902-3ae14aa89c56" />

A staged indoors 640x480 image retrieved via MCP Server from HuskyLens 2 camera with processed depth representation (686x518):

<img alt="ducky_cone" src="https://github.com/user-attachments/assets/9d8f530c-1654-42a2-b355-1a01a5b28e05" />

<img alt="ducky_cone_depth" src="https://github.com/user-attachments/assets/dbbc6f44-269b-4cac-b5c1-9b825a769511" />


------------------

To Be Continued

Back to the [Top](https://github.com/slgrobotics/articubot_one/wiki/Depth-Anything-V2)

