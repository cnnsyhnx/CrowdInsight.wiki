# 🧪 Testing

Unit tests live in the `tests/` folder.

## 🧪 Run Tests

```bash
python -m unittest discover tests/
```

## 📁 Sample Test File

```python
# tests/test_detector.py

import unittest
from crowdinsight.detector import ObjectDetector

class TestObjectDetector(unittest.TestCase):
    def setUp(self):
        self.detector = ObjectDetector()

    def test_image_detection(self):
        result = self.detector.detect("images/test1.jpg")
        self.assertIsInstance(result, dict)
```
