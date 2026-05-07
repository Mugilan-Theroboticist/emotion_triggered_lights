# Emotion Triggered Light System 😊💡

An AI-based Emotion Recognition System built using Python, OpenCV, and Deep Learning that detects human emotions in real-time using a webcam.

This project is part of the **Emotion Triggered Light System**, where facial emotions can later be used to control lighting conditions, smart devices, or ambient environments automatically.

The current implementation focuses on real-time emotion detection using a pre-trained deep learning model.

---

## Features ✨

* Real-time face detection
* AI-powered emotion recognition
* Detects multiple emotions
* Live webcam monitoring
* Displays detected emotion on screen
* Deep learning-based facial analysis
* Ready for smart automation integration

---

## Detected Emotions 🎭

The system can detect the following emotions:

* Angry 😠
* Disgust 🤢
* Fear 😨
* Happy 😊
* Sad 😢
* Surprise 😲
* Neutral 😐

---

## Technologies Used 🛠️

* Python
* OpenCV
* TensorFlow / Keras
* NumPy
* Deep Learning
* Computer Vision

---

## How It Works ⚡

1. The webcam captures live video frames.
2. OpenCV detects faces in the frame.
3. The detected face is preprocessed.
4. The deep learning model predicts the emotion.
5. The detected emotion label is displayed on the screen.

This system can later be integrated with smart lights to automatically change lighting based on the user's mood.

---

## Installation 🚀

### 1. Clone the Repository

```bash id="bn9sgl"
git clone https://github.com/Mugilan-Theroboticist/emotion_triggered_lights
cd emotion-triggered-light-system
```

---

### 2. Install Required Libraries

```bash id="wz6m8u"
pip install opencv-python numpy tensorflow keras
```

---

### 3. Download the Pre-trained Model

Place the following model file inside the project folder:

```bash id="5i7aaf"
fer2013_mini_XCEPTION.102-0.66.hdf5
```

---

## Project Structure 📂

```bash id="99gx7g"
emotion-triggered-light-system/
│
├── emotion_recognition.py
├── fer2013_mini_XCEPTION.102-0.66.hdf5
└── README.md
```

---

## Run the Project ▶️

```bash id="gzn6r2"
python emotion_recognition.py
```

Press `q` to quit the application.

---

## Output 🖥️

The webcam window displays:

* Face detection rectangle
* Detected emotion label
* Real-time emotion prediction

The detected emotion is also printed in the console.

---

## Applications 🌍

* Smart Home Automation
* Emotion-Based Lighting Systems
* Human-Computer Interaction
* Mental Wellness Systems
* AI Surveillance Systems
* Interactive Robotics
* Smart Environment Control

---

## Future Improvements 🚀

* Integrate with IoT smart lights
* Add voice feedback system
* Add emotion analytics dashboard
* Improve model accuracy
* Add multiple face detection
* Add Raspberry Pi support
* Deploy on edge devices

---

## Deep Learning Model 🧠

The project uses a pre-trained Mini-XCEPTION model trained on the FER2013 dataset for facial emotion recognition.

---

## Author 👨‍💻

Developed by Mugilan
Robotics & AI Enthusiast 🤖
