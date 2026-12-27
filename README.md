# InternNet AI/ML Internship

## Task 1: House Price Prediction
Predicts median house value using the California Housing dataset from scikit-learn (20,640 rows, 8 features).

### Approach
- Explored the data with histograms, a correlation heatmap and a location plot
- Split 80/20 (random_state=42)
- Capped outliers at the training data's 99th percentile
- Compared three models

### Results
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Linear Regression | 0.498 | 0.679 | 0.648 |
| Random Forest | 0.327 | 0.504 | 0.806 |
| Gradient Boosting | 0.369 | 0.538 | 0.779 |

MAE and RMSE are in units of $100,000. Random Forest performed best and is the saved model.

### Limitations
- House values are capped at about $500,000
- Models were compared on a single train/test split
- Gradient Boosting was not tuned

## Task 2: Iris Flower Classification
Identifies the iris species from four measurements (150 samples, 3 balanced classes).

### Cross-validation results (5-fold, training data)
| Model | Accuracy |
|---|---|
| KNN | 0.967 |
| Decision Tree | 0.942 |
| SVM | 0.967 |

### Why KNN
KNN tied with SVM for the best score, is simple to explain and gives a confidence value. After tuning (17 neighbours, distance weighting) it scored 0.975 in cross-validation and 96.7% on the test set.

### Limitations
The dataset is small, so differences between models are not conclusive.

## How to Run
1. `pip install -r requirements.txt`
2. Open the notebook in `task1_house_price/` or `task2_iris/` and run all cells

## What I Learned
- Splitting before preprocessing avoids data leakage
- Random Forest handled non-linear patterns better than Linear Regression
- Cross-validation lets me compare models without using the test set


**Kashaf Malik** | BS Software Engineering, Virtual University of Pakistan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/YOUR-LINKEDIN)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kash-cyber)
