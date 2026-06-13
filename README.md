# 🖐️ Gesture AirDrawing: The Virtual Whiteboard

[![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue.svg?style=for-the-badge&logo=python&logoColor=white)](#)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.35-teal.svg?style=for-the-badge&logo=google&logoColor=white)](#)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.13-green.svg?style=for-the-badge&logo=opencv&logoColor=white)](#)
[![Portfolio](https://img.shields.io/badge/Netlify-Portfolio-orange?style=for-the-badge&logo=netlify&logoColor=white)](https://ankit-portfolio-7d8377.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ankit-vishwakarma4591/)

An interactive, computer-vision-powered virtual whiteboard that lets you paint in the air using simple hand gestures. Powered by **OpenCV** and **MediaPipe Hand Landmark Detection**, this project allows for real-time tracking, drawing, thickness adjustments, and drawing controls with zero physical touch required.

---

## 🎬 Project Demo

> [!TIP]
> Make sure your camera has good lighting for the best hand tracking performance!

![Gesture AirDrawing Demo](assets/demo.gif)

---

## 🚀 Key Features

*   **Real-time Hand Tracking:** Uses Google's MediaPipe model for high-precision, low-latency tracking of 21 hand landmarks.
*   **Intuitive Gesture Controls:** Seamlessly transition between drawing, selecting, sizing, erasing, and clearing with simple hand gestures.
*   **Dynamic Brush Thickness:** Dynamically adjust the size of the drawing brush in real-time by varying the distance between your thumb and index finger.
*   **Anti-Jitter Smoothing:** Custom logic that smooths coordinates to reduce hand jitter, giving you cleaner lines.
*   **Interactive Color Palette:** Select from 9 distinct colors (Purple, Blue, Green, Red, Yellow, Orange, Cyan, White, and Black/Eraser) directly from the on-screen toolbar.
*   **Fist Eraser & Full Canvas Clear:** Instantly erase selective lines or reset the entire whiteboard using smart gesture detection.

---

## 🖐️ Gesture Dictionary

| Mode | Gesture | On-Screen Behavior |
| :--- | :---: | :--- |
| **SELECT** | ✌️ **Index + Middle up** | Activates the top menu. Hover over any color block to select a brush color. |
| **DRAW** | ☝️ **Index finger up only** | Draws lines on the screen using the currently selected color. |
| **THICKNESS** | 🤏 **Thumb + Index up** | Adjusts the brush thickness dynamically based on the distance between the finger tips. |
| **ERASE** | ✊ **Fist (all fingers down)** | Activates the eraser tool. Moves the cursor around as a red eraser circle. |
| **CLEAR** | 🖐️ **All fingers up (except thumb)** | Instantly wipes the whiteboard clean to start fresh. |

---

## 📂 Project Architecture

```
Gesture-AirDrawing/
├── assets/
│   └── demo.gif            # Demo animation displaying the features in action
├── utils/
│   └── constants.py        # Project-wide constants and color configurations
├── hand_tracker.py         # Hand landmark tracking pipeline using MediaPipe
├── gesture_controller.py   # Decision-making logic to map landmarks to control modes
├── main.py                 # Core application running the OpenCV capture & rendering loop
├── requirements.txt        # Python package dependencies
├── .gitignore              # Files and directories ignored by Git
└── README.md               # Project documentation
```

---

## ⚙️ Installation & Setup

Follow these steps to run Gesture AirDrawing locally on your machine:

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/Gesture-AirDrawing.git
cd Gesture-AirDrawing
```

### 2. Create and Activate Virtual Environment (Recommended)
**On Windows:**
```powershell
python -m venv venv
.\venv\Scripts\activate
```
**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
python main.py
```

---

## 🎮 How to Use & Controls

1. **Launch the App:** Once you run `main.py`, your default webcam will open.
2. **Interactive Whiteboard Interface:**
    *   **Select Color:** Raise your **Index & Middle** fingers and hover over the colored blocks at the top of the window.
    *   **Start Drawing:** Keep only your **Index** finger raised and move it around to paint.
    *   **Adjust Size:** Raise your **Thumb and Index** fingers. Move them closer to shrink the brush, or spread them apart to make it thicker.
    *   **Erase:** Make a **Fist** (all fingers down) and hover over any drawing you want to delete.
    *   **Reset Canvas:** Raise **all fingers** (except thumb) to clear the entire whiteboard.
    *   **Keyboard Shortcuts:**
        *   Press `C` to clear the canvas.
        *   Press `Q` to quit the application safely.

---

## 👨‍💻 Meet the Developer

If you have any feedback, suggestions, or want to connect, feel free to reach out!

*   **Portfolio:** [ankit-portfolio-7d8377.netlify.app](https://ankit-portfolio-7d8377.netlify.app/)
*   **LinkedIn:** [@ankit-vishwakarma4591](https://www.linkedin.com/in/ankit-vishwakarma4591/)

---

*Made with ❤️ and Python.*
