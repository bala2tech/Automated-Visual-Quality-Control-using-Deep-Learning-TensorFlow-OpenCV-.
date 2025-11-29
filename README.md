# Automated-Visual-Quality-Control-using-Deep-Learning-TensorFlow-OpenCV
Surface Defects Detection by CNN
# 🧠 Defect Detection using Deep Learning (OpenCV + TensorFlow)

An automated **Visual Quality Control** system powered by **Convolutional Neural Networks (CNNs)** to detect manufacturing defects such as scratches, cracks, pit marks, patches, inclusions, and surface irregularities.  
This project reduces manual inspection effort by up to **30%** through AI-driven defect classification.

---

## 📊 Project Overview

**Objective:**  
Develop an end-to-end defect detection system that identifies and classifies surface defects from industrial images automatically.

**Technologies Used:**
- 🧩 TensorFlow / Keras – Deep Learning framework
- 🎥 OpenCV – Image preprocessing and visualization
- 📈 NumPy, Pandas, Matplotlib – Data and performance analysis
- 💾 Kaggle Datasets – Real-world defect image data
- 🧠 CNN (Convolutional Neural Networks) – Model architecture for classification

---

## 🧩 Dataset

Dataset sourced from **Kaggle**:  
[🔗 Metal Surface Defects Data]:kagglehub.dataset_download("balamuruganmaharajan/defect-detection-data-set")

It includes **6 defect types**:
| Class | Defect Type |
|--------|--------------|
| 0 | Cracking |
| 1 | Inclusion |
| 2 | Patches |
| 3 | Pitted Surface |
| 4 | Rolled-in Scale |
| 5 | Scratches |

To download the dataset:
```bash
!kaggle datasets download -d andrewmvd/neu-metal-surface-defects
!unzip neu-metal-surface-defects.zip -d ./data

