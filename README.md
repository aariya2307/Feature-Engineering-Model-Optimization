# Feature Engineering, Model Optimization & Performance Comparison

## Internship Task 2

### Name: Aariya
### Models: Linear Regression, Ridge Regression, Decision Tree Regressor
### Dataset: California Housing Dataset

### Overview

This project focuses on improving machine learning model performance through feature engineering, feature scaling, model optimization, and performance comparison. Multiple regression models are trained and evaluated using the California Housing Dataset to identify the most effective model for house price prediction.

## Objective

- Perform feature engineering and data preprocessing.
- Apply feature scaling techniques.
- Train and optimize multiple regression models.
- Compare model performance using evaluation metrics.
- Visualize prediction results and analyze model behavior.

### Features

- MedInc – Median Income
- HouseAge – Median House Age
- AveRooms – Average Rooms
- AveBedrms – Average Bedrooms
- Population – Population of the District
- AveOccup – Average Occupancy
- Latitude – Latitude Coordinate
- Longitude – Longitude Coordinate

  ### Target Variable

- HousePrice – Median House Value

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

  ## Project Workflow

### 1. Data Loading

- Load the California Housing Dataset.
- Convert the dataset into a Pandas DataFrame.

### 2. Data Exploration

- Inspect dataset structure.
- Check for missing values.
- Analyze feature distributions.

### 3. Feature Engineering

- Select relevant features.
- Prepare data for model training.

### 4. Feature Scaling

- Apply StandardScaler for feature normalization.
- Improve model performance and convergence.

### 5. Data Splitting

- Split the dataset into training and testing sets.
- Use an 80:20 train-test ratio.

### 6. Model Training

Train the following regression models:

- Linear Regression
- Ridge Regression
- Decision Tree Regressor

### 7. Model Evaluation

Evaluate each model using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### 8. Performance Comparison

Compare the evaluation metrics of all models to determine the best-performing model.

### 9. Visualization

Generate:

- Actual vs Predicted Value Plot
- Performance Comparison Charts

## Results

The trained models were compared based on RMSE and R² Score. The comparison helped identify the model that provides the best predictive performance for the California Housing Dataset.

## Key Learning Outcomes

- Understanding Feature Engineering
- Applying Feature Scaling Techniques
- Training Multiple Machine Learning Models
- Model Performance Evaluation
- Regression Model Comparison
- Data Visualization for Machine Learning
