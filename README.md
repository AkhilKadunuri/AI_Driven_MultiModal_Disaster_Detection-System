# 🌍 Multi-Modal Disaster Detection System

An AI-powered disaster detection system that combines **Computer Vision**, **Natural Language Processing**, and **Sensor Data Analysis** to identify different types of natural disasters.

The system integrates multiple machine learning models to improve disaster prediction by analyzing images, textual information, and environmental sensor readings.

---

## 🚀 Features

- 🖼️ Detect disasters from images using a Convolutional Neural Network (CNN)
- 📝 Classify disaster-related text using TF-IDF and Support Vector Machine (SVM)
- 🌡️ Predict disasters from environmental sensor data
- 🤖 Multi-model AI architecture
- 📊 Separate training pipelines for each model
- 💾 Saved trained models for deployment
- 📈 Easy to extend with additional disaster categories

---

## 🏗️ Project Architecture

```
                +------------------+
                |    User Input    |
                +------------------+
                    /     |      \
                   /      |       \
              Image     Text    Sensor Data
                 |         |          |
        CNN Model   TF-IDF + SVM   Random Forest
                 \        |         /
                  \       |        /
                 Disaster Prediction
```

---

## 🧠 Machine Learning Models

### 1️⃣ Image Classification

- TensorFlow
- Keras
- CNN Architecture
- ImageDataGenerator
- Softmax Classification

Used for detecting disasters from images.

---

### 2️⃣ Text Classification

- TF-IDF Vectorization
- Linear Support Vector Machine (LinearSVC)
- NLP preprocessing
- Bigram support

Used for classifying disaster-related textual reports.

---

### 3️⃣ Sensor Data Prediction

Input Features:

- Temperature
- Rainfall
- Humidity
- Water Level

Algorithm:

- Random Forest Classifier

Used for predicting disasters based on environmental conditions.

---

## 🛠 Tech Stack

### Programming Language

- Python 3.10

### Machine Learning

- TensorFlow
- Scikit-learn

### Data Processing

- Pandas
- NumPy

### Model Persistence

- Joblib
- JSON

### Dataset Format

- Excel (.xlsx)
- Image folders

---

## 📂 Project Structure

```
project/
│
├── backend/
│   ├── models/
│   ├── app.py
│   └── ...
│
├── data/
│   ├── images_local/
│   ├── sensor_data.xlsx
│   └── text_related_data.xlsx
│
├── train_image_model.py
├── train_sensor_model.py
├── train_text_model.py
│
├── requirements.txt
├── runtime.txt
└── README.md
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Multi-Modal-Disaster-Detection.git
```

Move into the project

```bash
cd Multi-Modal-Disaster-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Training the Models

Train Image Model

```bash
python train_image_model.py
```

Train Sensor Model

```bash
python train_sensor_model.py
```

Train Text Model

```bash
python train_text_model.py
```

---

## 📊 Datasets

The project uses three datasets:

- Image Dataset
- Sensor Dataset
- Disaster Text Dataset

The datasets are used independently for training each AI model.

---

## 📈 Future Improvements

- Real-time disaster prediction
- Live weather API integration
- Satellite image analysis
- Mobile application
- Cloud deployment
- Deep Learning model optimization
- IoT sensor integration

---

## 👨‍💻 Author

**Akhil Kadunuri**

Recent B.Tech Graduate

Skills:

- Python
- Machine Learning
- Artificial Intelligence
- Flask
- SQL
- TensorFlow
- Scikit-learn
- Data Analytics

LinkedIn: *https://www.linkedin.com/in/akhilkadunuri/*

GitHub: *https://github.com/AkhilKadunuri*

---

## 📄 License

This project is developed for educational, research, and portfolio purposes.
