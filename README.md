
# Used Car Price Prediction using Multiple Linear Regression

## Project Overview

This project aims to predict the selling price of used cars using Machine Learning and Multiple Linear Regression.

The model uses car characteristics such as manufacturing year, kilometres driven, fuel type, seller type, transmission, ownership history, and car name to estimate the selling price.

## Problem Statement

A pre-owned car marketplace wants to develop a system that estimates the selling price of used cars based on their features.

The objective is to build a Multiple Linear Regression model that can predict the selling price of a used car.

## Dataset Information

**Dataset:** CAR DETAILS FROM CAR DEKHO.csv

The dataset contains 4,340 records and 8 columns.

| Column | Description |
|---|---|
| name | Name and model of the car |
| year | Manufacturing year |
| selling_price | Selling price (Target Variable) |
| km_driven | Total kilometres driven |
| fuel | Fuel type |
| seller_type | Type of seller |
| transmission | Transmission type |
| owner | Ownership history |

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Understand the dataset.
4. Check missing values and duplicate records.
5. Perform data cleaning.
6. Perform Exploratory Data Analysis (EDA).
7. Visualize relationships between variables.
8. Encode categorical variables using One-Hot Encoding.
9. Split the dataset into training and testing sets.
10. Build a Multiple Linear Regression model.
11. Train the model.
12. Predict used car selling prices.
13. Evaluate model performance.
14. Predict the selling price of a new car.
15. Save the trained model.

## Exploratory Data Analysis (EDA)

The following visualizations are performed:

- Selling Price Distribution
- Manufacturing Year Distribution
- Fuel Type Distribution
- Seller Type Distribution
- Transmission Distribution
- Ownership Distribution
- Kilometres Driven vs Selling Price
- Manufacturing Year vs Selling Price
- Average Selling Price by Fuel Type
- Correlation Heatmap

## Data Preprocessing

The following preprocessing techniques are used:

- Checking and handling missing values.
- Removing duplicate records.
- Separating independent and dependent variables.
- Converting categorical variables into numerical values using `pd.get_dummies()`.
- Splitting the dataset into training and testing sets.

**Note:** The project uses manual preprocessing without Pipeline or ColumnTransformer.

## Machine Learning Algorithm

**Multiple Linear Regression**

Multiple Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value based on multiple independent variables.

The target variable is:

`s​​elling_price`

The input features include:

- Car name
- Manufacturing year
- Kilometres driven
- Fuel type
- Seller type
- Transmission
- Ownership history

## Model Evaluation

The model is evaluated using the following regression metrics:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |

These metrics help measure the difference between actual and predicted selling prices and evaluate model performance.

## New Car Price Prediction

The model is tested using a new car record.

**Example Car Details:**

- Car Name: Maruti Swift Dzire VDI
- Manufacturing Year: 2018
- Kilometres Driven: 50,000
- Fuel Type: Diesel
- Seller Type: Individual
- Transmission: Manual
- Owner: First Owner

The trained model predicts the estimated selling price based on these details.

## Repository Structure

```text
Used-Car-Price-Prediction-Multilinear-Regression/
│
├── CAR DETAILS FROM CAR DEKHO.csv
├── Used_Car_Price_Prediction.ipynb
├── used_car_price_model.pkl
└── README.md
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/Used-Car-Price-Prediction-Multilinear-Regression.git
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the Project

Open `Used_Car_Price_Prediction.ipynb` and execute all cells sequentially.

Ensure that the CSV dataset is available in the same directory as the notebook.

## Conclusion

In this project, a Multiple Linear Regression model is developed to predict the selling price of used cars.

The project demonstrates the complete machine learning workflow, including data cleaning, exploratory data analysis, preprocessing, categorical encoding, model training, evaluation, and prediction.

The model provides an estimated selling price based on the available car characteristics.

## Author

**Sarthak Meher**

GitHub: https://github.com/sarthakmeher


