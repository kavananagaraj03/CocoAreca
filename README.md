# 🌴 Plant Disease Detection Using Deep Learning (Coconut & Areca)

## 📌 Project Overview

This project focuses on detecting diseases in **Coconut** and **Areca** plants using **Deep Learning** techniques. A **Convolutional Neural Network (CNN)** model was trained on a labeled image dataset to classify healthy and diseased plant parts with high accuracy. The system aims to assist farmers and agricultural professionals in early disease detection and decision-making.
---
## 🎯 Objectives

* Build an accurate image classification model for plant disease detection.
* Support multiple disease categories across Coconut and Areca plants.
* Provide visual predictions and performance evaluation.
* Improve agricultural productivity through early diagnosis.

---

## 🗂️ Dataset

The dataset contains labeled images of:

* **Leaves**
* **Trunks**
* **Nuts**
* **Diseased & Healthy samples**

### 📁 Dataset Sample

![Dataset Sample](https://github.com/user-attachments/assets/d3beb46a-98a0-46c2-9c0b-ef2d97d23710)

### 📁 Sample Classes

| Class | Description               |
| ----- | ------------------------- |
| 0     | Gray Leaf Spot            |
| 1     | Stem Bleeding             |
| 2     | Leaf Rot                  |
| 3     | Bud Root Dropping         |
| 4     | Bud Rot                   |
| 5     | Stem Cracking             |
| 6     | Yellow Leaf Disease       |
| 7     | Healthy Leaf              |
| 8     | Mahali Koleroga           |
| 9     | Bud Borer                 |
| 10    | Stem Bleeding (duplicate) |
| 11    | Healthy Foot              |
| 12    | Healthy Trunk             |
| 13    | Healthy Nut               |

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow / Keras**
* **NumPy**
* **Matplotlib**
* **OpenCV**
* **Flask** (for deployment, if applicable)

---

## 🧠 Model Architecture

* Input Layer: Image size normalization
* Convolution + ReLU Layers
* MaxPooling Layers
* Flatten Layer
* Dense Fully Connected Layers
* Softmax Output Layer (14 classes)

---

## 📊 Training Performance

### 🔹 Training Accuracy & Loss Graph

![Training Graph](https://github.com/user-attachments/assets/dac76eb3-274e-48f4-a5f5-2b9635b7b002)

* Accuracy and loss curves show **stable convergence**.
* Training and validation accuracy improved steadily over epochs.
* Minimal overfitting observed.

---

## 🧪 Testing Results

### 🔹 Test Prediction Output Screenshots

![Result Screenshot 1](https://github.com/user-attachments/assets/1d65c078-d1ee-4d6d-bc7e-88c156e1b1a3)
![Result Screenshot 2](https://github.com/user-attachments/assets/db2b46c6-2494-4a9a-8241-c3fb4ee9ba17)
![Result Screenshot 3](https://github.com/user-attachments/assets/d59a4db9-295f-4246-be23-b5d52fcd3954)
![Result Screenshot 4](https://github.com/user-attachments/assets/bf5c0d74-85f4-42ac-9549-78d6eaa3f779)

### 🔹 Testing Summary

![Testing Summary](https://github.com/user-attachments/assets/fda1152f-b76c-43bb-8439-12987db6f60f)

* Model successfully predicts plant diseases from unseen test images.
* Outputs include predicted class and confidence score.

---

## 🖼️ Sample Output

| Input Image | Predicted Disease | Confidence |
| ----------- | ----------------- | ---------- |
| Leaf Image  | Gray Leaf Spot    | 98.12%     |
| Nut Image   | Healthy Nut       | 99.01%     |

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/plant-disease-detection.git
cd plant-disease-detection
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Train the Model

```bash
python train.py
```

### 4️⃣ Test the Model

```bash
python test.py
```

---

## 📁 Project Structure

```
├── dataset/
│   ├── train/
│   ├── test/
├── model/
│   └── cnn_model.h5
├── train.py
├── test.py
├── utils.py
├── requirements.txt
└── README.md
```

---

## 🌱 Future Enhancements

* Integrate mobile app interface (Flutter)
* Add real-time camera-based detection
* Expand dataset to other crops
* Deploy on cloud using Docker & Kubernetes

---

## 👩‍💻 Author

Kavanagh Nagaraj

