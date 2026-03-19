# YouTube Adview Prediction

**Tools:** Python · Pandas · NumPy · Matplotlib · Scikit-learn  
**Dataset:** YouTube video metadata & adview counts  
**Domain:** Digital Marketing Analytics · Predictive Modelling · Data Science

---

## 📌 Project Overview

This project builds a **predictive model for YouTube adview counts** using video metadata such as views, likes, dislikes, comments, and category. The goal is to help content creators and digital marketers understand which factors drive higher ad revenue and predict adview performance before publishing.

---

## 🎯 Business Problems Solved

| # | Business Question | Approach |
|---|---|---|
| 1 | What factors most influence YouTube adviews? | Feature correlation analysis across views, likes, comments |
| 2 | Can we predict adview count from video metadata? | Regression model trained on historical video data |
| 3 | Which video categories generate the most adviews? | Category-wise adview distribution analysis |

---

## 🔍 Key Steps

### 1. Data Cleaning & Preparation
- Loaded raw CSV dataset with YouTube video metadata
- Handled missing values, converted data types, removed outliers
- Encoded categorical variables (video category) for model input

### 2. Exploratory Data Analysis (EDA)
- Analyzed distribution of adviews, views, likes, dislikes, comments
- Identified correlations between engagement metrics and adview count
- Visualized category-wise adview performance using Matplotlib

### 3. Feature Engineering
- Selected most relevant features for prediction
- Applied log transformation to handle skewed distributions
- Split data into train and test sets for model evaluation

### 4. Predictive Modelling
- Built regression model to predict adview counts
- Evaluated model performance using relevant metrics
- Identified top predictors of adview performance

---

## 🛠️ Tools & Techniques

| Tool | Usage |
|---|---|
| **Python** | Core programming language |
| **Pandas** | Data loading, cleaning, manipulation |
| **NumPy** | Numerical operations, transformations |
| **Matplotlib** | Data visualization, EDA charts |
| **Scikit-learn** | Model building, train-test split, evaluation |
| **Jupyter Notebook** | End-to-end analysis environment |

---

## 📁 Project Files

```
YouTubeAdviewPrediction/
│
├── youtube_adview.csv              # Raw dataset
├── YouTube_Adview_Prediction.ipynb # Full analysis & model notebook
│
└── README.md
```

---

## 📊 Analysis Preview

> *Add a screenshot of your key EDA chart or model output here*
> *(Export from Jupyter → Upload to this repo)*

---

## 💡 Key Insights

- **Views and likes** are the strongest predictors of adview count
- **Category matters** — entertainment and music videos generate significantly higher adviews
- Log transformation of skewed features significantly improved model performance

---

## 🚀 How to Run This Project

1. Clone the repo:
   ```bash
   git clone https://github.com/Sakethsiju/YouTubeAdviewPrediction.git
   ```
2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```
3. Open the notebook:
   ```bash
   jupyter notebook YouTube_Adview_Prediction.ipynb
   ```
4. Run all cells top to bottom

---

## 📫 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enugu-saketh-reddy-21k91a6631)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sakethsiju63@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sakethsiju)

---

*Part of my Data Analyst portfolio — applying Python and machine learning to digital marketing data.*
