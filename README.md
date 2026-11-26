# California Housing Price Prediction

## Project Overview

This project focuses on predicting median house values in California using Machine Learning techniques.

The project uses the California Housing dataset available through Scikit-learn. It involves Exploratory Data Analysis (EDA), data visualization, feature analysis, and predictive modeling to understand the factors influencing housing prices.

The project was developed and executed using **Python in Google Colab**.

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

- Dataset inspection using `head()`, `info()`, and `describe()`.
- Missing value analysis.
- Duplicate value checking.
- Statistical analysis of numerical features.
- Distribution analysis using histograms.
- Correlation analysis using a heatmap.
- Identification of important relationships between features and the target variable.

## Key Findings

- Median income (`MedInc`) shows a strong positive relationship with median house value.
- Housing values vary significantly across different geographical locations.
- The target variable has an upper cap at approximately 5.0, representing $500,000.
- This upper cap is an important dataset limitation when interpreting model predictions.
- Housing prices are influenced by multiple factors, including income, location, and housing characteristics.

## Machine Learning

This project uses a regression-based Machine Learning approach to predict median house values.

The workflow includes:

1. Data preprocessing.
2. Feature selection.
3. Train-test split.
4. Model training.
5. Prediction.
6. Model evaluation.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Cloud-based development and execution environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Scikit-learn | Dataset loading and Machine Learning |

## Development Environment

The project was developed and executed using **Google Colab**, a cloud-based Python notebook environment.

Google Colab was used for:

- Writing and executing Python code.
- Loading and exploring the California Housing dataset.
- Performing data cleaning and preprocessing.
- Conducting Exploratory Data Analysis.
- Creating data visualizations.
- Developing and evaluating the Machine Learning model.

## Project Structure

```text
California-Housing-Price-Prediction/
│
├── California_Housing_Analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Execution

### Running the Project Using Google Colab

This project can be executed directly in Google Colab without setting up a local Python environment.

1. Clone or download this GitHub repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook**.
4. Upload `California_Housing_Analysis.ipynb`.
5. Once the notebook opens, select **Runtime → Run all** to execute the cells sequentially.

### Running the Project Locally (Optional)

The notebook can also be executed in a local Python environment.

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/California-Housing-Price-Prediction.git
```

**Step 2: Navigate to the project directory**

```bash
cd California-Housing-Price-Prediction
```

**Step 3: Install the required libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Open the notebook**

```bash
jupyter notebook
```

Open `California_Housing_Analysis.ipynb` and run the cells sequentially.

## Conclusion

This project demonstrates the application of Exploratory Data Analysis and Machine Learning techniques to understand and predict housing prices.

It highlights the importance of data visualization, feature analysis, and model evaluation in solving regression problems. Working with this dataset also provides insights into the limitations of real-world data and their impact on predictive modeling.

## Author

**Data Science Learner**

Skills: Python | SQL | Pandas | NumPy | Exploratory Data Analysis | Machine Learning | Data Analytics
