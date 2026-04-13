# 🧍 Hybrid Person Re-Identification System

### Multi-Dataset Deep Learning Framework for Surveillance Environments

---

## 📌 Project Overview

This project presents a **Hybrid Person Re-Identification (Re-ID) System** designed to identify the same individual across multiple **non-overlapping camera views** in surveillance environments.

Person Re-Identification is a challenging computer vision task due to variations in:

* Camera angles
* Lighting conditions
* Human pose
* Occlusions
* Clothing appearance

To address these challenges, this project implements a **Hybrid Deep Learning Architecture** combining **OSNet** and **RSNet** networks to extract both **texture-level** and **structural-level** features.

The system enables **cross-camera identity matching** and supports real-world applications such as:

* CCTV Surveillance
* Smart City Monitoring
* Security Tracking Systems
* Airport and Mall Monitoring

---

## 🎯 Problem Statement

Person Re-Identification (Re-ID) involves identifying the same individual across multiple cameras, even when their appearance changes significantly.

Traditional systems struggle with:

* Cross-camera variation
* Dataset-specific learning
* Poor generalization
* High computational requirements

This project proposes a **multi-dataset fusion framework** to improve real-world performance and generalization.

---

## 🧠 Proposed Methodology

This system introduces a **Hybrid OSNet + RSNet architecture** to improve person recognition performance.

### 🔹 OSNet (Omni-Scale Network)

Used for:

* Multi-scale feature extraction
* Capturing fine-grained texture details
* Learning clothing and appearance patterns

### 🔹 RSNet (Relation Spatial Network)

Used for:

* Modeling structural relationships
* Learning body-part spatial dependencies
* Capturing human body geometry

### 🔹 Hybrid Architecture Workflow

1. Input person image
2. Process image through **OSNet branch**
3. Process image through **RSNet branch**
4. Extract 512-dimensional feature vectors from each branch
5. Combine into **1024-dimensional embedding**
6. Compare embeddings using cosine similarity
7. Retrieve top matching identities

---

## 📊 Training Configuration

The model is trained using a **multi-dataset fusion strategy** to improve generalization.

### Datasets Used:

* Market-1501
* DukeMTMC-reID
* CUHK03
* LAST Dataset

### Dataset Statistics:

* **Total Images:** ~282,572
* **Total Identities:** ~8,263
* **Multi-camera surveillance images**

---

## ⚙️ Loss Functions Used

The system uses a **Triple-Loss Framework**:

### 1️⃣ SubCenter ArcFace Loss

Used for:

* Improving class separation
* Handling multiple identity appearances

### 2️⃣ Triplet Loss

Used for:

* Reducing intra-class distance
* Increasing inter-class separation

### 3️⃣ Center Loss

Used for:

* Stabilizing feature learning
* Improving embedding consistency

---

## 🧮 Model Performance

| Metric                       | Value      |
| ---------------------------- | ---------- |
| Rank-1 Accuracy              | **~80.5%** |
| Rank-5 Accuracy              | **~89.8%** |
| Rank-10 Accuracy             | **~93.1%** |
| Mean Average Precision (mAP) | **~45.4%** |

These results demonstrate strong cross-dataset performance and real-world applicability.

---

## 🖥️ System Interface (SmartTrace UI)

This project includes a **SmartTrace visualization interface**, allowing users to:

* Upload a query image
* Search across gallery images
* Retrieve top matching identities
* View ranked results
* Display similarity confidence

The system returns:

* **Top-1 Match**
* **Top-5 Candidates**
* **Confidence Scores**

---

## 📂 Project Structure

```bash
hybrid-person-reidentification-system/

│
├── person-reid.combinedipynb.ipynb   # Main training notebook
├── osnet_x0_75_BEST.pth              # Trained model weights
├── smarttrace_demo.html              # Main UI demo
├── person reid demooooo.html         # Secondary UI
│
├── vis_train_val_split.png           # Dataset visualization
├── vis_predictions_Train.png         # Train predictions
├── vis_predictions_Validation.png    # Validation predictions
├── vis_predictions_Test.png          # Test predictions
│
└── README.md
```

---

## 🔍 Key Features

✔ Hybrid OSNet + RSNet architecture
✔ Multi-dataset training pipeline
✔ Cross-camera identity matching
✔ Deep metric learning framework
✔ High-dimensional feature embeddings
✔ Real-time search visualization
✔ Production-ready surveillance design

---

## 📈 Applications

This system can be used in:

* Smart surveillance systems
* Airport passenger tracking
* Retail security analytics
* Criminal identification systems
* Smart city monitoring
* Public safety applications

---

## 🚀 Future Improvements

* Deploy model as REST API
* Integrate real-time CCTV streaming
* Add distributed inference pipeline
* Improve Rank-1 accuracy (>85%)
* Deploy on edge devices

---

## 👨‍💻 Developers

**Sai Snehith P V**
**Sharanmithra S M**

Department of Computing Technologies
School of Computing
SRM Institute of Science and Technology

---

## 📌 Conclusion

This project demonstrates how hybrid deep learning architectures and multi-dataset training strategies can significantly improve person re-identification performance.

By combining **texture-based** and **structural-based** features, the system achieves reliable identity matching across complex surveillance environments, making it suitable for real-world security applications.
