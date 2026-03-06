# Fish Behavior Analysis – Normal vs Abnormal Detection

## Overview

This project focuses on detecting whether a fish in an aquarium is behaving normally or abnormally using a deep learning model.

Fish behavior can often indicate problems in the aquarium environment. By analyzing video frames of fish movement, this model helps identify unusual patterns that may suggest stress, illness, or environmental issues.

This model is part of the larger **FinSight – Fish Behavior Monitoring System**, which aims to use artificial intelligence to assist aquarium owners in monitoring fish health.

---

## Project Goal

The goal of this project is to automatically classify fish behavior into two categories:

* **Normal Behavior** – Typical swimming patterns and movement
* **Abnormal Behavior** – Unusual or irregular movement that may indicate a problem

Detecting abnormal behavior early can help prevent serious health issues for aquarium fish.

---

## Model Information

* **Model Type:** Convolutional Neural Network (CNN)
* **Framework:** TensorFlow / Keras
* **Input:** Image frames extracted from fish tank videos
* **Output Classes:**

  * Normal
  * Abnormal

The model analyzes multiple frames from a video and predicts whether the fish behavior is normal or abnormal.

---

## Dataset

The dataset was created by extracting frames from recorded fish tank videos.

These frames were then organized into two categories:

* **Normal** – Fish showing typical swimming behavior
* **Abnormal** – Fish showing unusual movement patterns

The dataset was split into:

* **Training Set** – Used to train the model
* **Validation Set** – Used to tune the model
* **Test Set** – Used to evaluate performance

---

## Project Structure

```
FishBehaviorAnalysis_NormalVsAbnormal

model1_normal_vs_abnormal_best.keras   # Trained model file
model1_meta.json                       # Model metadata

train_model1.py                        # Script used to train the model
predict_video_model1.py                # Script to run predictions on videos

requirements.txt                       # Required Python libraries
README.md                              # Project documentation
```

---

## Installation

### 1. Clone the repository

```
git clone https://github.com/nusha825/FishBehaviorAnalysis_NormalVsAbnormal.git
```

### 2. Go to the project folder

```
cd FishBehaviorAnalysis_NormalVsAbnormal
```

### 3. Install dependencies

```
pip install -r requirements.txt
```

---

## How the Model Works

The prediction process follows these steps:

```
Fish Tank Video
      ↓
Frame Extraction
      ↓
CNN Model
      ↓
Prediction
(Normal / Abnormal)
```

If abnormal behavior is detected, a second model can be used to determine the reason (for example, stress or hunger).

---

## Future Improvements

Some possible improvements for this project include:

* Increasing the dataset size for better accuracy
* Real-time fish monitoring using a live camera
* Integrating with aquarium sensors (temperature, oxygen levels, etc.)
* Deploying the model in a mobile or web application

---

## Author

This project was developed as part of the **FinSight – AI-based Fish Behavior Monitoring System**.
