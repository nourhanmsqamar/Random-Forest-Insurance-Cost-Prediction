Random Forest Insurance Cost Prediction

Project Overview

This project focuses on predicting medical insurance costs using Machine Learning regression algorithms.

The objective is to estimate individual medical insurance charges based on demographic and personal features, including age, sex, BMI, number of children, smoking status, and residential region.

Two regression models are implemented and compared:

- Decision Tree Regressor
- Random Forest Regressor

Dataset

The project uses the Medical Cost Personal Dataset ("insurance.csv"), which contains 1,338 records and 7 columns.

Dataset Features

Feature| Description
age| Age of the individual
sex| Gender
bmi| Body Mass Index
children| Number of children
smoker| Smoking status
region| Residential region
charges| Medical insurance cost (Target Variable)

Project Workflow

1. Data Loading: Load the dataset using Pandas.
2. Data Exploration: Inspect the first 20 records, dataset dimensions, and missing values.
3. Data Preprocessing:
   - Separate input features (X) from the target variable (y).
   - Apply One-Hot Encoding using "pd.get_dummies()".
4. Data Splitting: Split the dataset into 80% training data and 20% testing data.
5. Model Training:
   - Train a Decision Tree Regressor.
   - Train a Random Forest Regressor.
6. Model Evaluation: Evaluate and compare the models using:
   - R² Score
   - Mean Absolute Error (MAE)
   - Root Mean Squared Error (RMSE)

Model Configuration

Decision Tree Regressor

- "max_depth=None"
- "random_state=42"

Random Forest Regressor

- "n_estimators=150"
- "max_depth=6"
- "min_samples_leaf=5"
- "random_state=42"
- "n_jobs=-1"

Model Evaluation Results

The following table presents the performance of both models:

Metric| Decision Tree| Random Forest
Train R²| 0.9983| 0.8896
Test R²| 0.7266| 0.8781
Test MAE| 3195.11| 2491.48
Test RMSE| —| 4349.93

Results Analysis

The Random Forest Regressor achieved better performance on the testing dataset compared to the Decision Tree Regressor.

It obtained a higher R² score and a lower Mean Absolute Error (MAE), indicating better predictive performance and generalization on unseen data.

Technologies & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

Installation & Usage

1. Clone the Repository

git clone https://github.com/nourhanmsqamar/Random-Forest-Insurance-Cost-Prediction.git

2. Navigate to the Project Directory

cd Random-Forest-Insurance-Cost-Prediction

3. Install Dependencies

pip install pandas numpy scikit-learn jupyter

4. Run the Notebook

jupyter notebook random_forest_insurance_prediction.ipynb

Run the notebook cells sequentially to explore the dataset, train the models, and evaluate their performance.

Learning Objectives

- Understand supervised Machine Learning regression problems.
- Explore and preprocess tabular datasets.
- Apply One-Hot Encoding to categorical variables.
- Understand the differences between Decision Tree and Random Forest algorithms.
- Train and evaluate regression models.
- Compare model performance using regression evaluation metrics.

---

Project Type: Supervised Machine Learning – Regression

Algorithms: Decision Tree & Random Forest

Status: Completed
