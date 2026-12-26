# \# InternNet AI/ML Internship

# 

# \## Task 1: House Price Prediction

# Predicts median house value using the California Housing dataset from scikit-learn (20,640 rows, 8 features).

# 

# \### Approach

# \- Explored the data with histograms, a correlation heatmap and a location plot

# \- Split 80/20 (random\_state=42)

# \- Capped outliers at the training data's 99th percentile

# \- Compared three models

# 

# \### Results

# | Model | MAE | RMSE | R2 |

# |---|---|---|---|

# | Linear Regression | 0.498 | 0.679 | 0.648 |

# | Random Forest | 0.327 | 0.504 | 0.806 |

# | Gradient Boosting | 0.369 | 0.538 | 0.779 |

# 

# MAE and RMSE are in units of $100,000. Random Forest performed best and is the saved model.

# 

# \### Limitations

# \- House values are capped at about $500,000

# \- Models were compared on a single train/test split

# \- Gradient Boosting was not tuned

# 

# \### How to run

# 1\. `pip install -r requirements.txt`

# 2\. Open `task1\_house\_price.ipynb` and run all cells

# 

# \### What I learned

# \- Splitting before preprocessing avoids data leakage

# \- (add one or two points of your own)

