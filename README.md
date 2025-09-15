# ADAS--Lane-Detection-using-Opencv

## Overview
This project is a **mini Advanced Driver Assistance System (ADAS)** prototype that detects lane markings on road videos in real-time using Python, OpenCV, and NumPy. It also provides **lane departure warnings** and **lane curvature estimation**, demonstrating fundamental ADAS functionalities.

---

## Features
- Detect **white and yellow lane markings** using color filtering.
- Smooth lane detection across frames to reduce flickering.
- Overlay lane lines on the video.
- Lane departure warning if the vehicle drifts from the center.
- Approximate lane curvature calculation.
- Export processed video with all overlays.

---

## Output

<img width="1273" height="717" alt="image" src="https://github.com/user-attachments/assets/6d5fd5e9-0ea7-4c9b-b273-5ff8ab05b580" />
<img width="1233" height="718" alt="image" src="https://github.com/user-attachments/assets/ef3c9d12-878b-43f8-ae48-321bf193484f" />

---

## Tech Stack 
- Python 3.x  
- OpenCV  
- NumPy  
- Matplotlib (optional, for plotting/debugging)

## How it Works

- Preprocessing: Video frames are converted to grayscale and Gaussian blur is applied.

- Color Filtering: White and yellow lanes are filtered using HSV thresholds.

- Edge Detection: Canny edge detection is used to identify edges.

- Region of Interest: Focuses on the road area to reduce noise.

- Lane Detection: Hough Transform detects lane lines.

- Smoothing: Lane lines are averaged across multiple frames.
 
- Curvature & Warning: Lane curvature is estimated, and a warning is displayed if the vehicle drifts.

## Future Improvements

- Add semi-transparent lane area overlay like real ADAS systems.

- Implement lane curvature as a smooth curve (polynomial fitting).

- Add turning prediction and lane keeping assist.

- Integrate with real-time camera feed for live ADAS simulation.

## Author
- Your Name – Preethi Gladys

- Email: preethigladys@gmail.com
