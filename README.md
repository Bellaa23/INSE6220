# Raisin Variety Classification with PCA and Machine Learning

Final project for **INSE 6220 – Advanced Statistics for AI Systems** (Concordia University, Fall 2026).

This project applies **Principal Component Analysis (PCA)** and supervised **machine learning** to tell two Turkish raisin varieties, **Kecimen** and **Besni**, apart using seven geometric measurements taken from grain images. It then uses **SHAP** to explain the final model's predictions.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13w0mTJW9iAqxZNH2alFQ2HxJq7MGZFrW)

---

## Repository contents

| File | Description |
|---|---|
| `Raisin_PCA_Classification.ipynb` | Google Colab notebook with all the code and outputs |
| `Project Report.pdf` | Final report (IEEE two-column format, 9 pages) |
| `latex/` | LaTeX source of the report and its figures (optional) |

## Dataset

The [Raisin dataset](https://archive.ics.uci.edu/dataset/850/raisin) (Çınar, Koklu and Taşdemir, 2020) from the UCI Machine Learning Repository:

- 900 grains, 450 per variety (perfectly balanced)
- 7 morphological features: `Area`, `MajorAxisLength`, `MinorAxisLength`, `Eccentricity`, `ConvexArea`, `Extent`, `Perimeter`
- Target: `Class` (Kecimen or Besni)
- No missing values or duplicate rows

## Methodology

1. **Exploratory data analysis:** class distribution, descriptive statistics, pair plot, box plots and correlation heatmap. Five of the seven features are strongly correlated (r = 0.73–1.00).
2. **PCA:** the features are standardized and decomposed with the `pca` package. The analysis covers the eigenvalues, scree plot, loadings, score plot and biplot, and interprets the components.
3. **Classification on the original features:** 13 scikit-learn classifiers are compared with stratified 10-fold cross-validation. The best model is tuned with a randomized search and evaluated on a held-out test set.
4. **Classification on the principal components:** the same comparison is repeated on the first three PCs.
5. **Explainable AI:** SHAP summary, single-prediction and many-prediction force plots for the best PCA-based model.

> **Note:** the course sample used PyCaret, which does not support Python 3.13. The model comparison, tuning and evaluation workflow (`compare_models`, `tune_model`, `evaluate_model`) was re-implemented with scikit-learn.

## Key results

### PCA

| Component | Interpretation | Variance explained | Cumulative |
|---|---|---|---|
| PC1 | Overall grain size | 69.03% | 69.03% |
| PC2 | Shape (compact vs. elongated) | 20.76% | 89.79% |
| PC3 | — | 8.98% | 98.77% |

Three components keep almost all the information while reducing the inputs from 7 to 3.

### Classification

| Model | Features | CV accuracy | Test accuracy | Test AUC |
|---|---|---|---|---|
| Ridge Classifier (tuned, α = 7.68) | 7 original features | 87.84% | 85.19% | 0.93 |
| Logistic Regression | 3 principal components | 86.51% | 87.04% | 0.92 |

- The best models are linear, so the two varieties are close to linearly separable.
- Using 3 PCs instead of 7 features costs only about one percentage point of CV accuracy.
- PCA fixes the feature-scaling problem: the SGD linear SVM goes from 51.85% to 85.24% CV accuracy.

### Explainability (SHAP)

PC1 (size) dominates the predictions: larger grains are pushed towards **Besni** and smaller grains towards **Kecimen**. PC2 (shape) plays a secondary role, and PC3 is barely used.

## How to run

1. Click the **Open in Colab** badge above, or upload the notebook to [Google Colab](https://colab.research.google.com/).
2. Select **Runtime → Run all**. The first cell installs the packages that Colab doesn't include:
   ```bash
   pip install pca shap
   ```
3. All results use a fixed random seed (`123`), so they are reproducible.

### Requirements

- Python 3.13 (Google Colab)
- pandas, NumPy, Matplotlib, seaborn
- scikit-learn
- pca
- shap


