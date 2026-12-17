# 🧠 Brain Tumour Detection Using Deep Learning

## 📌 Project Overview

This project focuses on detecting and classifying brain tumors from MRI images using Deep Learning and Convolutional Neural Networks (CNN).

It includes two approaches:

1. **Binary Classification** – Predicts whether a brain tumor is present or not.
2. **Multi-Class Classification** – Identifies the brain tumor category from the classes used during model training.

The main goal is to explore AI-powered medical image analysis using Deep Learning techniques.

## 🎯 Project Objectives

- Detect brain tumors from MRI images.
- Classify MRI images into multiple categories.
- Build CNN-based image classification models.
- Understand medical image preprocessing and prediction.
- Develop AI solutions for medical image analysis.

## 🧠 Project Modules

### 1. Binary Classification

- **Purpose:** Brain Tumor Detection
- **Input:** Brain MRI Image
- **Output:** Tumor / No Tumor
- **Model:** CNN
- **Format:** `.h5`

### 2. Multi-Class Classification

- **Purpose:** Brain Tumor Category Classification
- **Input Shape:** 224 × 224 × 3
- **Output:** 4 Classes
- **Model:** CNN
- **Loss Function:** Categorical Crossentropy
- **Format:** `.h5`

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- Convolutional Neural Network (CNN)
- NumPy
- Matplotlib
- Google Colab
- Hugging Face
- GitHub

## ⚙️ Working Process

1. Collect brain MRI image datasets.
2. Preprocess and resize images.
3. Train CNN models using TensorFlow and Keras.
4. Evaluate the trained models.
5. Save trained models in `.h5` format.
6. Upload MRI images for prediction.
7. Display the classification results.

## 🚀 Installation

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
pip install tensorflow numpy matplotlib pillow
```

## 📂 Project Structure

```text
Brain-Tumour-Detection/
│
├── Binary_Classification/
│   ├── model.h5
│   └── notebook.ipynb
│
├── Multi_Class_Classification/
│   ├── model.h5
│   └── notebook.ipynb
│
├── test_images/
├── requirements.txt
└── README.md
```

## 🔮 Future Enhancements

- Develop an interactive web application.
- Integrate patient information.
- Generate downloadable PDF reports.
- Add live camera image capture.
- Improve model performance using larger datasets.
- Deploy models using Hugging Face.

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis or treatment.



**Project Domain:** Artificial Intelligence & Deep Learning

