# California Housing Price Prediction

## Project Overview

This project focuses on predicting median house values in California using Machine Learning techniques.

The project uses the California Housing dataset available through Scikit-learn. It includes Exploratory Data Analysis (EDA), data visualization, feature analysis, and predictive modeling to understand the factors influencing housing prices.

## Objectives

- Perform Exploratory Data Analysis on the California Housing dataset.
- Understand the distribution of housing prices and numerical features.
- Analyze correlations between features.
- Identify important factors affecting median house values.
- Build and evaluate a Machine Learning regression model.
- Predict median house values using relevant housing features.

## Dataset

The California Housing dataset contains information collected from the 1990 California census.

It includes approximately 20,640 observations and 8 numerical input features.

### Features

| Feature | Description |
|---|---|
| MedInc | Median income in the block group |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | Population of the block group |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

### Target Variable

**MedHouseVal** – Median house value for the block group, expressed in units of $100,000.

## Exploratory Data Analysis (EDA)

The following EDA techniques were performed:

- Dataset inspection using `head()`, `info()`, and `describe()`
- Missing value analysis
- Duplicate value checking
- Statistical analysis
- Distribution analysis using histograms
- Correlation analysis using a heatmap
- Identification of important relationships between features and the target variable

## Key Findings

- Median income (`MedInc`) shows a strong positive relationship with median house value.
- Housing values vary significantly across different geographical locations.
- The target variable has an upper cap at approximately 5.0, representing $500,000.
- The upper cap in the target variable is an important limitation when interpreting model predictions.
- Housing prices are influenced by multiple factors, including income, location, and housing characteristics.

## Machine Learning

This project uses a regression-based Machine Learning approach to predict median house values.

The workflow includes:

1. Data preprocessing
2. Feature selection
3. Train-test split
4. Model training
5. Prediction
6. Model evaluation

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Evaluation Metrics

The model can be evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Project Structure

```text
California-Housing-Price-Prediction/
│
├── California_Housing_Analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/California-Housing-Price-Prediction.git
```

Navigate to the project directory:

```bash
cd California-Housing-Price-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially to perform the analysis and build the prediction model.

## Conclusion

This project demonstrates the application of Exploratory Data Analysis and Machine Learning in understanding and predicting housing prices.

It highlights the importance of data visualization, feature analysis, and model evaluation in solving real-world regression problems.

## Author

Data Science Learner | Python | Machine Learning | Data Analytics
