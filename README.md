input 

<img width="1536" height="594" alt="image" src="https://github.com/user-attachments/assets/9854e1a0-c711-468a-9206-74991631396f" />


output will be like this 

<img width="1536" height="575" alt="image" src="https://github.com/user-attachments/assets/b494f8e0-3d47-4b4f-8a39-8fe57e97ecb3" />








<img width="735" height="183" alt="image" src="https://github.com/user-attachments/assets/77594ef0-ed3e-4335-ad82-0dfcb51a3beb" />

## Overview

This project implements an Automatic Number Plate Recognition (ANPR) system that processes video footage to detect vehicles, track them, and identify their license plates using a combination of YOLO (You Only Look Once) for object detection and tracking, and PaddleOCR for optical character recognition. The system outputs an annotated video with detected vehicles and their identified license plates, along with a CSV log of all recognized plates.

## Features

- **Vehicle Detection & Tracking:** Utilizes YOLOv8 for efficient detection and tracking of various vehicle types (cars, motorcycles, buses, trucks).
- **License Plate OCR:** Employs PaddleOCR to extract text from detected license plates.
- **Robust Plate Identification:** Implements a voting mechanism to consolidate OCR results over multiple frames for improved accuracy and handles noisy OCR outputs using a regex filter.
- **Annotated Video Output:** Generates a video file showing bounding boxes around vehicles, their track IDs, and the best-identified license plate.
- **CSV Log Output:** Creates a CSV file summarizing the identified license plates, their confidence scores, and the number of frames they were observed.
- **Configurable Parameters:** Easy to adjust detection thresholds, OCR frequency, and regex patterns for license plate validation.

## Installation

To set up the project, you'll need Python and the required libraries. It's recommended to use a virtual environment.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/harshil-arc/AutomatedLicensePlateRecognition.git
    vechileDetectionAndNumberPlateDetection.ipynb
    ```

2.  **Create and activate a virtual environment (optional but recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    # If you don't have a requirements.txt, install them individually:
    pip install opencv-python ultralytics paddlepaddle paddleocr tqdm
    # PaddleOCR might require additional dependencies for specific environments or models. Check their official documentation if you encounter issues.
    ```

## Usage

1.  **Prepare your video:** Place your input video file (e.g., `your_video.mp4`) in the project directory or update the `VIDEO_PATH` variable in the script to its correct location.

2.  **Run the ANPR script:**
    ```bash
    python your_main_script.py
    ```
    (Replace `your_main_script.py` with the actual name of your Python file containing the ANPR logic)

3.  **Output:** After execution, two files will be generated:
    -   `output_annotated_video.mp4`: An annotated video with vehicle detections and plate recognition.
    -   `platelog.csv`: A CSV file containing the `track_id`, `best_plate`, `votes` (how many times the plate was recognized for a given track), and `frames_seen` for each vehicle.

## Configuration

You can modify the following parameters in the script to fine-tune the ANPR system:

-   `VIDEO_PATH`: Path to your input video file.
-   `OUTPUT_VIDEO`: Name of the output annotated video file.
-   `OUTPUT_CSV`: Name of the CSV file for plate logs.
-   `VEHICLE_MODEL`: YOLO model to use (e.g., `yolov8n.pt`, `yolov8m.pt`).
-   `VEHICLE_CLASSES`: List of COCO classes corresponding to vehicles (e.g., `[2, 3, 5, 7]` for car, motorcycle, bus, truck).
-   `CONF_THRESHOLD`: Confidence threshold for YOLO object detection.
-   `OCR_EVERY_N_FRAMES`: Specifies how often (in frames) OCR is performed on a tracked vehicle.
-   `PLATE_REGEX`: Regular expression pattern to validate extracted license plates.
-   `OCR_CONFIDENCE_THRESHOLD`: Confidence threshold for PaddleOCR results.

## Technologies Used

-   **Python**
-   **OpenCV:** For video processing.
-   **Ultralytics YOLO:** For real-time object detection and tracking.
-   **PaddleOCR:** For robust optical character recognition.
-   **tqdm:** For progress bars.
