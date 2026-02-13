<div align="center">

# 🎭 Enhancing Real-Time Facial Emotion Detection with YOLOv12 Architecture

[![Conference](https://img.shields.io/badge/ICEEI-2025-blue.svg)](https://ieeexplore.ieee.org/document/11330266)
[![Published](https://img.shields.io/badge/Status-Published-success.svg)](https://ieeexplore.ieee.org/document/11330266)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICEEI68459.2025.11330266-blue)](https://doi.org/10.1109/ICEEI68459.2025.11330266)
[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Latest-EE4C2C.svg)](https://pytorch.org/)
[![YOLO](https://img.shields.io/badge/YOLOv12-Ultralytics-00FFFF.svg)](https://github.com/ultralytics/ultralytics)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Published in:** *2025 International Conference on Electrical Engineering and Informatics (ICEEI)*  
**Conference Date:** November 13-15, 2025  
**Location:** 📍 Kuching, Malaysia  
**IEEE Xplore:** Added January 21, 2026

---

### 🌟 A Novel Approach to Real-Time Facial Emotion Recognition Using Advanced Deep Learning

</div>

---

## 📑 Table of Contents

- [🎯 Overview](#-overview)
- [📊 Key Achievements](#-key-achievements)
- [🏗️ Architecture](#️-architecture)
- [📈 Performance Comparison](#-performance-comparison)
- [🚀 Getting Started](#-getting-started)
- [💻 Installation](#-installation)
- [📂 Project Structure](#-project-structure)
- [🔬 Methodology](#-methodology)
- [📊 Dataset Details](#-dataset-details)
- [🎯 Results Highlights](#-results-highlights)
- [👥 Authors](#-authors)
- [📝 Citation](#-citation)
- [📬 Contact](#-contact)
- [📄 License](#-license)

---

## 🎯 Overview

### Abstract

Facial expression recognition (FER) plays a vital role in real-time emotion-aware systems, with applications in intelligence, healthcare, and human-computer interaction. However, ensuring both high accuracy and real-time performance remains challenging due to factors like lighting variations, occlusion, and dynamic expressions. To address this, we propose an enhanced version of the latest YOLOv12 model for real-time FER. The proposed model achieves **82.0% accuracy**, outperforming CNN-based models while ensuring fast inference and low computational cost. It accurately detects expressions even in complex scenes. With its lightweight design and high efficiency, YOLOv12n is ideal for deployment on low-power devices. Experimental results confirm its superior trade-off between accuracy and speed, highlighting its potential for adaptive, real-world, emotion-aware systems.

### 🔑 Key Highlights

- ✅ **State-of-the-art YOLOv12** architecture for emotion detection
- ✅ **Real-time processing** capability for practical applications
- ✅ **Attention mechanism** integration for improved feature extraction
- ✅ **Transfer learning** approach for enhanced model performance
- ✅ Robust performance across **varying lighting conditions**
- ✅ Comprehensive comparison with YOLOv8 and YOLOv11 models

---

## 📊 Key Achievements

| Metric | Value | Details |
|--------|-------|---------|
| 🎯 **Model Accuracy** | **82.0%** | State-of-the-art performance on FER dataset |
| 🎯 **Primary Model** | YOLOv12n | Optimized nano variant for speed and accuracy |
| 🚀 **mAP@50** | **82.0%** | Mean Average Precision at IoU threshold 0.5 |
| 🎨 **Emotion Classes** | **8 Classes** | Anger, Contempt, Disgust, Fear, Happy, Neutral, Sad, Surprise |
| 📊 **Total Images** | **5,404** | Comprehensive dataset with diverse expressions |
| 🔧 **Innovation** | Attention Mechanism | Enhanced feature extraction and context awareness |
| 📦 **Model Size** | Lightweight | Deployable on edge devices and low-power systems |

---

## 🏗️ Architecture

Our approach utilizes **YOLOv12**, the latest iteration in the YOLO family, which brings significant improvements in:

- **🧠 Attention Mechanisms**: Enhanced feature extraction through spatial and channel attention
- **⚡ Computational Efficiency**: Optimized for real-time inference
- **🎯 Detection Accuracy**: Improved precision in facial region localization
- **🔄 Transfer Learning**: Leveraging pre-trained weights for faster convergence
- **🌐 Adaptability**: Robust performance across diverse environmental conditions

### Model Evolution Comparison

```
YOLOv8 → YOLOv11 → YOLOv12
  ↓         ↓          ↓
Basic   Enhanced   Advanced
 FER      FER     Attention
                 Mechanisms
```

---

## 📈 Performance Comparison

### YOLOv12n Performance by Emotion Class

Our YOLOv12n model was trained and evaluated on 5,404 images across 8 emotion classes:

| Emotion Class | Images | Precision (P) | Recall (R) | mAP@50 | mAP@50-95 |
|---------------|--------|---------------|------------|---------|------------|
| **All (Overall)** | **5,404** | **0.737** | **0.743** | **0.820** | **0.820** |
| Anger | 712 | 0.716 | 0.764 | 0.820 | 0.820 |
| Contempt | 618 | 0.702 | 0.799 | 0.833 | 0.833 |
| Disgust | 672 | 0.704 | 0.702 | 0.791 | 0.790 |
| Fear | 622 | 0.802 | 0.686 | 0.843 | 0.842 |
| Happy | 791 | 0.868 | 0.879 | 0.850 | 0.950 |
| Neutral | 514 | 0.648 | 0.631 | 0.701 | 0.700 |
| Sad | 603 | 0.725 | 0.677 | 0.776 | 0.776 |
| Surprise | 874 | 0.734 | 0.803 | 0.849 | 0.849 |

### Accuracy Comparison with State-of-the-Art Models

| Model | Accuracy | Architecture Type |
|-------|----------|-------------------|
| **YOLOv12n [Ours]** | **82.0%** | Object Detection (YOLO) |
| VGG-16 [18] | 73.28% | CNN |
| ResNet [15] | 72.40% | CNN |
| Inception [16] | 71.60% | CNN |
| ConvNet [14] | 70.02% | CNN |
| GoogleNet [17] | 65.20% | CNN |

**Key Insight**: Our YOLOv12n model achieves **8.72% higher accuracy** than the best CNN-based model (VGG-16), demonstrating the superiority of the YOLO architecture for real-time FER tasks.

### Key Advantages of YOLOv12

- 🎯 **82.0% Accuracy**: Superior detection accuracy for facial emotions
- ⚡ **Real-time Performance**: Fast inference with low computational cost
- 🔍 **Robust**: Better handling of occlusions, lighting variations, and complex scenes
- 🧩 **Lightweight**: Ideal for deployment on low-power and edge devices
- 🏆 **Best Performance**: Outperforms all CNN-based models (ConvNet, ResNet, Inception, GoogleNet, VGG-16)
- 📊 **High mAP**: 82.0% mAP@50 with consistent performance across emotion classes

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8 or higher
CUDA-capable GPU (recommended)
8GB+ RAM
```

### Required Libraries

- **Deep Learning Framework**: PyTorch 2.0+
- **YOLO Implementation**: Ultralytics YOLOv12
- **Computer Vision**: OpenCV
- **Data Processing**: NumPy, Pandas
- **Visualization**: Matplotlib, Seaborn
- **Development**: Jupyter Notebook/Lab

---

## 💻 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/uzzal2200/Enhancing-Real-Time-Facial-Emotion-Detection-with-YOLOv12-Architecture.git
cd Enhancing-Real-Time-Facial-Emotion-Detection-with-YOLOv12-Architecture
```

### Step 2: Create Virtual Environment (Recommended)

```bash
# Using conda
conda create -n yolov12_fer python=3.8
conda activate yolov12_fer

# Or using venv
python -m venv yolov12_fer
source yolov12_fer/bin/activate  # On Windows: yolov12_fer\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install ultralytics
pip install opencv-python numpy pandas matplotlib seaborn jupyter
```

### Step 4: Verify Installation

```python
import torch
import ultralytics
from ultralytics import YOLO

print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"Ultralytics version: {ultralytics.__version__}")
```

---

## 📂 Project Structure

```
📦 Yolov12/
├── 📄 README.md                       # Project documentation (this file)
├── 📁 Code/                           # Implementation notebooks
│   ├── 📓 facial_emotion_detection_with_yolov8n_from_kaggle.ipynb
│   ├── 📓 facial_emotion_detection_with_yolov11n_from_kaggle.ipynb
│   └── 📓 facial_emotion_detection_with_yolov12n_from_kaggle.ipynb
├── 📁 Paper/                          # Research paper and supplementary materials
│   └── 📄 Enhancing_Real-Time_Facial_Emotion_Detection_with_YOLOv12_Architecture.pdf
├── 📁 Models/                         # Trained model weights (to be added)
├── 📁 Data/                           # Dataset directory (to be configured)
└── 📁 Results/                        # Output visualizations and metrics
```

---

## 🔬 Methodology

Our research follows a systematic approach to facial emotion detection:

### 1️⃣ **Data Preprocessing**
- Dataset collection and annotation
- Image normalization and augmentation
- Train/validation/test split preparation
- Class balancing techniques

### 2️⃣ **Model Architecture Design**
- YOLOv12 backbone configuration
- Attention mechanism integration
- Custom head design for emotion classification
- Anchor box optimization for facial features

### 3️⃣ **Transfer Learning Approach**
- Pre-trained weight initialization
- Progressive fine-tuning strategy
- Layer freezing and unfreezing schedule
- Learning rate scheduling

### 4️⃣ **Training Strategy**
- Hyperparameter optimization
- Loss function design (classification + localization)
- Data augmentation techniques
- Early stopping and model checkpointing

### 5️⃣ **Evaluation & Testing**
- Cross-validation approach
- Real-time performance testing
- Robustness analysis under varying conditions
- Comparison with baseline models (YOLOv8, YOLOv11)

### 6️⃣ **Deployment Optimization**
- Model quantization for edge devices
- Inference speed optimization
- Real-world scenario testing

---

## 📊 Dataset Details

### Dataset Characteristics

| Aspect | Details |
|--------|---------|
| **Source** | Kaggle Facial Expression Recognition Dataset |
| **Total Images** | **5,404** annotated images |
| **Task** | Multi-class facial emotion detection |
| **Format** | Images with bounding box annotations |
| **Number of Classes** | **8 emotion categories** |
| **Split** | Train / Validation / Test |
| **Diversity** | Various ages, ethnicities, lighting conditions, and expressions |

### Emotion Categories with Distribution

The dataset encompasses a comprehensive range of facial expressions:

| Emotion | Number of Images | Percentage |
|---------|------------------|------------|
| **Surprise** | 874 | 16.2% |
| **Happy** | 791 | 14.6% |
| **Anger** | 712 | 13.2% |
| **Disgust** | 672 | 12.4% |
| **Fear** | 622 | 11.5% |
| **Contempt** | 618 | 11.4% |
| **Sad** | 603 | 11.2% |
| **Neutral** | 514 | 9.5% |
| **Total** | **5,404** | **100%** |

### Dataset Insights

- **Balanced Distribution**: Relatively balanced across all emotion classes
- **Real-world Scenarios**: Includes challenging cases with occlusions, varying lighting, and dynamic expressions
- **Annotated**: Each image contains bounding box annotations for precise facial region localization
- **Comprehensive**: Covers the full spectrum of human emotional expressions

---

## 🎯 Results Highlights

### 🏆 Key Findings

- **✓ Superior Performance**: YOLOv12n achieved **82.0% accuracy**, the highest among all tested models
- **✓ Outperformed CNN Models**: **8.72% improvement** over VGG-16 (73.28%)
- **✓ High mAP**: **82.0% mAP@50** and **82.0% mAP@50-95** overall
- **✓ Best Class Performance**: Happy emotion achieved **95.0% mAP@50-95** (highest)
- **✓ Balanced Performance**: Consistent results across all 8 emotion classes
- **✓ Real-Time Capability**: Fast inference with low computational cost
- **✓ Attention Mechanism Impact**: Significant improvement in feature extraction quality
- **✓ Robustness**: Excellent performance across varying lighting and environmental conditions
- **✓ Lightweight Architecture**: Suitable for deployment on resource-constrained devices

### 📊 Comparative Analysis

Our YOLOv12-based approach demonstrates:

**Precision & Recall:**
- Average Precision: **73.7%** across all classes
- Average Recall: **74.3%** across all classes
- Best Precision: **86.8%** (Happy emotion)
- Best Recall: **87.9%** (Happy emotion)

**Performance Advantages:**
- Enhanced precision in detecting subtle facial expressions
- Improved recall in challenging scenarios (occlusion, lighting)
- Better generalization to unseen data
- Faster convergence during training
- Superior trade-off between accuracy and speed

### 🌐 Real-World Applicability

- **Healthcare**: Mental health monitoring and assessment
- **Education**: Student engagement analysis
- **Customer Service**: Satisfaction and sentiment analysis
- **Security**: Surveillance and behavioral analysis
- **Human-Computer Interaction**: Adaptive UI/UX systems
- **Automotive**: Driver alertness monitoring

---

## 👥 Authors

<div align="center">

| Author | Affiliation | Role |
|--------|-------------|------|
| **Humaira Helen** | Research Scholar | Co-Researcher |
| **Md. Uzzal Mia** | Pabna University of Science and Technology | Primary Researcher |
| **Ahmad Tarmizi Abdul Ghani** | Research Scholar | Co-Researcher |
| **Rinku Islam** | Research Scholar | Co-Researcher |
| **Md. Sarwar Hosain** | Research Scholar | Co-Researcher |
| **Md. Omar Faruk** | Research Scholar | Supervisor/Co-Researcher |

</div>

### Research Contributions

- **Conceptualization**: Novel YOLOv12 architecture adaptation for FER
- **Methodology**: Advanced attention mechanism integration
- **Implementation**: Comprehensive experimental framework
- **Analysis**: Performance evaluation and comparative study
- **Validation**: Real-time testing and deployment optimization

---

## 📝 Citation

If you find this work useful in your research, please consider citing:

### IEEE Format (BibTeX)

```bibtex
@INPROCEEDINGS{11330266,
  author={Helen, Humaira and Mia, Md. Uzzal and Abdul Ghani, Ahmad Tarmizi and Islam, Rinku and Hosain, Md. Sarwar and Faruk, Md. Omar},
  booktitle={2025 International Conference on Electrical Engineering and Informatics (ICEEI)}, 
  title={Enhancing Real-Time Facial Emotion Detection with YOLOv12 Architecture}, 
  year={2025},
  volume={},
  number={},
  pages={1-6},
  doi={10.1109/ICEEI68459.2025.11330266}
}
```

### IEEE Format (Text)

H. Helen, M. U. Mia, A. T. Abdul Ghani, R. Islam, M. S. Hosain and M. O. Faruk, "Enhancing Real-Time Facial Emotion Detection with YOLOv12 Architecture," *2025 International Conference on Electrical Engineering and Informatics (ICEEI)*, Kuching, Malaysia, 2025, pp. 1-6, doi: 10.1109/ICEEI68459.2025.11330266.

### APA Format

Helen, H., Mia, M. U., Abdul Ghani, A. T., Islam, R., Hosain, M. S., & Faruk, M. O. (2025). Enhancing Real-Time Facial Emotion Detection with YOLOv12 Architecture. *2025 International Conference on Electrical Engineering and Informatics (ICEEI)*, 1-6. https://doi.org/10.1109/ICEEI68459.2025.11330266

---

## 📬 Contact

<div align="center">

### 💬 Get in Touch

For questions, collaborations, or research inquiries:

📧 **Email**: [uzzal.220605@s.pust.ac.bd](mailto:uzzal.220605@s.pust.ac.bd)  
🔗 **LinkedIn**: [Md. Uzzal Mia](https://www.linkedin.com/in/md-uzzal-mia-87a3032a1)  
🐙 **GitHub**: [@uzzal2200](https://github.com/uzzal2200)  
🏛️ **Institution**: Pabna University of Science and Technology

</div>

---

## 📄 License

This project is open-source and available under the MIT License. See the [LICENSE](LICENSE) file for more details.

---

## 🙏 Acknowledgments

- **Conference**: ICEEI 2025 Organizing Committee
- **Dataset**: Kaggle Facial Expression Recognition Community
- **Framework**: Ultralytics YOLOv12 Development Team
- **Institution**: Pabna University of Science and Technology
- **Reviewers**: Anonymous reviewers for their valuable feedback

---

## 🌟 Star History

If you find this research helpful, please consider giving it a ⭐ star on GitHub!

---

<div align="center">

### 📊 Publication Metrics

[![IEEE Xplore](https://img.shields.io/badge/IEEE_Xplore-View_Paper-blue?logo=ieee)](https://ieeexplore.ieee.org/document/11330266)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FICEEI68459.2025.11330266-blue)](https://doi.org/10.1109/ICEEI68459.2025.11330266)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-Follow-00CCBB?logo=researchgate)](https://www.researchgate.net/profile/Md-Mia-143/research)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?logo=google-scholar)](https://scholar.google.com/citations?hl=en&user=YsXbn0QAAAAJ)

---

**© 2025 | Enhancing Real-Time Facial Emotion Detection with YOLOv12 Architecture**  
*Published in ICEEI 2025 | IEEE Xplore Digital Library*

**Document ID**: 11330266 | **Added to IEEE Xplore**: January 21, 2026

</div>
