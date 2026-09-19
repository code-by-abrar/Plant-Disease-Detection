# 🌿 AgroDoc AI — Automated Plant Leaf Disease Diagnosis System

<div align="center">

[![Deep Learning](https://img.shields.io/badge/Deep%20Learning-YOLO-blue.svg?style=for-the-badge)](https://pytorch.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-Computer%20Vision-EE4C2C.svg?style=for-the-badge&logo=pytorch)](https://pytorch.org)
[![AgriTech](https://img.shields.io/badge/AgriTech-Crop%20Protection-4CAF50.svg?style=for-the-badge)](https://github.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

**Deep learning diagnostic model enabling farmers and agronomists to instantly identify foliar diseases, fungal lesions, and nutrient deficiencies from leaf photos.**

</div>

---

## 📌 Overview

Crop diseases destroy up to 40% of agricultural yields annually. **AgroDoc AI** democratizes plant pathology by analyzing leaf photographs, categorizing disease strains, and pinpointing damaged tissue with high confidence.

---

## 🎯 Supported Diagnostic Capabilities

- 🍂 Early and late fungal blight
- 🦠 Bacterial leaf spot & mosaic viruses
- 🧪 Nutrient deficiency discoloration (Chlorosis)
- 🐛 Pest damage and leaf perforation

---

## 🛠️ Quick Start

1. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Diagnose Leaf Image**:
   ```bash
   python detect.py --weights model/best.pt --source Output_image1.jpg
   ```

---

## 📂 Repository Contents

- `model/best.pt`: Trained neural network weights
- `Output_image1-4.jpg`: Sample validation test images
- `detect.py`: Inference execution script

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.
