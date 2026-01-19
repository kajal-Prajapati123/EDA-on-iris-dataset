# EDA-on-iris-dataset
# Iris Dataset – EDA & Classification

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) and classification modeling using the Iris dataset. The objective is to understand data patterns, identify important features, and build a reliable classification model.

---

## Dataset Description
- Total records: 150
- Features:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- Target Variable: Species (Setosa, Versicolor, Virginica)
- No missing values present

---

## Exploratory Data Analysis
The following EDA steps were performed:
- Univariate analysis using histograms
- Outlier detection using boxplots
- Feature relationship analysis using scatter plots
- Correlation analysis using heatmap

### Key EDA Insights:
- Petal length and petal width show strong class separation.
- Sepal width contains minor outliers but they are biologically valid.
- Petal features have higher predictive power than sepal features.

---

## Feature Importance
Based on visual analysis and model behavior:
- Most important features:
  - Petal Length
  - Petal Width
- Moderate importance:
  - Sepal Length
- Least importance:
  - Sepal Width

---

## Model Building
- Algorithm Used: Logistic Regression
- Data split into training and testing sets
- Model achieved excellent performance

### Model Performance:
- Accuracy: 100%
- Confusion Matrix shows zero misclassification

---

## Conclusion
- The Iris dataset is clean and well-structured.
- Petal-related features are the strongest predictors.
- The model performs exceptionally well due to clear class separability.
- This project demonstrates the complete EDA-to-modeling workflow.

---

## Tools & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Repository Contents
- `notebooks/` → EDA & model implementation
- `reports/` → Visual insights report
- `data/` → Dataset
- `images/` → Visualizations (optional)




