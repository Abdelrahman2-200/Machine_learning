<div align="center">

# 🫀 Heart Disease Classification Using Machine Learning

**Data cleaning, exploratory analysis, and model training for cardiac risk assessment**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Best Model](https://img.shields.io/badge/Best%20Model-Tuned%20Logistic%20Regression-2ea44f)

</div>

---

## 📌 Overview

This project was completed for **Netpoint Software Solutions**. It covers the full workflow of a classification problem: cleaning a messy clinical dataset, exploring it, and training and comparing models to predict cardiac risk, with a focus on **minimizing medical false negatives**.

## 📑 Table of Contents

- [Dataset Overview](#-dataset-overview)
- [Data Quality Challenges Solved](#️-data-quality-challenges-solved)
- [Evaluation Strategy](#-evaluation-strategy)
- [Models Evaluated](#-models-evaluated)
- [Champion Model](#-champion-model)
- [Tech Stack](#️-tech-stack)
- [Repository Contents](#-repository-contents)
- [Getting Started](#-getting-started)
- [Author](#-author)

---

## 📊 Dataset Overview

| Item | Details |
|---|---|
| **Total records** | 925 |
| **Total features** | 16 (6 numerical, 10 categorical) |
| **Target variable** | Binary classification derived from ordinal disease severity (`num > 0`) |

---

## ⚠️ Data Quality Challenges Solved

- ✅ Handled **missing values** across key clinical variables
- ✅ Standardized **inconsistent categorical values**, casing, and formatting
- ✅ Resolved **clinically invalid zero values** in cholesterol readings using non-zero median imputation

---

## 🤔 Evaluation Strategy

**Train / test split:** 70% training, 30% testing

Models were evaluated with metrics chosen to **minimize medical false negatives**:

| Metric | Why it matters |
|---|---|
| **Macro F1** | Balances performance across both classes |
| **Recall (Sensitivity)** | Measures how many real cardiac patients the model catches |
| **ROC-AUC** | Measures how well the model separates the two classes |

---

## 🤖 Models Evaluated

Three classification architectures were tried and compared:

| Model | Role |
|---|---|
| **Logistic Regression** | Interpretable linear baseline |
| **Decision Tree** | Rule-based, non-linear tree |
| **Random Forest** | Variance-reducing ensemble model |

---

## 🏆 Champion Model

### Tuned Logistic Regression

It had the **highest Macro F1 among all architectures**.

| Metric | Test Score |
|---|---|
| **Macro F1** | **0.8129** |
| **Recall (Class 1)** | **86.36%** |
| **Accuracy** | 81.65% |
| **Precision** | 81.60% |
| **ROC-AUC** | 0.8889 |

> 💡 **In plain terms:** the model correctly identified **86.4% of all cardiac patients** in the test set.

---

## 🛠️ Tech Stack

- **Language:** Python
- **Data handling:** NumPy, pandas
- **Visualization:** Matplotlib, Seaborn
- **Modeling:** scikit-learn (`Pipeline`, `ColumnTransformer`, `SimpleImputer`, `StandardScaler`, `OneHotEncoder`, `GridSearchCV`)

---

## 📁 Repository Contents

| File | Description |
|---|---|
| [`Abdelrahman Ashraf Fahmy Mohammed - 26070044.ipynb`](./Abdelrahman%20Ashraf%20Fahmy%20Mohammed%20-%20%2026070044.ipynb) | Step-by-step notebook: cleaning, analysis, and modeling |
| `heart_disease_uci_messy.csv` | Original raw dataset |
| `cleaned_heart_disease.csv` | Dataset after cleaning |
| `README.md` | Project documentation |

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Abdelrahman2-200/Machine_learning.git
cd Machine_learning

# 2. Install the dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

# 3. Open the notebook
jupyter notebook
```

For more details, open the **[step-by-step notebook](./Abdelrahman%20Ashraf%20Fahmy%20Mohammed%20-%20%2026070044.ipynb)**.
or my kaggle :
https://www.kaggle.com/code/abdelrahman2200/abdelrahman-ashraf-fahmy-mohammed-26070044#%F0%9F%93%8A-Key-Metric-Takeaways-&-Analysis-of-Stage-5
---

## 👤 Author

**Abdelrahman Ashraf Fahmy Mohammed**

GitHub: [@Abdelrahman2-200](https://github.com/Abdelrahman2-200)

This project taught me a lot, from handling messy clinical data to choosing metrics that match the real-world cost of a wrong prediction. 🚀
