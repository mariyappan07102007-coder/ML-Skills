# Week 1 – Sales Prediction Using Simple Linear Regression

## Author
**Mariyappan I**

## Project Details
- **Subject:** Machine Learning
- **Week:** 1
- **Platform:** Jupyter Notebook
- **Dataset:** Superstore Dataset – Final
- **Repository name:** `Week-1-Sales-Prediction`

## Objective
To implement a basic Linear Regression model using a real-world retail dataset and predict sales based on numerical input features.

## Dataset
The project uses `Sample - Superstore.csv`, which contains retail transaction information such as order details, customer segments, product categories, quantity, discount, sales, and profit.

Dataset source: [Superstore Dataset – Final (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

The supplied CSV contains **9,994 rows and 21 columns**.

## Input and Target
- **Input features (X):** `Quantity`, `Discount`
- **Target variable (y):** `Sales`

## Technologies and Libraries
- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Scikit-learn

## Implementation Steps
1. Import the required Python libraries.
2. Load the CSV dataset using Pandas.
3. Explore the dataset using `head()`, `shape`, column names, and data types.
4. Select `Quantity` and `Discount` as input features.
5. Select `Sales` as the target variable.
6. Split the dataset into training and testing sets using `train_test_split()` (80% training and 20% testing).
7. Create and train a `LinearRegression()` model using `fit()`.
8. Predict sales values using `predict()`.
9. Evaluate the model using Mean Absolute Error (MAE) and R² Score.
10. Plot actual sales against predicted sales.

## How to Run
1. Install Python and Jupyter Notebook.
2. Install the required libraries:

   ```bash
   pip install pandas matplotlib scikit-learn notebook
   ```

3. Keep `Week1_Sales_Prediction.ipynb` and `Sample - Superstore.csv` in the same folder.
4. Open a terminal in that folder and run:

   ```bash
   jupyter notebook
   ```

5. Open `Week1_Sales_Prediction.ipynb` and choose **Run All**.

## Expected Output
The notebook displays:
- First five rows of the dataset
- Dataset shape, column names, and data types
- Selected input features (X) and target variable (y)
- Training and testing dataset shapes
- Predicted sales values
- Mean Absolute Error (MAE)
- R² Score
- Actual vs. predicted sales scatter plot

The exact metric values are generated when the notebook is run with the dataset and the specified train/test split.

## Repository Files
```text
Week-1-Sales-Prediction/
├── Week1_Sales_Prediction.ipynb
├── README.md
└── Sample - Superstore.csv   # Optional if you provide the Kaggle dataset link
```

## Learning Outcomes
- Load and explore a real-world dataset using Pandas.
- Identify input features and a target variable.
- Understand training and testing datasets.
- Implement a Linear Regression model using Scikit-learn.
- Predict sales using a trained model.
- Evaluate model performance using MAE and R² Score.
- Organize and submit a project using GitHub.

## GitHub Submission
1. Create a **public** GitHub repository named `Week-1-Sales-Prediction`.
2. Upload the notebook and this README file.
3. Upload `Sample - Superstore.csv` if permitted; otherwise include the Kaggle dataset link.
4. Confirm that the notebook code and outputs are visible on GitHub.
5. Submit the repository URL for evaluation.
