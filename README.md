# 🩺 Breast Cancer Classifier

A supervised machine-learning project that predicts whether a breast tumour is **benign or malignant** from 30 cell-nucleus measurements. It compares **k-Nearest Neighbours** and **Random Forest** models.

<p align="left"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" /> <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white" /> <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" /> <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" /> <img alt="seaborn" src="https://img.shields.io/badge/seaborn-4C72B0" /></p>

## 📊 Data
`breast-cancer.csv`: 569 samples with 30 numeric features each (radius, texture, perimeter, area, smoothness… of the cell nuclei) and a diagnosis label (B = benign, M = malignant).

## 🔬 Approach
1. **Exploration:** class balance and a feature-correlation heatmap
2. **Preparation:** move the label to the last column, encode it as a category, and use an **80 / 20 train/test split**
3. **k-NN:** test `n_neighbors` from 1 to 11 and compare train and test accuracy
4. **Random Forest:** an ensemble model, then **feature importance** to see which measurements matter most

## ✅ Result
The Random Forest model reached about **97% test accuracy** on the held-out 20%.

## 🚀 Run
```bash
git clone https://github.com/AhmedAlaaElsaadani/Breast-Cancer-Classifier.git
cd Breast-Cancer-Classifier
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook project.ipynb
```
An HTML export of the notebook (`project.html`) is included, so you can read it without Jupyter.

## 📁 Files
```
project.ipynb       # notebook: analysis and models
project.html        # notebook exported to HTML
breast-cancer.csv   # dataset
```

## 👤 Author

**Ahmed Alaa Elsaadani** — Full-Stack Developer
[GitHub](https://github.com/AhmedAlaaElsaadani) · [LinkedIn](https://www.linkedin.com/in/ahmedalaaelsaadani)
