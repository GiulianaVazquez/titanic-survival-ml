# Titanic Survival Prediction

Group course project (AEB 6933, Spring 2026) with Sofia Novoa and Pari Patel. We built and evaluated classification models to predict passenger survival on the Titanic.

## My Contribution
- Selected and compared 3 classification algorithms (random forest, logistic regression, decision tree)
- Tuned the decision tree using cross-validated pruning
- Identified random forest as the best-performing model (80.9% test accuracy)

## Key Results
| Model | Test Accuracy |
|-------|----------|
| **Random Forest** | **80.9%** |
| Logistic Regression | 80.3% |
| Decision Tree | 79.2% |
| Pruned Decision Tree | 79.2% |

- Sex was the strongest predictor, with class, age, and fare also important
- Random forest outperformed logistic regression by 0.6 percentage points but is less interpretable
- Cross-validation selected the full 9-node tree, so pruning did not change accuracy

## Method
- 75/25 train/test split on 712 cleaned passenger records
- Decision tree pruned using cross-validation (cv.tree)
- Random forest with 500 trees, evaluated with out-of-bag error, test accuracy, and a confusion matrix
- Built in R (tree, randomForest)

## Files
- `titanic_survival_report.pdf`: full report with R code and output
- `titanic_survival_presentation.pdf`: final presentation
