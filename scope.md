# Project Scope & Objectives

## Objective
To successfully demonstrate a model migration from PyTorch (.pt) to ONNX format and verify detection consistency between both versions.

## Phase 1: Environment Setup
- Create and activate a fresh Python virtual environment.
- Install all dependencies listed in `requirements.md`.

## Phase 2: PyTorch Baseline
- Load `yolo11n.pt`.
- Run inference on `image.png`.
- Save output as `pytorch_result.png`.
- Log bounding box coordinates and labels to the console.

## Phase 3: ONNX Conversion & Validation
- Convert `yolo11n.pt` to `yolo11n.onnx`.
- Validate the ONNX file.
- Run inference on `image.png` using the ONNX model via `onnxruntime`.
- Save output as `onnx_result.png`.

## Phase 4: Comparison (Bonus)
- Compare PyTorch vs ONNX detection outputs.
- Calculate the Intersection over Union (IoU) between the two models' results to ensure parity.
- Output a summary of the alignment.

## Constraints
- All code must be generated and executed via AI Agent.
- Use the "Vibe Coding" approach: prioritize speed and AI-driven troubleshooting.