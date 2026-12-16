# PCA and Machine Learning Classification of Raisin Varieties

INSE 6220 – Advanced Statistics for AI Systems, Concordia University (Fall 2026)

Classifies Kecimen and Besni raisins from 7 morphological features using PCA,
scikit-learn classifiers and SHAP explanations.

- **Notebook:** `Raisin_PCA_Classification.ipynb`
  ([open in Colab](https://colab.research.google.com/drive/13w0mTJW9iAqxZNH2alFQ2HxJq7MGZFrW))
- **Report:** `Project Report.pdf`
- **Dataset:** [Raisin dataset, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/850/raisin)

## Results
- PCA: PC1 explains 69.03% of the variance; 3 PCs explain 98.77%
- Ridge Classifier (original features): 87.84% CV accuracy, 85.19% test accuracy
- Logistic Regression (3 PCs): 86.51% CV accuracy, 87.04% test accuracy
