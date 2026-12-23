# Scikit-Learn ML Foundations

Structured collection of **classical machine learning** implementations, datasets, and Jupyter notebooks covering supervised learning, unsupervised learning, dimensionality reduction, validation, hyperparameter tuning, and model persistence.

## Learning Process & Topic Map

```mermaid
flowchart LR
    A[Regression &<br/>Gradient Descent] --> B[Encoding &<br/>Train/Test Split]
    B --> C[Classification<br/>LogReg · Tree · RF · SVM · KNN · NB]
    C --> D[Unsupervised<br/>K-Means · PCA]
    D --> E[Regularization &<br/>K-Fold CV]
    E --> F[Tuning & Persistence<br/>Grid/RandomCV · pickle/joblib]
```

| Category | Folders / Files | Topics Covered |
| :--- | :--- | :--- |
| **Regression & Optimization** | `lr.ipynb`, `lr2.ipynb`, `gd.py` | Linear regression and gradient descent from scratch |
| **Data Prep** | `dummy_varohe.ipynb`, `train_testsplit/` | One-hot / dummy encoding and train-test splits (`carprices.csv`) |
| **Logistic Regression** | `log_reg/`, `log_reg_multiclass/` | Binary & multiclass classification (`HR_comma_sep.csv`, `insurance_data.csv`, petal) |
| **Trees & Ensembles** | `tree/`, `random forest/` | Decision trees (`salaries.csv`, `titanic.csv`) and Random Forests |
| **Margin, Distance & Bayes** | `svm/`, `knn/`, `naive bias/` | SVM, KNN (digits), and Naive Bayes (`spam.csv`, `titanic.csv`, wine) |
| **Clustering & Dim. Reduction** | `kmean/`, `PCA/` | K-Means (`income.csv`) and PCA (`heart.csv`) |
| **Validation & Tuning** | `l1_l2/`, `k fold cross validation/`, `hypertunning/` | L1/L2 regularization (`Melbourne_housing_FULL.csv`), K-Fold CV, `GridSearchCV` / `RandomizedSearchCV` |
| **Model Persistence** | `sav.ipnyb`, `model_dump`, `model_joblib` | Saving and loading trained models via `pickle` and `joblib` |

## Tech Stack

`Python` · `Scikit-Learn` · `Pandas` · `NumPy` · `Jupyter Notebook` · `Joblib`

## How to Explore

```bash
git clone https://github.com/Sunny-Kumar-1/sckitlearn-learning.git
cd sckitlearn-learning
pip install scikit-learn pandas numpy matplotlib jupyter joblib
jupyter notebook
```

---
<sub>Built by [Sunny Kumar](https://github.com/Sunny-Kumar-1) · Portfolio: [sunny-kumar-1.github.io](https://sunny-kumar-1.github.io)</sub>
