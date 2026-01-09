# Technical Requirements - YOLO to ONNX Conversion

## 1. Environment
- **Language:** Python 3.10 or higher.
- **Environment Type:** Virtual Environment (`venv`) or Docker (Venv preferred for this task).

## 2. Dependencies
The AI should install the following:
- `ultralytics` (For YOLOv11 loading and inference)
- `onnx` (For model conversion)
- `onnxruntime` (For running the .onnx model)
- `opencv-python` (For image processing and visualization)
- `numpy` (For data handling)
- `matplotlib` (For IoU charting/visuals)

## 3. Assets Provided
- **Model:** `yolo11n.pt` (PyTorch format)
- **Test Image:** `image.png`

## 4. Hardware/Runtime
- CPU or GPU (The scripts should detect and use the best available provider for ONNX Runtime).