# README.md

# 🛡️ VerityIQ

### Behavioral Reputation-Based Fake Review Detection using Explainable Machine Learning

An AI-powered fraud intelligence system that detects suspicious online reviews using **reviewer reputation**, **behavioral analytics**, and **Explainable AI (SHAP)**. The project demonstrates an end-to-end machine learning workflow—from data preprocessing and feature engineering to model deployment through an interactive Streamlit dashboard.

---

## 🚀 Overview

Fake reviews undermine trust in online platforms by manipulating ratings and influencing customer decisions. Rather than relying solely on review text, **VerityIQ** focuses on **behavioral and reputation-based signals** to identify suspicious reviewers and provide transparent explanations for every prediction.

### ✨ Key Highlights

* 🧠 Behavioral reputation-based fake review detection
* 📊 Validation-based threshold optimization
* 🔍 Explainable AI using SHAP
* 🌲 Tuned Random Forest classifier
* 📈 Interactive Streamlit dashboard
* ⚖️ Human-readable investigation evidence
* 📋 Modular and production-inspired project structure


---

# 🎯 Problem Statement

Most fake review detection systems either:

* rely heavily on review text,
* use unrealistic handcrafted fraud rules,
* suffer from data leakage,
* provide little explanation for their predictions.

**VerityIQ** addresses these issues by building an explainable behavioral fraud detection system using reviewer reputation, activity history, engagement signals, and validation-based model optimization.

---

# 🏗️ System Architecture

```text
                User Input
                     │
                     ▼
          Feature Engineering
                     │
                     ▼
        Tuned Random Forest Model
                     │
                     ▼
          Fraud Probability Score
                     │
          Threshold Engine (0.35)
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
     Risk Verdict         SHAP Explainer
          │                     │
          └──────────┬──────────┘
                     ▼
            VerityIQ Dashboard
```

---

# ⚙️ Machine Learning Pipeline

```text
Raw Yelp Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Model Training
        │
        ▼
Cross Validation
        │
        ▼
Hyperparameter Tuning
        │
        ▼
Validation Threshold Optimization
        │
        ▼
Explainability using SHAP
        │
        ▼
Interactive Streamlit Dashboard
```

---

# 📂 Dataset

**Dataset:** Yelp Fake Review Dataset

The dataset contains reviewer metadata and behavioral information rather than relying only on review text.

### Target Variable

```text
flagged
```

---

# ⚙️ Feature Engineering

The project creates several behavioral features used during both training and inference through a shared feature engineering module.

### Reviewer Reputation

* reviewer_social_reach
* reviewer_helpfulness_ratio
* reviewer_engagement_ratio
* reviewer_activity_level

### Behavioral Signals

* rating_deviation
* reviewer_account_age_days

### Lightweight Text Signal

* review_word_count

A shared feature engineering module ensures **training and inference remain consistent**.

---

# 🔒 Leakage Prevention

A key objective of this project was preventing unrealistic model performance.

Measures implemented:

* Validation-based threshold selection
* No handcrafted fraud scores
* No target leakage
* No deterministic fraud rules
* Shared feature engineering pipeline
* Consistent preprocessing between training and deployment

---

# 🤖 Models Evaluated

| Model               | Purpose                    |
| ------------------- | -------------------------- |
| Logistic Regression | Baseline linear classifier |
| Random Forest       | Ensemble learning          |
| Tuned Random Forest | Final deployed model       |
| XGBoost             | Performance comparison     |

---

# 🏆 Final Model

**Tuned Random Forest + Validation Threshold (0.35)**

| Metric    |      Score |
| --------- | ---------: |
| Accuracy  | **88.96%** |
| Precision | **83.93%** |
| Recall    | **97.01%** |
| F1 Score  | **90.00%** |
| ROC-AUC   | **94.88%** |
| PR-AUC    | **93.46%** |

### Why a 0.35 Threshold?

Instead of using the default 0.50 cutoff, the threshold was selected using a **validation split** to maximize fraud detection while avoiding test-set leakage.

---

# 📊 Model Comparison

| Model                     |   Accuracy |  Precision |     Recall |         F1 |    ROC-AUC |     PR-AUC |
| ------------------------- | ---------: | ---------: | ---------: | ---------: | ---------: | ---------: |
| Baseline Random Forest    |     88.57% |     87.11% |     90.37% |     88.71% |     95.55% |          — |
| Tuned Random Forest       |     88.88% |     87.38% |     91.50% |     89.39% |     94.88% |     93.46% |
| Tuned RF + Threshold 0.35 | **88.96%** | **83.93%** | **97.01%** | **90.00%** | **94.88%** | **93.46%** |
| XGBoost                   |     89.13% |     87.10% |     92.45% |     89.69% |     95.07% |     93.93% |

---

# 📈 Cross Validation

5-fold Stratified Cross Validation confirmed stable model performance.

| Metric    |   Mean |
| --------- | -----: |
| Accuracy  | 88.98% |
| Precision | 87.15% |
| Recall    | 91.31% |
| F1 Score  | 89.17% |
| ROC-AUC   | 95.10% |

---

# 🧠 Explainable AI

The project integrates **SHAP (SHapley Additive Explanations)** to explain every prediction.

It provides:

* Global feature importance
* Local prediction explanations
* Feature contribution visualization
* Human-readable investigation evidence

Example:

> Low reviewer helpfulness and weak social reach increased the predicted probability of a fake review.

---

# 🖥️ VerityIQ Dashboard

The Streamlit application provides:

* 📥 Case intake panel
* 🚨 Risk verdict
* 📊 Fraud probability
* 🧾 Recommended action
* 🔍 Investigation evidence
* 📈 SHAP explanation chart
* ⚙️ Technical appendix

---

# 📁 Project Structure

```text
fake-review-detector/
│
├── app/
│   ├── components/
│   ├── services/
│   ├── utils/
│   ├── styles.py
│   ├── config.py
│   └── streamlit_app.py
│
├── data/
│
├── models/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_cross_validation_and_model_optimization.ipynb
│   └── 05_explainability_and_fraud_intelligence.ipynb
│
├── src/
│
├── visuals/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# ▶️ Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/fake-review-detector.git
cd fake-review-detector
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Dashboard

```bash
streamlit run app/streamlit_app.py
```

Open:

```text
http://localhost:8501
```

---

# 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* SHAP
* Streamlit
* Matplotlib
* Seaborn
* Joblib

---

# ⚠️ Current Limitations

* Uses structured behavioral signals rather than full NLP analysis.
* Review text is represented by lightweight text-derived features.
* Reviewer-grouped validation could not be performed because reviewer identifiers are unavailable in the processed dataset.
* SHAP explanations describe model behavior, not causal proof.
* Designed as a portfolio and educational project rather than a production moderation system.

---

# 🔮 Future Improvements

* Transformer-based NLP review analysis
* Hybrid behavioral + text model
* Probability calibration
* Graph/network fraud detection
* Real-time inference pipeline
* Reviewer-grouped validation
* Automated unit tests
* Artifact integrity verification

---

# 📄 License

This project is released under the **MIT License**.

---

# ⚠️ Disclaimer

This project is intended for **educational and portfolio purposes**. Model predictions should support human review and should not be treated as automated enforcement decisions.

---

# 👩‍💻 Author

**Harshita Kashyap**

B.Tech Computer Science Engineering

Machine Learning • Explainable AI • Fraud Detection • Data Science

If you found this project interesting, feel free to ⭐ the repository and connect with me on LinkedIn.
