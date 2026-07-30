# Real-Time Facial Features & Expression Tracker

A computer vision application built using Python and OpenCV that captures real-time video feeds to detect human faces, eyes, and active smiles simultaneously using optimized Cascade Classifiers.

## 🚀 Features
* **Live Video Streaming:** Interfaces directly with native or external webcams.
* **Region of Interest (ROI) Isolation:** Dynamically targets and crops the facial zone to run internal checks, saving processing power.
* **Component Tracking:** Flags active states like "Eye Detected" and "Smiling" on a dynamic display overlay.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Core Library:** OpenCV (`cv2`)
* **Models:** Haar Cascade Classifiers (`frontalface`, `eye`, `smile`)

## 📋 How To Run
1. Clone the repository.
2. Ensure you have the XML cascade files inside a folder named `Face Recognition System`.
3. Run the script:
   ```bash
   python main.py
   ```
4. Press **'q'** on your keyboard to exit the window feed safely.
