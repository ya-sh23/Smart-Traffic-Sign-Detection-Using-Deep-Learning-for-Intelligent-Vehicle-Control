# Smart Traffic Sign Detection Using Deep Learning for Intelligent Vehicle Control

Traffic signs are a critical part of road safety and driver assistance. This project presents a **Deep Learning-based Traffic Sign Recognition System** using **Convolutional Neural Networks (CNNs)** for accurate and real-time detection. The system is designed to support **Autonomous Vehicles** and **Advanced Driver Assistance Systems (ADAS)** by minimizing human error and enhancing road safety.

---

## 📌 Project Overview
- **Domain**: Artificial Intelligence, Deep Learning  
- **Goal**: Build an efficient traffic sign recognition system capable of detecting and classifying 43 categories of traffic signs.  
- **Dataset**: [German Traffic Sign Recognition Benchmark (GTSRB)](https://benchmark.ini.rub.de/gtsrb_news.html) with 50,000+ labeled images.  
- **Model Performance**: Achieved **~98–99% accuracy** on the test set.  
- **Applications**:  
  - Intelligent Vehicle Control  
  - Driver Assistance Systems (ADAS)  
  - Autonomous Navigation  

---

## ⚙️ Features
- ✅ High accuracy in traffic sign classification  
- ✅ Robust against **lighting changes, occlusion, and rotations**  
- ✅ Preprocessing with **resizing, normalization, augmentation**  
- ✅ Scalable and adaptable for new datasets and regions  
- ✅ GUI support for visualizing predictions  

---

## 🛠️ Tech Stack
- **Language**: Python  
- **Libraries**: TensorFlow, Keras, NumPy, Pandas, Matplotlib, PIL  
- **Development Environment**: Anaconda, Jupyter Notebook  

---

## 📂 Project Workflow
### 1. Dataset Handling & Preprocessing
- Load dataset images from GTSRB  
- Resize all images to **30×30 pixels**  
- Normalize pixel values to range `[0,1]`  
- Apply **data augmentation** (rotation, flip, zoom, brightness adjustment)  
- One-hot encode labels  

### 2. CNN Model Training
- Convolutional & Pooling layers for feature extraction  
- Dense layers with **Dropout** to prevent overfitting  
- **Softmax activation** for multi-class classification  
- Optimizer: **Adam**, Loss: **Categorical Crossentropy**  

### 3. Prediction & Visualization
- Input: Traffic sign image  
- Output: Predicted class + confidence score  
- Visualization using **Matplotlib GUI**  

---

## 🚀 Getting Started

### Prerequisites
Install the required libraries:
```bash
- pip install tensorflow keras numpy pandas matplotlib pillow
```

---

### 📊 Results

Model Accuracy: ~98–99%

Validation Loss: Low with minimal overfitting

### Comparison with Traditional Systems:

Traditional rule-based methods (color/shape detection) perform poorly under real-world conditions.

CNN-based deep learning model adapts to new signs, environments, and real-time inputs.

### Sample Accuracy Graph
![Model Accuracy](https://github.com/ya-sh23/Smart-Traffic-Sign-Detection-Using-Deep-Learning-for-Intelligent-Vehicle-Control/blob/main/results/Model-Accuracy.png)
### Sample Loss Graph
![Model Loss](https://github.com/ya-sh23/Smart-Traffic-Sign-Detection-Using-Deep-Learning-for-Intelligent-Vehicle-Control/blob/main/results/Model-loss.png)

## 📞 Contact

For questions or suggestions, please open an issue or contact [yashpatel231203@gmail.com]
