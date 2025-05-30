# 📤 Outputs

CrowdInsight produces clean, structured JSON outputs.

## 🧾 Sample Output

```json
{
  "image": "image-1.png",
  "detections": [
    {
      "label": "person",
      "confidence": 0.91,
      "bbox": [324, 257, 511, 1050],
      "age": "25-32",
      "gender": "Man",
      "emotion": "happy"
    }
  ]
}
```

## 🗂️ Output Fields

- `label`: Detected object (e.g., "person", "dog", "bag")
- `confidence`: Detection probability
- `bbox`: Bounding box coordinates
- `age`, `gender`, `emotion`: Only for people

## 📍 Output Folder

All JSON results are saved to `/outputs/`.
