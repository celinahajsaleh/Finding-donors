# Finding Donors for CharityML

## Project Overview
This project uses supervised machine learning to predict whether an individual earns more than $50,000 annually, based on 1994 U.S. Census data. The goal is to help a nonprofit organization (CharityML) identify potential donors more efficiently.

## Dataset
- **Source:** UCI Machine Learning Repository — Census Income Dataset
- **Size:** ~45,000 records, 13 features
- **Target:** Income label (`>50K` or `<=50K`)

## What I Did

1. **Explored the data** — analyzed the distribution of income classes and key statistics
2. **Preprocessed the data** — applied log transformation on skewed features, normalized numerical features, and one-hot encoded categorical variables
3. **Evaluated three models:**
   - Logistic Regression
   - Random Forest Classifier
   - Gradient Boosting Classifier
4. **Tuned the best model** — used GridSearchCV to optimize the Gradient Boosting Classifier
5. **Analyzed feature importance** — identified the top 5 most predictive features

## Results
- Best model: **Gradient Boosting Classifier**
- Optimized using: `n_estimators`, `learning_rate`, `max_depth`
- Evaluation metric: F-0.5 score (emphasizes precision over recall)


