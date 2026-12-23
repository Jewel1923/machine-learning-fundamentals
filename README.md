# Machine Learning Fundamentals

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4c72b0)

The full machine-learning workflow, step by step: **exploratory data analysis → feature engineering → models built from scratch → scikit-learn pipelines and tuning**. Datasets: Titanic, Bangladesh student performance, and Wine.

> Prerequisite: [Python for AI & ML](https://github.com/Jewel1923/python-for-ai-ml)

## Learning path

```
EDA (01-02) → Missing values (03) → Outliers (06) → Encoding (07) → Scaling & ColumnTransformer (08)
   → Linear regression (09-11) → Full pipeline (12) → Logistic regression (14-15) → KNN & GridSearchCV (16)
```

## Modules

| # | Module | What you'll find | Notebooks & notes |
|---|---|---|---|
| 01 | [EDA: Univariate Analysis](01-eda-univariate-analysis/) | Titanic dataset: profiling, missing values, duplicates, count/pie/histogram/KDE/box plots | [eda univariate analysis](01-eda-univariate-analysis/eda_univariate_analysis.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/01-eda-univariate-analysis/eda_univariate_analysis.ipynb) |
| 02 | [EDA: Multivariate Analysis](02-eda-multivariate-analysis/) | Count plots with hue, group proportions, bar/KDE/scatter plots, ydata-profiling report | [eda multivariate analysis](02-eda-multivariate-analysis/eda_multivariate_analysis.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/02-eda-multivariate-analysis/eda_multivariate_analysis.ipynb) |
| 03 | [Train-Test Split & Missing Values](03-train-test-split-and-missing-values/) | Feature/target split, `train_test_split`, mean/median/mode/constant imputation, `SimpleImputer` | [train test split and missing values](03-train-test-split-and-missing-values/train_test_split_and_missing_values.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/03-train-test-split-and-missing-values/train_test_split_and_missing_values.ipynb) |
| 04 | *(not in the course)* | — | — |
| 05 | [Normal Distribution](05-normal-distribution/) | Theory lecture: bell curve, mean & standard deviation, 68-95-99.7 rule, z-scores, IQR | 📝 [Lecture notes](05-normal-distribution/notes.md) |
| 06 | [Outlier Detection & Handling](06-outlier-detection-and-handling/) | Z-score and IQR detection, trimming, capping, winsorization | [outlier detection and handling](06-outlier-detection-and-handling/outlier_detection_and_handling.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/06-outlier-detection-and-handling/outlier_detection_and_handling.ipynb)<br>[winsorization technique](06-outlier-detection-and-handling/winsorization_technique.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/06-outlier-detection-and-handling/winsorization_technique.ipynb)<br>📝 [Lecture notes](06-outlier-detection-and-handling/notes.md) |
| 07 | [Categorical Encoding](07-categorical-encoding/) | Ordinal, one-hot and label encoding, Cabin → Deck feature | [categorical encoding](07-categorical-encoding/categorical_encoding.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/07-categorical-encoding/categorical_encoding.ipynb) |
| 08 | [Feature Scaling & ColumnTransformer](08-feature-scaling-and-column-transformer/) | `StandardScaler`, `MinMaxScaler`, `RobustScaler`, the full Titanic preprocessing with `ColumnTransformer` | [feature scaling](08-feature-scaling-and-column-transformer/feature_scaling.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/08-feature-scaling-and-column-transformer/feature_scaling.ipynb)<br>[robust scaler](08-feature-scaling-and-column-transformer/robust_scaler.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/08-feature-scaling-and-column-transformer/robust_scaler.ipynb)<br>[titanic preprocessing with column transformer](08-feature-scaling-and-column-transformer/titanic_preprocessing_with_column_transformer.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/08-feature-scaling-and-column-transformer/titanic_preprocessing_with_column_transformer.ipynb) |
| 09 | [Intro to ML & Simple Linear Regression](09-intro-to-ml-and-linear-regression/) | How weight and bias shape a prediction line, *y = wx + b* | [simple linear regression intro](09-intro-to-ml-and-linear-regression/simple_linear_regression_intro.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/09-intro-to-ml-and-linear-regression/simple_linear_regression_intro.ipynb)<br>📝 [Lecture notes](09-intro-to-ml-and-linear-regression/notes.md) |
| 10 | [Linear Regression from Scratch](10-linear-regression-from-scratch/) | MSE cost function, cost curve, gradient descent in NumPy | [linear regression from scratch](10-linear-regression-from-scratch/linear_regression_from_scratch.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/10-linear-regression-from-scratch/linear_regression_from_scratch.ipynb)<br>📝 [Lecture notes](10-linear-regression-from-scratch/notes.md) |
| 11 | [Multiple Linear Regression](11-multiple-linear-regression/) | Vectorized gradient descent, scikit-learn `LinearRegression` and `SGDRegressor` | [multiple linear regression](11-multiple-linear-regression/multiple_linear_regression.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/11-multiple-linear-regression/multiple_linear_regression.ipynb) |
| 12 | [End-to-End ML Pipeline](12-end-to-end-ml-pipeline/) | Student performance prediction: EDA, `Pipeline` + `ColumnTransformer`, MSE / RMSE / MAE / R² | [student performance ml pipeline](12-end-to-end-ml-pipeline/student_performance_ml_pipeline.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/12-end-to-end-ml-pipeline/student_performance_ml_pipeline.ipynb) |
| 13 | *(not in the course)* | — | — |
| 14 | [Logistic Regression from Scratch](14-logistic-regression-from-scratch/) | Sigmoid, log loss, gradient descent for classification | [logistic regression from scratch](14-logistic-regression-from-scratch/logistic_regression_from_scratch.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/14-logistic-regression-from-scratch/logistic_regression_from_scratch.ipynb) |
| 15 | [Logistic Regression with Scikit-Learn](15-logistic-regression-with-scikit-learn/) | Titanic survival classifier: pipelines, class weights, accuracy / precision / recall | [titanic logistic regression](15-logistic-regression-with-scikit-learn/titanic_logistic_regression.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/15-logistic-regression-with-scikit-learn/titanic_logistic_regression.ipynb) |
| 16 | [K-Nearest Neighbors & GridSearchCV](16-k-nearest-neighbors-and-grid-search/) | Wine classification, confusion matrix, K and distance-metric tuning, cross-validated grid search | [knn wine classification](16-k-nearest-neighbors-and-grid-search/knn_wine_classification.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/16-k-nearest-neighbors-and-grid-search/knn_wine_classification.ipynb)<br>[knn with grid search cv](16-k-nearest-neighbors-and-grid-search/knn_with_grid_search_cv.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jewel1923/machine-learning-fundamentals/blob/main/16-k-nearest-neighbors-and-grid-search/knn_with_grid_search_cv.ipynb) |

**Notes**
- Modules 06–08 begin by repeating the earlier preprocessing steps, so each notebook runs on its own. The new topic starts after the "Recap" section.
- The Module 15 Titanic feature-engineering notebook and the EDA notebooks were repeats of Modules 01, 02 and 08, so they appear only once here.

## How to use

- **No setup:** click any **Open in Colab** badge to run a notebook in your browser.
- **Locally:**
  ```bash
  git clone https://github.com/Jewel1923/machine-learning-fundamentals.git
  cd machine-learning-fundamentals
  pip install -r requirements.txt
  jupyter notebook
  ```
  Each module folder contains the datasets its notebook needs.

## About

My practice notebooks and notes from the **AI/ML (Batch 3)** course by [Phitron](https://phitron.io). I typed and ran every line myself while learning, then organized the work by topic, with section headings and comments explaining the key steps. Lecture slides are summarized in my own words as 📝 notes next to the matching module. Some comments are in Banglish (Bangla written in English letters); English translations are added above them.

**Author:** [Nazmul Hasan Jewel](https://github.com/Jewel1923) · [LinkedIn](https://www.linkedin.com/in/nazmul-hasan-jewel/)
