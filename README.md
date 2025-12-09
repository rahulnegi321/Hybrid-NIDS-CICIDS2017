# Hybrid-NIDS-CICIDS2017

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
This repository hosts a **Hybrid Network Intrusion Detection System (NIDS)** capable of detecting sophisticated cyberattacks using the **CICIDS2017** dataset. The system employs a hybrid architecture (combining feature engineering/selection with advanced classification) to achieve high accuracy while maintaining robustness against adversarial attacks and noise.

This project was developed by **Rahul Negi** for the Information Technology (Network Security) curriculum.

## 📂 Repository Structure

The project is organized into the following directories:

| Directory | Description |
| :--- | :--- |
| **`Models/`** | Contains the trained model artifacts and feature sets.<br>• `final_model.pkl`: The serialized trained hybrid model.<br>• `final_features.json`: List of selected features used for training. |
| **`Notebook/`** | Source code and documentation.<br>• `Copy_of_Untitled2.ipynb`: The Google Colab notebook containing data preprocessing, training, and evaluation code.<br>• `final_note.pdf`: Detailed project report/notes. |
| **`Results/`** | Performance visualizations and research findings.<br>• `ROC curve.jpg`, `Precision-recall curve.jpg`<br>• `confusion matrix.jpg`<br>• `Advesarial Evasion Curve.jpg` & `Noise Robustness Curve.jpg`<br>• `feature importance ranking.jpg` |

## 🚀 Key Features
* **Hybrid Architecture:** Leverages optimized feature selection (`final_features.json`) combined with a robust classifier to handle high-dimensional network traffic data.
* **Robustness Testing:** Evaluated against **Adversarial Attacks** and **Noisy Data** to ensure reliability in real-world scenarios (see `Results/` folder).
* **Comprehensive Metrics:** Performance analyzed using ROC, Precision-Recall, F1-Score, and Confusion Matrices.
* **CICIDS2017 Dataset:** Handles complex attack vectors including Brute Force, DoS, DDoS, Web Attacks, and Infiltration.

## 📊 Performance & Results

The model has been rigorously tested. Visualizations can be found in the `Results/` directory.

### 1. Classification Performance
High detection rates were achieved across various attack classes.
* **Confusion Matrix:** See `Results/confusion matrix.jpg`
* **ROC/PR Curves:** See `Results/ROC curve.jpg`

### 2. Robustness Analysis
Unlike standard NIDS, this model was stress-tested:
* **Adversarial Evasion:** Analyzed how well the model resists evasion attempts (`Results/Advesarial Evasion Curve.jpg`).
* **Noise Tolerance:** Performance stability under noisy input conditions (`Results/Noise Robustness Curve.jpg`).

## ⚙️ How to Use

### Prerequisites
* Python 3.x
* Libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn` (and `tensorflow`/`keras` if applicable).

### Loading the Model
You can load the pre-trained model and feature set directly using Python:

```python
import joblib
import json
import pandas as pd

# 1. Load the selected features
with open('Models/final_features.json', 'r') as f:
    selected_features = json.load(f)

# 2. Load the trained model
model = joblib.load('Models/final_model.pkl')

# 3. Predict on new data (Example)
# df = pd.read_csv('new_traffic_data.csv')
# X_new = df[selected_features]
# predictions = model.predict(X_new)
📜 Documentation
For a deep dive into the methodology, algorithms, and mathematical background, please refer to the documents in the repo:

📄 Notebook/final_note.pdf

📄 Results/research_latest.pdf

👤 Author
Rahul Negi

GitHub: rahulnegi321

Specialization: Network Security, NSUT.

Disclaimer: This project is for educational and research purposes using the CICIDS2017 dataset.


### Why this works:
1.  **Reflects your Screenshots:** It specifically lists `final_features.json`, `final_model.pkl`, and the specific graphs like "Adversarial Evasion" which are unique to your project.
2.  **Professional Structure:** It uses standard badges and tables to look official.
3.  **Context Aware:** It knows your name (Rahul Negi) and context (NSUT/Network Security) from our previous conversation, making it personal to you.

For context on why evaluating NIDS on datasets like CICIDS2017 is critical (and where many datasets fail), this video is a helpful reference:
[Error Prevalence in NIDS datasets](https://www.youtube.com/watch?v=sJvZKhw3lYo)

This video explains common pitfalls in NIDS datasets, reinforcing the value of your robust testing approach.


http://googleusercontent.com/youtube_content/2
