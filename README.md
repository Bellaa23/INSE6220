# Raisin Variety Classification with PCA and Machine Learning

This repository is the version-controlled codebase and project repo for the final project for **INSE 6220 – Advanced Statistics for AI Systems** (Concordia University, Fall 2026).

This project applies **Principal Component Analysis (PCA)** and supervised **machine learning** to tell two Turkish raisin varieties, **Kecimen** and **Besni**, apart using seven geometric measurements taken from grain images. It then uses **SHAP** to explain the final model's predictions.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13w0mTJW9iAqxZNH2alFQ2HxJq7MGZFrW)

---

## Repository contents

| File | Description |
|---|---|
| `Raisin_PCA_Classification.ipynb` | Google Colab notebook with all the code and outputs |
| `Project Report.pdf` | Final report (IEEE two-column format, 9 pages) |

## Dataset

The [Raisin dataset](https://archive.ics.uci.edu/dataset/850/raisin) (Çınar, Koklu and Taşdemir, 2020) from the UCI Machine Learning Repository:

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


