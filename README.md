# 🧬 Breast Cancer Classification: Dimensionality Reduction Comparison

A comprehensive comparative study of dimensionality reduction techniques (PCA, LDA, and Feature Selection) for breast cancer diagnosis using the Wisconsin Breast Cancer Dataset.

## 📊 Results Summary

| Method | Dimensions | Accuracy |
|--------|------------|----------|
| Original Dataset | 30 features | **96.49%** |
| PCA | 2 components | **98.25%** |
| LDA | 1 component | **97.37%** |
| SelectKBest | 10 features | 84.21% |

## 🎯 Key Finding

**PCA achieved the highest accuracy (98.25%)** while reducing dimensions from 30 to just 2 components!

## 📋 Analysis Steps

1. Data loading from Kaggle
2. Missing value imputation
3. Feature normalization
4. PCA (2 components)
5. LDA (1 component)
6. SelectKBest feature selection
7. Random Forest classification
8. Performance comparison

## 🛠️ Requirements

```bash
pip install pandas numpy scikit-learn matplotlib seaborn kagglehub jupyter