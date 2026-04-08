# Vehicle Number Plate Detection

This project detects vehicles in a video, finds license plates, reads the plate text with OCR, and tracks each vehicle across frames.

The pipeline uses:
- YOLOv8 for vehicle detection
- A custom YOLO model for license plate detection
- SORT for multi-object tracking
- EasyOCR for license plate text recognition

## Project Workflow

The project is organized as a simple three-step pipeline:

1. `main.py`
   Detects vehicles and license plates from the input video, assigns each license plate to a tracked vehicle, reads the plate text, and writes the raw results to `test.csv`.

2. `add_missing_data.py`
   Interpolates missing bounding boxes between detected frames and writes the completed result to `test_interpolated.csv`.

3. `visualize.py`
   Reads the interpolated results and renders an annotated output video with vehicle boxes, license plate boxes, and recognized plate numbers.

## Repository Structure

```text
.
|-- main.py
|-- util.py
|-- add_missing_data.py
|-- visualize.py
|-- best.pt
|-- yolov8n.pt
|-- sort/
|   |-- sort.py
|   |-- requirements.txt
|   `-- data/
`-- README.md
```

## Main Files

- `main.py`  
  Runs the main detection and OCR pipeline on the input video.

- `util.py`  
  Contains helper functions for:
  - writing CSV output
  - validating license plate format
  - formatting OCR text
  - matching a detected license plate to a tracked car

- `add_missing_data.py`  
  Fills in missing detections between frames using linear interpolation.

- `visualize.py`  
  Draws the final bounding boxes and overlays the best detected license plate for each tracked car.

- `sort/sort.py`  
  Third-party SORT tracker used for assigning persistent IDs to vehicles.

## Requirements

This repository does not currently include a top-level `requirements.txt`, but the code depends on these Python packages:

```bash
pip install ultralytics opencv-python easyocr numpy pandas scipy filterpy scikit-image lap
```

If `lap` fails to install on your system, SORT can fall back to SciPy's assignment solver in some environments, but installing `lap` is recommended.

## Model Files

- `yolov8n.pt`  
  General object detection model used to detect vehicles.

- `best.pt`  
  Custom-trained license plate detector used to locate number plates in frames.

## Input and Output Files

Expected input:
- `sample.mp4` as the source video

Generated output:
- `test.csv` for raw detections
- `test_interpolated.csv` for interpolated detections
- `out.mp4` for the final annotated video

Note: `sample.mp4` is not committed in this repository because it is too large for a normal GitHub push.

## How to Run

Run the scripts in this order:

```bash
python main.py
python add_missing_data.py
python visualize.py
```

## Current Limitations

- `main.py` currently processes only the first 10 frames because of the condition `frame_nmr < 10`.
- The OCR post-processing assumes a 7-character plate format.
- The scripts use fixed filenames such as `sample.mp4`, `test.csv`, and `test_interpolated.csv` instead of command-line arguments.

## Summary

This project demonstrates an end-to-end automatic number plate recognition workflow using object detection, tracking, OCR, interpolation, and video visualization.
