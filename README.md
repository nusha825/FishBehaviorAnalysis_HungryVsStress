# Fish Behavior Analysis – Hungry vs Stress Detection

## Overview

This project focuses on identifying the possible reason behind abnormal fish behavior in an aquarium. When fish show unusual movement patterns, it can often indicate either hunger or stress. This model is designed to classify abnormal fish behavior into these two categories.

The model analyzes frames extracted from fish tank videos and predicts whether the fish is likely **hungry** or **stressed** based on its movement patterns.

This model is part of the **FinSight – Fish Behavior Monitoring System**, where Model 1 first detects abnormal behavior, and Model 2 identifies the underlying cause.

---

## Project Goal

The objective of this project is to automatically classify abnormal fish behavior into:

* **Hungry** – Fish actively searching for food or showing feeding behavior
* **Stress** – Fish showing irregular or restless movement that may indicate discomfort or environmental issues

Understanding the reason behind abnormal behavior can help aquarium owners take appropriate action quickly.

---

## Model Information

* **Model Type:** Convolutional Neural Network (CNN)
* **Framework:** TensorFlow / Keras
* **Input:** Image frames extracted from fish tank videos
* **Output Classes:**

  * Hungry
  * Stress

The model processes multiple frames from a video and predicts which behavior category is more likely.

---

## Dataset

The dataset was created by extracting frames from fish tank videos where the fish displayed abnormal behavior.

Frames were grouped into two classes:

* **Hungry** – Fish behavior observed when searching for food
* **Stress** – Fish behavior observed during stressful conditions

The dataset was divided into:

* **Training Set**
* **Validation Set**
* **Test Set**

To avoid data leakage, frames from the same video were kept within the same split.

---

## Project Structure

```id="9dx41l"
FishBehaviorAnalysis_HungryVsStress

model2_stress_vs_hungry_best.keras     # Trained model file
model2_meta.json                       # Model metadata

train_model2.py                        # Model training script
predict_video_model2.py                # Video prediction script

requirements.txt                       # Required Python libraries
README.md                              # Project documentation
```

---

## Installation

### 1. Clone the repository

```id="7y3k4p"
git clone https://github.com/nusha825/FishBehaviorAnalysis_HungryVsStress.git
```

### 2. Navigate to the project folder

```id="ut3yod"
cd FishBehaviorAnalysis_HungryVsStress
```

### 3. Install dependencies

```id="f8ti2j"
pip install -r requirements.txt
```

---

## How the Model Works

The behavior detection process works as follows:

```id="q15xys"
Fish Tank Video
      ↓
Frame Extraction
      ↓
CNN Model
      ↓
Prediction
(Hungry / Stress)
```

In the complete FinSight system:

1. **Model 1** detects Normal vs Abnormal behavior
2. **Model 2** identifies the reason for abnormal behavior (Hungry or Stress)

---

## Future Improvements

Possible improvements for this project include:

* Expanding the dataset with more fish behavior examples
* Improving classification accuracy with deeper neural networks
* Real-time fish monitoring using a camera feed
* Integration with a mobile monitoring application

---

## Author

This project was developed as part of the **FinSight – AI-based Fish Behavior Monitoring System**.
