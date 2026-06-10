# 🖐️ Image Zoom Project using Hand Gesture Recognition

## 📌 Overview

The **Image Zoom Project** is an interactive computer vision application that allows users to zoom images using hand gestures instead of traditional input devices such as a mouse or keyboard.

The project utilizes **MediaPipe Hand Tracking** and **Python OpenCV** to detect hand landmarks in real time and calculate finger distances for zooming operations. A web-based interface is also included using HTML, CSS, and JavaScript for an enhanced user experience.

This project demonstrates the practical application of **Computer Vision**, **Human-Computer Interaction (HCI)**, and **Gesture Recognition Technology**.

---

## 🚀 Features

* ✨ Real-time hand tracking
* 🖐️ Gesture-based image zoom control
* 📷 Webcam integration
* ⚡ Fast and responsive image scaling
* 🎯 Accurate finger landmark detection using MediaPipe
* 🌐 Frontend interface built with HTML, CSS, and JavaScript
* 📱 User-friendly and interactive design
* 🔄 Touch-free image manipulation

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend / Computer Vision

* Python
* OpenCV
* MediaPipe

### Tools

* VS Code
* Git & GitHub

---

## 📂 Project Structure

```bash
Image_Zoom-Project/
│
├── FaceTracking.py          # Face tracking functionality
├── hand_zoom.py             # Hand gesture zoom implementation
├── Front.html               # Frontend interface
├── styles.css               # Styling file
├── script.js                # JavaScript functionality
├── background.jpg           # Background image
├── image.png                # Sample image for zooming
├── hand_landmarker.task     # MediaPipe model
└── mediapipe/               # MediaPipe resources
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/PARAMASIVAM52/Image_Zoom-Project.git
cd Image_Zoom-Project
```

### 2️⃣ Install Required Libraries

```bash
pip install opencv-python
pip install mediapipe
pip install numpy
```

Or

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

### Run Hand Gesture Zoom

```bash
python hand_zoom.py
```

### Run Face Tracking Module

```bash
python FaceTracking.py
```

### Launch Frontend

Open:

```bash
Front.html
```

in your browser.

---

## 🧠 How It Works

1. The webcam captures live video frames.
2. MediaPipe detects hand landmarks.
3. The distance between selected fingers is calculated.
4. Increasing finger distance zooms in.
5. Decreasing finger distance zooms out.
6. The image scale updates dynamically in real time.

---

## 🎯 Applications

* Smart Image Viewers
* Touchless User Interfaces
* Medical Imaging Systems
* Interactive Learning Platforms
* Gesture-Controlled Kiosks
* AR/VR Applications

---

## 📈 Future Enhancements

* Multi-hand gesture support
* Gesture-based image rotation
* Gesture-controlled image navigation
* AI-powered gesture classification
* Mobile application integration
* Voice and gesture hybrid controls

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Create a Pull Request

---

## 👨‍💻 Author

**Paramasivam V**

* B.Tech Information Technology
* Full Stack Developer
* Computer Vision Enthusiast

GitHub:
https://github.com/PARAMASIVAM52

---

## 📜 License

This project is developed for educational and learning purposes.

Feel free to use and modify the project with proper attribution.

---

⭐ If you found this project useful, please consider giving it a star on GitHub!
