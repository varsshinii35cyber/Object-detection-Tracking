# Object-detection-Tracking
# Object Detection and Tracking using YOLOv8 and Deep SORT

## Overview

This project performs real-time object detection and multi-object tracking using the YOLOv8 model and the Deep SORT tracking algorithm. It supports both webcam input (local machine) and video files.

## Features

- Real-time object detection
- Multi-object tracking
- Bounding boxes with object labels
- Unique tracking IDs
- Video file and webcam support
- Saves processed output video

## Technologies Used

- Python
- OpenCV
- YOLOv8 (Ultralytics)
- Deep SORT
- NumPy

## Project Structure

```
Object_Detection_Tracking/
│
├── main.py
├── requirements.txt
├── README.md
├── yolov8n.pt
├── videos/
│   └── sample.mp4
└── output/
    └── tracked_output.mp4
```

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Object_Detection_Tracking.git
cd Object_Detection_Tracking
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Usage

### Webcam (Local Machine)

```python
cap = cv2.VideoCapture(0)
```

### Video File

```python
cap = cv2.VideoCapture("videos/sample.mp4")
```

Run the project:

```bash
python main.py
```

Press **Q** to exit the application.

## Output

The program detects objects in each frame, tracks them across frames, and displays:

- Bounding boxes
- Object labels
- Confidence scores
- Unique tracking IDs

The processed video is saved as:

```
output/tracked_output.mp4
```

## Applications

- Smart surveillance
- Traffic monitoring
- Vehicle counting
- Pedestrian tracking
- Security systems
- Retail analytics

## Future Improvements

- Person re-identification
- Speed estimation
- Object counting
- Zone-based intrusion detection
- Face recognition integration

## License

This project is intended for educational purposes.
