# 🌿 Seeing Through the Leaves — Lightweight Custom CNN for Plant Disease Recognition

A five-block CNN trained **entirely from scratch** (no pretrained weights) on the PlantVillage benchmark, achieving **96.2% test accuracy** across 38 disease categories — within 0.8% of EfficientNetB4 while using 58% fewer parameters.

> Gawar, A. & Kumar, A. — *School of Computer Applications, Lovely Professional University, Jalandhar, Punjab, India*  
> Presented at ICEPTM 2026 — Paper #311

---

## 📋 Overview

Most plant disease recognition systems rely on ImageNet-pretrained networks, making them impractical for low-cost IoT devices and smartphones used in the field. This project demonstrates that a carefully designed from-scratch CNN can rival large pretrained models with far fewer parameters and zero borrowed weights.

---

## 🏆 Key Results

| Metric             | Score   |
|--------------------|---------|
| Test Accuracy      | 96.2%   |
| Macro Precision    | 95.8%   |
| Macro Recall       | 95.4%   |
| Macro F1-Score     | 95.6%   |
| Test Loss          | 0.142   |
| Total Parameters   | ~8.1 M  |
| Pretrained Weights | ❌ None |

---

## 📊 Benchmark Comparison

| Model                  | Accuracy | Parameters | Pretrained |
|------------------------|----------|------------|------------|
| SVM + GLCM             | 78.0%    | —          | No         |
| Random Forest          | 82.0%    | —          | No         |
| Basic 3-Block CNN      | 85.0%    | 1.2 M      | No         |
| VGG-16                 | 93.0%    | 138.0 M    | Yes        |
| MobileNetV2            | 94.0%    | 3.4 M      | Yes        |
| ResNet-50              | 95.7%    | 25.6 M     | Yes        |
| InceptionV3            | 96.0%    | 23.9 M     | Yes        |
| **Ours (Scratch CNN)** | **96.2%**| **8.1 M**  | **No**     |
| EfficientNetB4         | 97.0%    | 19.3 M     | Yes        |

---

## 🧠 Architecture

A VGG-style five-block CNN with three key upgrades:

- **Batch Normalization** after every convolutional layer
- **Progressive Dropout** (p = 0.25 → 0.50) increasing with depth
- **Global Average Pooling (GAP)** at the bottleneck (64× parameter reduction vs. flatten)

```
Input 128×128×3
  └─ Block 1: Conv32  × 2 → MaxPool → Dropout(0.25)
  └─ Block 2: Conv64  × 2 → MaxPool → Dropout(0.25)
  └─ Block 3: Conv128 × 2 → MaxPool → Dropout(0.30)
  └─ Block 4: Conv256 × 2 → MaxPool → Dropout(0.30)
  └─ Block 5: Conv512 × 2 → GAP    → Dropout(0.40)
  └─ Dense(512) → BN → Dropout(0.50)
  └─ Dense(256) → BN → Dropout(0.40)
  └─ Output: 38 classes (Softmax)
```

---

## 📦 Dataset

**PlantVillage** — 54,306 RGB leaf images across 38 disease classes and 14 crop species.

| Split      | Images |
|------------|--------|
| Training   | 43,444 |
| Validation | 5,430  |
| Test       | 5,432  |

Crops include: tomato, potato, corn, apple, grape, pepper, peach, cherry, strawberry, squash, soybean, blueberry, orange, and raspberry.

---

## ⚙️ Training Setup

| Hyperparameter      | Value                          |
|---------------------|--------------------------------|
| Input Size          | 128 × 128 × 3                  |
| Batch Size          | 32                             |
| Optimizer           | Adam                           |
| Initial LR          | 1 × 10⁻³                      |
| LR Schedule         | Cosine Decay with Warm Restarts|
| Loss Function       | Sparse Categorical Cross-Entropy|
| Early Stopping      | patience = 10                  |
| Framework           | TensorFlow 2.x / Keras         |
| Training Epochs     | 52 (stopped early at best ep. 49) |

**Online Augmentations:** random flips, brightness jitter (±0.2), contrast scaling, saturation scaling, random 90° rotations.

---

## 🚀 Deployment Scenarios

- 📱 **Mobile App** — Converts to TensorFlow Lite, fits under 50 MB for offline village use
- 🚁 **Drone Survey** — Runs at 30+ fps on Jetson Nano for GPS-tagged disease heatmaps
- 🌡️ **IoT Greenhouse** — Sub-second inference on Raspberry Pi 4 + Pi Camera
- 🏛️ **Government Early-Warning** — Aggregated outbreak data for regional disease tracking
- 📋 **Crop Insurance** — Timestamped automated classifications for damage claims

---

## 🔮 Future Work

- Upgrade input resolution to 224×224 to reduce Late/Early Blight confusion
- Integrate Grad-CAM visualizations for agronomist interpretability
- Explore Vision Transformer hybrid architectures from scratch
- Real-world field trials on Raspberry Pi under variable lighting
- Add disease severity grading (beyond binary healthy/diseased)

---

## 📄 Citation

```bibtex
@inproceedings{gawar2026seeing,
  title     = {Seeing Through the Leaves: A Lightweight Custom CNN Trained From Scratch for Real-World Plant Disease Recognition},
  author    = {Gawar, Aman and Kumar, Ankit},
  booktitle = {Proceedings of ICEPTM 2026},
  year      = {2026},
  note      = {Paper 311},
  institution = {Lovely Professional University, Jalandhar, Punjab, India}
}
```

---

## 🙏 Acknowledgements

Thanks to the Department of Computer Science Engineering at Lovely Professional University for their support, resources, and mentorship throughout this project.

---

*Made with 🌱 for affordable, transparent, and edge-deployable agricultural AI.*
