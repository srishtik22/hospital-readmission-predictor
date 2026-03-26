# 🏥 Hospital Readmission Predictor

Predicting 30-day hospital readmission risk for diabetic patients using clinical and demographic data from 130 US hospitals.

---

## 📌 Problem Statement

Hospital readmissions within 30 days cost the US healthcare system over **$26 billion annually**. Hospitals are financially penalized for high readmission rates. This project builds a predictive model to identify high-risk patients at discharge — so hospitals can intervene proactively and reduce preventable readmissions.

---

## 📂 Dataset

| Detail | Info |
|---|---|
| Source | UCI Machine Learning Repository |
| Records | 101,766 patient records |
| Hospitals | 130 US hospitals (1999–2008) |
| Features | 50 (demographics, diagnoses, medications, hospital history) |
| Target | Binary — readmitted within 30 days (11% positive rate) |

---

## 🔍 Approach

1. **Exploratory Data Analysis** — identified class imbalance and key risk factors across patient demographics and clinical variables
2. **Data Cleaning** — handled missing values, duplicates, and inconsistent formatting across 50 features
3. **Feature Engineering** — created clinically meaningful variables from raw columns
4. **Modeling** — Random Forest with SMOTE to address the 11% class imbalance
5. **Evaluation** — focused on Recall and ROC-AUC, appropriate metrics for imbalanced healthcare data

---

## 💡 Key Findings

- **Prior inpatient visits** is the strongest single predictor of 30-day readmission
- Patients with **5+ prior visits** are significantly more likely to be readmitted
- **Circulatory diagnoses** carry the highest readmission risk among all diagnosis categories
- **Insulin dose changes** during a visit signal higher readmission likelihood
- Model achieved a **ROC-AUC of 0.78** on held-out test data

---

## 📁 Project Structure

```
hospital-readmission-predictor/
│
├── data/
│   └── diabetic_data.csv          ← raw data, never modified
│
├── notebooks/
│   ├── 01_hospital_readmission.ipynb          
│
├── outputs/
│   └── figures/                   ← saved charts
│
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run

```bash
# 1. Clone this repository
git clone https://github.com/YOUR-USERNAME/hospital-readmission-predictor.git

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open and run: 01_hospital_readmission.ipynb
```

---

## 📦 Requirements

```
pandas==2.0.0
numpy==1.24.0
matplotlib==3.7.0
seaborn==0.12.0
scikit-learn==1.3.0
imbalanced-learn==0.11.0
jupyter==1.0.0
```

---

## ⚠️ Limitations

- Dataset covers **1999–2008** — treatment protocols have evolved since then
- A natural next step would be validating this approach on more recent patient data
- Class imbalance (11% positive rate) means the model is optimised for risk flagging, not precise probability estimation

---

