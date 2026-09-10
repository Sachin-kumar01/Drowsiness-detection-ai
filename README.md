# 🤖 AI Drowsiness Detection System

## Overview

The AI Drowsiness Detection System is a real-time computer vision-based application designed to detect signs of driver drowsiness using a webcam. The system continuously monitors the user's eyes and calculates the Eye Aspect Ratio (EAR) using facial landmarks.

When the user's eyes remain closed for a predefined number of consecutive frames, the system identifies a possible drowsiness condition and automatically triggers an audio alarm to alert the user.

This project demonstrates the practical application of Artificial Intelligence and Computer Vision techniques for driver safety and fatigue monitoring.

---

## Features

- Real-time face detection
- Real-time eye detection
- Eye Aspect Ratio (EAR) based drowsiness detection
- 68-point facial landmark detection
- Live webcam monitoring
- Automatic audio alarm
- Visual "DROWSINESS ALERT!" warning
- Consecutive frame-based detection
- Lightweight and easy to use
- Real-time image processing
- Simple and practical computer vision implementation

---

## Technologies Used

- Python
- OpenCV
- Dlib
- NumPy
- SciPy
- imutils
- Pygame

---

## How the System Works

The system uses the **Eye Aspect Ratio (EAR)** to determine whether the user's eyes are open or closed.

The process works as follows:

1. The webcam captures live video frames.
2. The video frame is resized for faster processing.
3. The frame is converted into grayscale.
4. Dlib detects the face.
5. The 68-point facial landmark model detects facial landmarks.
6. The left and right eye landmarks are extracted.
7. EAR is calculated for both eyes.
8. The average EAR value is calculated.
9. If the EAR goes below the predefined threshold, the system considers the eyes closed.
10. Consecutive closed-eye frames are counted.
11. If the eyes remain closed for the required number of frames, drowsiness is detected.
12. The audio alarm is activated.
13. When the eyes open again, the counter is reset and the alarm stops.

---

## Eye Aspect Ratio (EAR)

The Eye Aspect Ratio is the main mathematical technique used for detecting eye closure.

The EAR is calculated using six landmark points around each eye.

```text
EAR = (A + B) / (2 × C)
If you find this project useful, consider giving it a star on GitHub.
