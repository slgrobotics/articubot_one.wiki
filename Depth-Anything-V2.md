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
#!/usr/bin/env python3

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

np.save("depth.npy", depth)
print("Saved depth.npy")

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

<details>
<summary>Click <b>here</b> to expand images</summary>

<img alt="cannon-scene" src="https://github.com/user-attachments/assets/697b1b16-e537-4ee7-b5d9-72d9e35e29a0" />

<img alt="cannon-depth" src="https://github.com/user-attachments/assets/237976bd-fabb-4dcb-8902-3ae14aa89c56" />

A staged indoors 640x480 image retrieved via MCP Server from HuskyLens 2 camera with processed depth representation (686x518):

<img alt="ducky_cone" src="https://github.com/user-attachments/assets/9d8f530c-1654-42a2-b355-1a01a5b28e05" />

<img alt="ducky_cone_depth" src="https://github.com/user-attachments/assets/dbbc6f44-269b-4cac-b5c1-9b825a769511" />

</details>

### Inspecting depth image

The following script opens previously saved *depth.npy* (*numpy* array, not image) and allows inspecting its pixels by hovering cursor over it.

<details>
<summary>Click <b>here</b> to expand code</summary>

```
#!/usr/bin/env python3

import argparse
import cv2
import numpy as np

PANEL_WIDTH = 320

def create_depth_visualization(depth):
    """
    Convert the floating-point depth map to a color visualization.
    The original depth array remains unchanged and contains meters.
    """

    valid = np.isfinite(depth)

    if not np.any(valid):
        raise RuntimeError("Depth image array contains no valid values.")

    min_depth = np.min(depth[valid])
    max_depth = np.max(depth[valid])

    depth_norm = np.zeros_like(depth, dtype=np.float32)

    if max_depth > min_depth:
        depth_norm[valid] = (
            (depth[valid] - min_depth) /
            (max_depth - min_depth)
        )

    # Invert so nearer objects are brighter/warmer.
    depth_norm = 1.0 - depth_norm

    depth_u8 = (depth_norm * 255).astype(np.uint8)

    return cv2.applyColorMap(depth_u8, cv2.COLORMAP_INFERNO)


def main():
    parser = argparse.ArgumentParser(
        description="Interactively inspect a Depth Anything V2 depth map."
    )

    parser.add_argument(
        "depth_file",
        nargs="?",
        default="depth.npy",
        help="Depth map saved as a NumPy .npy file (default: depth.npy)"
    )

    args = parser.parse_args()

    print(f"Loading {args.depth_file}...")

    depth = np.load(args.depth_file)

    if depth.ndim != 2:
        raise RuntimeError(
            f"Expected a 2-D depth array, got shape {depth.shape}"
        )

    height, width = depth.shape

    print(f"Depth image: {width} x {height}")
    print(f"Minimum depth: {np.nanmin(depth):.3f} m")
    print(f"Maximum depth: {np.nanmax(depth):.3f} m")

    depth_vis = create_depth_visualization(depth)

    # Complete window = depth image + information panel.
    display = np.zeros(
        (height, width + PANEL_WIDTH, 3),
        dtype=np.uint8
    )

    display[:, :width] = depth_vis

    window_name = "Depth Inspector"

    # Current mouse position.
    mouse_x = -1
    mouse_y = -1


    def redraw():
        nonlocal display

        display[:, :width] = depth_vis

        # Clear panel.
        display[:, width:] = 30

        panel_x = width + 20

        cv2.putText(
            display,
            "DEPTH INSPECTOR",
            (panel_x, 35),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.65,
            (255, 255, 255),
            1,
            cv2.LINE_AA,
        )

        cv2.putText(
            display,
            f"Image: {width} x {height}",
            (panel_x, 75),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.5,
            (220, 220, 220),
            1,
            cv2.LINE_AA,
        )

        cv2.putText(
            display,
            f"Range: {np.nanmin(depth):.2f} - {np.nanmax(depth):.2f} m",
            (panel_x, 100),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.5,
            (220, 220, 220),
            1,
            cv2.LINE_AA,
        )

        if 0 <= mouse_x < width and 0 <= mouse_y < height:

            z = depth[mouse_y, mouse_x]

            # Colorized display pixel.
            b, g, r = depth_vis[mouse_y, mouse_x]

            cv2.putText(
                display,
                f"Pixel X: {mouse_x}",
                (panel_x, 155),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.6,
                (255, 255, 255),
                1,
                cv2.LINE_AA,
            )

            cv2.putText(
                display,
                f"Pixel Y: {mouse_y}",
                (panel_x, 185),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.6,
                (255, 255, 255),
                1,
                cv2.LINE_AA,
            )

            cv2.putText(
                display,
                f"RGB: ({r}, {g}, {b})",
                (panel_x, 230),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.55,
                (255, 255, 255),
                1,
                cv2.LINE_AA,
            )

            if np.isfinite(z):
                cv2.putText(
                    display,
                    f"Depth: {z:.3f} m",
                    (panel_x, 285),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.75,
                    (255, 255, 255),
                    2,
                    cv2.LINE_AA,
                )

                cv2.putText(
                    display,
                    f"{z * 100:.1f} cm",
                    (panel_x, 320),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.6,
                    (220, 220, 220),
                    1,
                    cv2.LINE_AA,
                )

            else:
                cv2.putText(
                    display,
                    "Depth: INVALID",
                    (panel_x, 285),
                    cv2.FONT_HERSHEY_SIMPLEX,
                    0.7,
                    (255, 255, 255),
                    2,
                    cv2.LINE_AA,
                )

            # Crosshair.
            cv2.drawMarker(
                display,
                (mouse_x, mouse_y),
                (255, 255, 255),
                markerType=cv2.MARKER_CROSS,
                markerSize=20,
                thickness=1,
            )

        cv2.putText(
            display,
            "Move mouse over image",
            (panel_x, height - 55),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.45,
            (180, 180, 180),
            1,
            cv2.LINE_AA,
        )

        cv2.putText(
            display,
            "ESC or Q to exit",
            (panel_x, height - 30),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.45,
            (180, 180, 180),
            1,
            cv2.LINE_AA,
        )


    def mouse_callback(event, x, y, flags, param):
        nonlocal mouse_x, mouse_y

        if event == cv2.EVENT_MOUSEMOVE:
            mouse_x = x
            mouse_y = y
            redraw()

    cv2.namedWindow(window_name, cv2.WINDOW_NORMAL)
    cv2.setMouseCallback(window_name, mouse_callback)

    redraw()

    while True:
        cv2.imshow(window_name, display)

        key = cv2.waitKey(20) & 0xFF

        if key == 27 or key == ord("q"):
            break

    cv2.destroyAllWindows()


if __name__ == "__main__":
    main()

```
</details>

Run it:
```
python3 inspect_depth.py
```

------------------

To Be Continued

Back to the [Top](https://github.com/slgrobotics/articubot_one/wiki/Depth-Anything-V2)

