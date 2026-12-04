# Verdict-IQ

## Behavioral Reputation-Based Fake Review Detection Using Explainable Machine Learning

Verdict-IQ is an explainable machine learning-based fraud intelligence system that identifies suspicious online reviews using **reviewer reputation, behavioral analytics, and Explainable AI (SHAP)**.

The project demonstrates an end-to-end machine learning workflow, covering data preprocessing, feature engineering, model training, validation-based optimization, and deployment through an interactive Streamlit dashboard.

Rather than relying solely on review text, Verdict-IQ analyzes reviewer behavior and reputation signals to identify potentially fraudulent activity and provide transparent, human-readable explanations for its predictions.

---

## Overview

Fake reviews undermine trust in online platforms by manipulating ratings and influencing customer decisions. Many detection approaches rely heavily on textual analysis, handcrafted fraud rules, or models that provide limited insight into their predictions.

Verdict-IQ addresses these challenges through a behavioral and reputation-based approach. It evaluates reviewer activity, engagement, reputation, and rating patterns to identify suspicious reviews.

The system combines a tuned Random Forest classifier, validation-based threshold optimization, and SHAP explanations to transform machine learning predictions into understandable investigation insights.

### Key Features

- Behavioral and reputation-based fake review detection
- Reviewer activity and engagement analysis
- Validation-based classification threshold optimization
- Tuned Random Forest classification model
- Explainable predictions using SHAP
- Global and individual prediction explanations
- Interactive Streamlit investigation dashboard
- Human-readable evidence for suspicious activity
- Consistent feature engineering across training and inference
- Modular and maintainable project structure

---

## Problem Statement

Existing fake review detection systems face several challenges:

- Heavy dependence on review text rather than reviewer behavior.
- Reliance on handcrafted rules that may not generalize.
- Data leakage that can produce unrealistic model performance.
- Limited transparency in machine learning predictions.
- Difficulty translating model outputs into actionable investigation insights.

Verdict-IQ aims to address these challenges by developing an explainable behavioral fraud detection system that uses reviewer reputation, activity history, engagement signals, and validation-based model optimization.

The objective is not only to identify suspicious reviews but also to explain the behavioral signals contributing to each prediction.

---

## System Architecture

The system follows a structured inference and explanation pipeline.

```text
                User Input
                     |
                     v
             Feature Engineering
                     |
                     v
          Tuned Random Forest Model
                     |
                     v
           Fraud Probability Score
                     |
                     v
          Threshold Engine (0.35)
                     |
              +------+------+
              |             |
              v             v
          Risk Verdict   SHAP Explainer
              |             |
              +------+------+
                     |
                     v
             Verdict-IQ Dashboard
```

The model generates a fraud probability score, which is evaluated against the selected classification threshold. The resulting risk verdict is presented alongside SHAP-based explanations to support human investigation.

---

## Machine Learning Pipeline

The project implements an end-to-end machine learning workflow.

```text
Raw Yelp Dataset
        |
        v
Data Cleaning
        |
        v
Feature Engineering
        |
        v
Exploratory Data Analysis
        |
        v
Model Training
        |
        v
Cross Validation
        |
        v
Hyperparameter Tuning
        |
        v
Validation Threshold Optimization
        |
        v
Explainability Using SHAP
        |
        v
Interactive Streamlit Dashboard
```

Each stage contributes to building, evaluating, and deploying the final classification system.

---

## Dataset

**Dataset:** Yelp Fake Review Dataset

The project uses reviewer metadata and behavioral information to identify suspicious reviewing patterns rather than depending exclusively on review text.

### Target Variable

```text
flagged
```

The target variable represents the classification label used for model training and evaluation.

---

## Feature Engineering

A shared feature engineering module generates the behavioral features used during both model training and inference.

This ensures consistency in how input data is transformed throughout the machine learning pipeline.

### Reviewer Reputation Features

| Feature | Description |
|---|---|
| `reviewer_social_reach` | Reviewer social reach |
| `reviewer_helpfulness_ratio` | Reviewer helpfulness ratio |
| `reviewer_engagement_ratio` | Reviewer engagement ratio |
| `reviewer_activity_level` | Reviewer activity level |

### Behavioral Features

| Feature | Description |
|---|---|
| `rating_deviation` | Deviation in reviewer rating behavior |
| `reviewer_account_age_days` | Reviewer account age in days |

### Text-Derived Feature

| Feature | Description |
|---|---|
| `review_word_count` | Number of words in the review |

A shared feature engineering module ensures that training and inference use consistent feature transformations.

---

## Leakage Prevention and Model Reliability

Preventing data leakage and unrealistic model performance was an important consideration during development.

The following measures were implemented:

- **Validation-based threshold selection:** The classification threshold was selected using validation data rather than test-set performance.
- **No handcrafted fraud scores:** Predictions are generated by the trained machine learning model rather than manually assigned fraud scores.
- **No target leakage:** The target variable is not intentionally used as an input feature.
- **No deterministic fraud rules:** The system does not depend on fixed handcrafted rules to determine fraud.
- **Shared feature engineering:** Training and inference use the same feature engineering module.
- **Consistent preprocessing:** Input transformations remain consistent between model development and deployment.

---

## Models Evaluated

Multiple machine learning algorithms were evaluated to compare their classification performance.

| Model | Purpose |
|---|---|
| Logistic Regression | Baseline linear classifier |
| Random Forest | Ensemble learning approach |
| Tuned Random Forest | Optimized model selected for deployment |
| XGBoost | Additional performance comparison |

---

## Final Model

**Selected Model:** Tuned Random Forest with a validation-optimized classification threshold of **0.35**.

### Final Model Performance

| Metric | Score |
|---|---:|
| Accuracy | **88.96%** |
| Precision | **83.93%** |
| Recall | **97.01%** |
| F1 Score | **90.00%** |
| ROC-AUC | **94.88%** |
| PR-AUC | **93.46%** |

### Threshold Optimization

The default classification threshold of 0.50 was replaced with 0.35.

The threshold was selected using a validation split to improve suspicious-review detection while avoiding test-set leakage.

This resulted in a recall of 97.01%, meaning the selected model identifies a high proportion of the positive cases in the evaluation data.

### Model Selection Rationale

Although XGBoost achieved slightly higher accuracy and PR-AUC, the Tuned Random Forest with a threshold of 0.35 was selected for deployment because it achieved:

- Higher recall of 97.01%.
- Higher F1 score of 90.00%.
- A stronger emphasis on identifying suspicious reviews.

This selection reflects the project's objective of prioritizing fraud detection while maintaining a balance between precision and recall.

---

## Model Comparison

The following table presents the evaluation results of the models considered during development.

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Baseline Random Forest | 88.57% | 87.11% | 90.37% | 88.71% | 95.55% | — |
| Tuned Random Forest | 88.88% | 87.38% | 91.50% | 89.39% | 94.88% | 93.46% |
| Tuned RF + Threshold 0.35 | **88.96%** | **83.93%** | **97.01%** | **90.00%** | **94.88%** | **93.46%** |
| XGBoost | 89.13% | 87.10% | 92.45% | 89.69% | 95.07% | 93.93% |

The comparison highlights the trade-off between precision and recall when adjusting the classification threshold.

---

## Cross Validation

Five-fold Stratified Cross Validation was performed to evaluate model stability across different data splits.

### Cross-Validation Results

| Metric | Mean Score |
|---|---:|
| Accuracy | 88.98% |
| Precision | 87.15% |
| Recall | 91.31% |
| F1 Score | 89.17% |
| ROC-AUC | 95.10% |

These results provide an additional assessment of model performance across stratified validation folds.

---

## Explainable Artificial Intelligence

Verdict-IQ integrates **SHAP (SHapley Additive Explanations)** to make machine learning predictions more interpretable.

Instead of presenting only a classification result, the system provides insights into the features contributing to individual predictions.

### Explainability Capabilities

- **Global Feature Importance:** Identifies features that influence model predictions across the dataset.
- **Local Prediction Explanations:** Explains the contribution of individual features to a specific prediction.
- **Feature Contribution Visualization:** Presents positive and negative feature contributions.
- **Investigation Evidence:** Converts model explanations into human-readable insights.

### Example Explanation

> Low reviewer helpfulness and weak social reach increased the predicted probability of a fake review.

SHAP explanations help users understand model behavior and investigate the signals associated with suspicious predictions.

---

## Interactive Dashboard

The application is deployed through an interactive Streamlit dashboard designed to present model predictions and investigation evidence.

### Dashboard Capabilities

- Case intake panel for submitting reviewer information
- Risk verdict based on the classification result
- Fraud probability score
- Recommended investigation action
- Human-readable investigation evidence
- SHAP feature explanation chart
- Technical appendix for additional model insights

The dashboard connects the machine learning pipeline with an accessible interface for exploring individual predictions.

---

## Project Structure

```text
fake-review-detector/
|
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

## Installation and Setup

### Prerequisites

- Python
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/fake-review-detector.git
cd fake-review-detector
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Dashboard

Start the Streamlit application using:

```bash
streamlit run app/streamlit_app.py
```

Open the following address in your browser:

```text
http://localhost:8501
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Explainable AI | SHAP |
| Application Framework | Streamlit |
| Visualization | Matplotlib, Seaborn |
| Model Persistence | Joblib |
| Development Environment | Jupyter Notebook |

---

## Current Limitations

- The system primarily uses structured behavioral signals rather than comprehensive natural language processing.
- Review text is represented through lightweight text-derived features.
- Reviewer-grouped validation could not be performed because reviewer identifiers are unavailable in the processed dataset.
- SHAP explanations describe model behavior and feature contributions; they do not establish causal relationships.
- The project is designed for educational and portfolio purposes rather than as a production-ready moderation system.

---

## Future Improvements

Potential directions for further development include:

- Transformer-based natural language processing for review analysis.
- Hybrid behavioral and text-based detection models.
- Probability calibration for more reliable probability estimates.
- Graph-based and network-based fraud detection.
- Real-time inference pipeline.
- Reviewer-grouped validation when reviewer identifiers are available.
- Automated unit testing.
- Model artifact integrity verification.

---

## License

This project is released under the **MIT License**. See the `LICENSE` file for details.

---

## Disclaimer

Verdict-IQ is developed for educational and portfolio purposes.

The system's predictions are intended to support human investigation and should not be treated as definitive proof of fraudulent activity or used as the sole basis for automated enforcement decisions.

---

## Author

**Harshita Kashyap**

B.Tech Computer Science Engineering

Areas of Interest: Machine Learning, Explainable AI, Fraud Detection, and Data Science.

If you find this project interesting, feel free to star the repository and connect with me on LinkedIn.
