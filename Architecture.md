# 🧱 Architecture

CrowdInsight is modular, easy to extend, and ready for both real-time and offline use.

## 🔄 Flow

1. **Input**: Image/video frame
2. **Detection**: YOLOv8 detects objects
3. **Face Crop**: Cropped head regions passed to DeepFace
4. **Analysis**: Emotion, gender, and age estimated
5. **Output**: JSON generated and saved

## 📂 Structure

```
CrowdInsight/
├── crowdinsight/
│   ├── detector.py       # Core detection logic
│   └── utils.py          # Drawing, formatting helpers
├── tests/                # Unit tests
├── images/               # Sample input images
├── outputs/              # JSON results
├── run.py                # CLI runner
└── requirements.txt
```

## 🧠 Models

- YOLOv8 for object detection
- DeepFace (VGG-Face or Facenet) for demographics
