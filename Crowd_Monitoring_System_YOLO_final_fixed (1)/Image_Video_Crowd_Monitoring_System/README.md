# Image and Video Based Crowd Monitoring System using Machine Learning

A Flask + OpenCV web application inspired by the selected IEEE methodology using:
**Background Subtraction + HOG + SVM + People Counting + Threshold Alerting**.

## Features
- Image upload and people detection
- Video upload and frame-wise people detection
- Live laptop webcam monitoring
- Custom crowd threshold
- Crowd alert / normal status
- SQLite analysis history
- Dashboard statistics with image/video/live analysis breakdown
- PDF analysis reports
- Responsive professional UI

## Technology
Python, Flask, OpenCV, HOG + pre-trained Linear SVM, SQLite, HTML/CSS/Bootstrap, JavaScript.

## Windows Setup
Open PowerShell in this folder:

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open:
http://127.0.0.1:5000

## Important
- No paid API is required.
- No GPU is required.
- Live monitoring uses the laptop's default webcam.
- The OpenCV HOG detector is pre-trained, so the basic version does not require training a large model from scratch.
- A face-detection fallback is used when HOG finds no person, which helps close webcam scenes and upper-body views.
- Detection performance can vary with lighting, occlusion, camera angle and crowd density.

## Project Methodology
Input -> Pre-processing -> Background/Motion Support -> HOG -> SVM -> Human Detection -> Counting -> Threshold -> Status/Alert.

## Academic Testing
Use your own test images/videos and record:
actual people, predicted people, threshold, status, and observations under normal, bright, low-light and crowded conditions.

Do not copy accuracy values from the IEEE paper as your own project results.


## If OpenCV shows a HOGDescriptor error
Run these commands from the project folder:

```powershell
..\venv\Scripts\python.exe -m pip uninstall opencv-python opencv-contrib-python -y
..\venv\Scripts\python.exe -m pip install opencv-python==4.10.0.84
..\venv\Scripts\python.exe app.py
```

The project also contains a compatibility check for OpenCV HOG initialization.

## Advanced additions (v3)
- Threaded live pipeline (smooth video, detection runs at its own pace, no box flicker)
- Regular live detection so a person can still be detected while sitting still in front of the webcam
- Temporal smoothing (median of last 5 counts)
- Low-light enhancement (CLAHE) when the scene is dark
- Crowd levels: LOW / MODERATE / HIGH / CRITICAL
- Audible + visual alarm, live stats, count trend chart, alert log; alert events saved to history


## Updated history and dashboard

This version keeps the existing HOG + SVM crowd detector and adds:
- SQLite monitoring history for Image, Video and Live sessions
- History filters by source, status and file/session name
- Risk level shown as LOW / MEDIUM / HIGH / CRITICAL based on the selected threshold
- CSV export of filtered history
- Dashboard detection-source pie chart
- Daily people-count trend
- Recent alerts and recent monitoring sessions
- Dashboard statistics based on actual saved analyses
- User-facing About Project page without implementation/technology details
- Pinned NumPy/OpenCV versions for the HOG detector on Python 3.12

The project does not invent old analysis results. History is populated from analyses actually performed with the application.


## YOLO version
This updated version uses a pre-trained YOLO person detector for image, video and live webcam monitoring.
No project-specific dataset is required. The first run downloads the `yolo11n.pt` model automatically.
Only the COCO `person` class is counted. Install dependencies with `pip install -r requirements.txt`.
