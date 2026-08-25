# 💧 Water Quality Classification

A machine learning project to classify water samples as **potable or non-potable** based on physicochemical parameters, using SMOTE for class balancing and PCA for dimensionality reduction.

---

## 📌 Overview

Access to safe drinking water is a global public health priority. This project builds and compares three ML classifiers on a dataset of 3,276 water samples collected from municipal drinking systems and groundwater sources.

**Best result: XGBoost achieved 72.5% accuracy**

---

## 📊 Dataset

- **Source:** [Water Quality and Potability – Kaggle](https://www.kaggle.com/datasets/uom190346a/water-quality-and-potability)
- **Samples:** 3,276
- **Target:** `Potability` (0 = not potable, 1 = potable)
- **Features (9):**

| Feature | Description |
|---|---|
| pH | Acidity/alkalinity level |
| Hardness | Calcium & magnesium concentration |
| Solids | Total dissolved solids (TDS) |
| Chloramines | Disinfectant concentration |
| Sulfate | Sulfate ion concentration |
| Conductivity | Electrical conductivity |
| Organic Carbon | Total organic carbon |
| Trihalomethanes | Disinfection byproducts |
| Turbidity | Water clarity |

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Handled missing values (mean imputation)
- Applied **MinMax Scaling** for feature normalization

### 2. Class Balancing
- Used **SMOTE** (Synthetic Minority Over-sampling Technique) to achieve a balanced 50/50 class distribution

### 3. Dimensionality Reduction
- Applied **PCA** to improve computational efficiency and reduce feature redundancy

### 4. Models Evaluated

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **XGBoost** | **72.5%** | **72.6%** | **72.6%** | **72.6%** |
| K-Nearest Neighbors | 64.9% | 65.0% | 65.0% | 64.9% |
| PCA + Logistic Regression | 52.6% | 52.6% | 52.6% | 52.5% |

---

## 🛠️ Libraries Used

```python
numpy, pandas, matplotlib, seaborn
scikit-learn (KNN, Logistic Regression, DecisionTree, AdaBoost, Bagging)
xgboost
imbalanced-learn (SMOTE)
kagglehub
```

---

## 🚀 How to Run

1. Clone the repository:
```bash
git clone https://github.com/nadaaly2004z-cyber/water-quality-classification.git
```

2. Install dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost imbalanced-learn kagglehub
```

3. Open the notebook in Google Colab or Jupyter:
```
water_classification.ipynb
```

---

## 📁 Project Structure

```
water-quality-classification/
│
├── water_classification.ipynb   # Main notebook
└── README.md                    # Project documentation
```

---

## 👩‍💻 Author

**Nada Aly Abd Elghafar**  
Communications & Electronics Engineering Student — AASTMT, Alexandria  
GitHub: [@nadaaly2004z-cyber](https://github.com/nadaaly2004z-cyber)
