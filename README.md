# Real-Time Sign Language Detector (ASL A / B / C)

A real-time **American Sign Language (ASL)** hand-gesture recognition system built with **OpenCV, cvzone, MediaPipe Hand Tracking, and a trained Keras CNN model** (`Model/keras_model.h5`).

---

## How It Works
1. **Hand Detection & Cropping:** Detects the user's hand in real time and extracts a normalized 300x300 centered white-canvas crop preserving aspect ratio.
2. **Dataset Collection (`data_collection.py`):** Captures and saves standardized training samples for each sign class (`A`, `B`, `C`).
3. **Live Classification (`testing.py`):** Feeds the normalized hand image into the Keras CNN classifier and renders the predicted letter above the bounding box in real time.

---

## Project Structure
```text
sign-language-detector/
├── data_collection.py         # Interactive webcam sample capture tool
├── testing.py                 # Real-time sign language inference
├── Model/
│   ├── keras_model.h5         # Trained Keras classification model
│   └── labels.txt             # Class labels (A, B, C)
└── requirements.txt
```

---

## Quick Start
```bash
pip install -r requirements.txt
python testing.py
```

---

## Author
**Mohamed Ahmed Hemida** — Mechatronics Engineering  
- GitHub: [@mhemida0](https://github.com/mhemida0)  
- LinkedIn: [linkedin.com/in/mhemida0](https://www.linkedin.com/in/mhemida0/)
