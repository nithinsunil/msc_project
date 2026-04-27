## Behavioural Anomaly Detection in Smart Homes

MSc dissertation project exploring unsupervised machine learning for behavioural anomaly detection in smart home environments using the CASAS dataset.

**Associated MSc Dissertation**  
Nithin Sunilkumar (B01001516)
Ulster University, School of Computing  
2026

## Project Overview

This project investigates whether unsupervised machine learning models can identify behavioural anomalies from smart home sensor data while providing interpretable predictions.

Three unsupervised anomaly detection algorithms are compared:

- Isolation Forest
- One-Class Support Vector Machine (OC-SVM)
- Local Outlier Factor (LOF)

Model explainability is incorporated using SHAP to improve understanding of feature contributions and anomaly predictions through:

- SHAP feature importance analysis
- SHAP beeswarm plots
- SHAP waterfall explanations

## Dataset

This project uses the **CASAS Smart Home Dataset (hh130)** containing event-based sensor observations from a smart home environment.

Features engineered from sensor events include:

- Hour
- DayOfWeek
- IsNight
- SensorCode
- StateCode

Because explicit anomaly labels were limited, **synthetic anomalies were injected** for evaluation purposes.

## Methodology

Project workflow:

1. Data preprocessing
2. Feature engineering
3. Synthetic anomaly injection
4. 80/20 train-test split
5. Unsupervised model training and comparison
6. Evaluation using Precision, Recall, F1-score and Accuracy
7. SHAP explainability analysis

## Models Implemented

### Isolation Forest

Isolation-based anomaly detection using random partitioning.

### One-Class SVM

Boundary-based anomaly detection using support estimation.

### Local Outlier Factor

Density-based anomaly detection using local neighbourhood deviations.

## Requirements

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Notebook

Launch the notebook:

```bash
jupyter notebook Behavioural_Anomaly_Detection_Code.ipynb
```

## Repository Contents

```text
Behavioural_Anomaly_Detection_Code.ipynb
requirements.txt
hh130.csv
README.md
```

## Python Libraries Used

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- shap
- jupyter

## Results Summary

Among the evaluated models, Isolation Forest produced the strongest anomaly detection performance, while SHAP analysis identified temporal features such as DayOfWeek and Hour as the most influential for anomaly prediction.

## Academic Use

This repository is provided as reproducible implementation and supporting material accompanying MSc dissertation submission.
