# AI Drowsiness Detection System

## Overview

The AI Drowsiness Detection System is a computer vision-based application developed to detect driver fatigue in real time. The system continuously monitors the driver's eye movements through a webcam and identifies signs of drowsiness. If the driver's eyes remain closed for a predefined duration, an alarm is triggered to alert the driver and help prevent accidents.

This project demonstrates the practical use of Artificial Intelligence, Machine Learning, and Computer Vision for enhancing road safety.

---

## Features

* Real-time face detection
* Eye Aspect Ratio (EAR) based drowsiness detection
* Live webcam monitoring
* Instant audio alert on drowsiness detection
* Fast and accurate processing
* Lightweight and easy to use
* Simple and user-friendly implementation

---

## Technologies Used

* Python
* OpenCV
* Dlib
* NumPy
* SciPy
* imutils
* Pygame / Playsound

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Sachin-kumar01/Drowsiness-detection-ai.git
```

Move into the project directory:

```bash
cd Drowsiness-detection-ai
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

> If your main Python file has a different name, replace `app.py` with the correct filename.

---

## Project Structure

```text
Drowsiness-detection-ai/
│
├── app.py
├── requirements.txt
├── models/
├── static/
├── templates/
├── alarm.wav
└── README.md
```

---

## How It Works

1. The webcam captures live video frames.
2. The driver's face is detected.
3. Facial landmarks are extracted.
4. Eye Aspect Ratio (EAR) is calculated.
5. If the EAR remains below the threshold for a certain number of frames, the driver is considered drowsy.
6. An alarm is activated to alert the driver.

---

## Future Enhancements

* Driver activity report generation
* Cloud-based monitoring
* Mobile application support
* Voice assistant integration
* GPS-based emergency notification
* Dashboard for analytics
* Multiple driver support

---

## Applications

* Driver Safety Monitoring
* Smart Transportation Systems
* Commercial Fleet Management
* Taxi and Cab Services
* Logistics and Delivery Vehicles
* Research and Academic Projects

---

## Author

Sachin Kumar

GitHub: https://github.com/Sachin-kumar01

---

## License

This project is developed for educational and research purposes.

---

## Support

If you find this project useful, consider giving it a star on GitHub.
