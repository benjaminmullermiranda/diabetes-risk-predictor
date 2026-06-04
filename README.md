# 🩺 Diabetes Risk Predictor

Random Forest classifier to predict diabetes risk from clinical data,
optimized with GridSearchCV and deployed as an interactive web application.

[![Streamlit App](https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=flat&logo=streamlit)](https://4geeksacademy-benjaminmullermiranda-a11-streamlit-appapp-auymnk.streamlit.app/)

---

## 📊 Project Overview

| | |
|---|---|
| **Dataset** | Pima Indians Diabetes — 768 patients, 8 clinical features |
| **Problem** | Binary classification (diabetes / no diabetes) |
| **Model** | Random Forest + GridSearchCV optimization |
| **Accuracy** | 75% |
| **Recall (diabetes)** | 74% |
| **Deployment** | Streamlit Cloud |

---

## 🔍 Problem & Approach

Early diabetes detection is critical for preventive healthcare.
This model uses 8 clinical indicators to estimate a patient's
diabetes risk, prioritizing recall on positive cases to minimize
false negatives in a medical context.

**Key clinical features:**
- Glucose level
- BMI (Body Mass Index)
- Age
- Diabetes pedigree function
- Blood pressure, insulin, skin thickness

---

## 🤖 Modeling Pipeline

### Data preprocessing
- Dataset: 768 patients, 9 variables, all numeric
- Zero values in Glucose, BloodPressure, SkinThickness, Insulin,
  and BMI replaced with median (clinically invalid zeros)
- Class imbalance handled: 65% negative, 35% positive
- Train/test split: 80/20 with stratification

### Model comparison
| Model | Accuracy |
|---|---|
| Decision Tree (baseline) | 74% |
| Random Forest (base) | 75% |
| Random Forest + GridSearchCV | **75% / Recall 74%** |

### Hyperparameter optimization
```python
GridSearchCV(
    RandomForestClassifier(),
    param_grid={
        'n_estimators': [100, 200],
        'max_depth': [5, 10, None],
        'class_weight': ['balanced', None]
    },
    scoring='recall',
    cv=5
)
```
Best params: `n_estimators=200` · `max_depth=5` · `class_weight=balanced`

---

## 🚀 Run locally

```bash
git clone https://github.com/benjaminmullermiranda/diabetes-risk-predictor
pip install -r requirements.txt
streamlit run app.py
```

---

## 🛠 Tech Stack

`Python` `scikit-learn` `pandas` `NumPy` `Streamlit`
`Random Forest` `GridSearchCV` `Matplotlib` `Seaborn`

---

## 📁 Source

Full notebook available in the
[Machine Learning portfolio repo](https://github.com/benjaminmullermiranda/Machine-Learning-and-Data-Science-Resourses)
— file: `src/05-random-forest-diabetes.ipynb`
