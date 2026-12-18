
# Student Performance Analysis – Regression & Statistical Modeling

## Project Overview

This project analyzes student academic performance using statistical analysis, correlation analysis, and multiple linear regression.

Using a dataset of 1,000 student records, the project investigates how student background and preparation-related factors are associated with academic performance in mathematics, reading, and writing.

The primary objective is to understand patterns in student performance and quantify the relationships between categorical student characteristics and examination scores.

## Project Objectives

- Analyze student performance across three academic subjects.
- Calculate an overall academic performance score.
- Examine correlations between mathematics, reading, and writing scores.
- Investigate performance differences across student background categories.
- Apply multiple linear regression to estimate associations with overall performance.
- Evaluate regression coefficients using statistical inference.
- Compare regression results across individual subjects.
- Examine regression assumptions using diagnostic techniques.
- Present analytical findings through Tableau.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook
- Tableau

## Dataset Description

**Dataset:** StudentsPerformance.csv

The dataset contains 1,000 student records with 8 original variables.

### Student Background Variables

| Variable | Description |
|---|---|
| gender | Student gender |
| race/ethnicity | Student group classification |
| parental level of education | Parent's highest education level |
| lunch | Type of lunch received |
| test preparation course | Whether the student completed the preparation course |

### Academic Performance Variables

| Variable | Description |
|---|---|
| math score | Mathematics examination score |
| reading score | Reading examination score |
| writing score | Writing examination score |

## Project Structure

```text
Student-Performance/
│
├── Data/
│   └── StudentsPerformance.csv
│
├── Notebook/
│   └── student_performance_regression_analysis.ipynb
│
├── Results/
│   ├── overall_score_regression_coefficients.csv
│   ├── student_score_correlation_matrix.csv
│   └── subject_regression_summary.csv
│
├── Visualisation/
│   └── Visualisation.twb
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Data Science Workflow

### 1. Data Acquisition

Import the student performance dataset using Pandas.

### 2. Data Understanding and Validation

- Examine dataset dimensions.
- Inspect column names and data types.
- Identify missing values.
- Check duplicate records.
- Generate descriptive statistics.
- Validate numerical score ranges.

### 3. Feature Engineering

Create a new variable called `overall_score`.

The overall score is calculated as the average of the three academic subject scores:

```python
df["overall_score"] = df[
    ["math_score", "reading_score", "writing_score"]
].mean(axis=1)
```

Each subject contributes equally to the overall score.

### 4. Exploratory Data Analysis

Explore academic performance through:

- Overall score distribution.
- Subject score distributions.
- Pearson correlation matrix.
- Average overall performance across gender.
- Performance differences across race/ethnicity groups.
- Parental education comparisons.
- Lunch category comparisons.
- Test preparation course comparisons.

### 5. Correlation Analysis

Use Pearson correlation to investigate linear relationships between:

- Mathematics and reading scores.
- Mathematics and writing scores.
- Reading and writing scores.
- Individual subject scores and overall performance.

### 6. Multiple Linear Regression

Develop a regression model to investigate the relationship between overall academic performance and five categorical predictors:

- Gender
- Race/ethnicity
- Parental level of education
- Lunch type
- Test preparation course

Categorical variables are transformed using One-Hot Encoding.

The dataset is divided into training and testing sets using an 80:20 split with random_state=42.

Model evaluation metrics include:

- R-squared
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### 7. Statistical Inference

Use Statsmodels Ordinary Least Squares (OLS) regression to examine:

- Regression coefficients.
- Standard errors.
- t-statistics.
- P-values.
- 95% confidence intervals.

Coefficients represent estimated score differences relative to reference categories, holding the other included predictors constant.

### 8. Subject-Specific Regression

Develop separate regression models for:

- Mathematics
- Reading
- Writing

Compare their R-squared, adjusted R-squared, F-statistic p-values, and observation counts.

### 9. Regression Diagnostics

Evaluate the overall-score OLS model using:

- Residuals vs. fitted values plot.
- Q-Q plot.
- Variance Inflation Factor (VIF).

These diagnostics help assess model specification, residual behavior, and potential multicollinearity.

## Key Analytical Results

The subject-specific regression models produced the following R-squared values:

| Subject | R-squared |
|---|---:|
| Mathematics | 0.2548 |
| Reading | 0.2273 |
| Writing | 0.3340 |

Among these three subject-specific models, writing had the highest R-squared.

The correlation matrix also showed a strong positive relationship between reading and writing scores (approximately 0.955).

**Note:** Overall score is calculated directly from the three subject scores. Therefore, its high correlations with individual subject scores are partly expected by construction.

These results describe associations in the dataset and do not establish causal relationships.

## Installation and Setup

Clone the repository:

```bash
git clone <your-repository-url>
cd Student-Performance
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment.

Windows:

```bash
.venv\Scripts\activate
```

Mac/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to:

```text
Notebook/student_performance_regression_analysis.ipynb
```

Ensure the dataset is accessible. Place `StudentsPerformance.csv` in the notebook's working directory or update the notebook's data path to point to `Data/StudentsPerformance.csv`.

Run all notebook cells sequentially.

The notebook exports three result files:

- overall_score_regression_coefficients.csv
- student_score_correlation_matrix.csv
- subject_regression_summary.csv

## Tableau Visualization

The project includes a Tableau workbook located in:

```text
Visualisation/Visualisation.twb
```

Open the workbook using Tableau Desktop or Tableau Public.

If the workbook cannot locate the original dataset, reconnect the data source to:

```text
Data/StudentsPerformance.csv
```

## Limitations

- The analysis uses observational data.
- Regression associations should not be interpreted as causal effects.
- The dataset does not include all possible factors influencing academic performance.
- Overall score is a derived variable based on three equally weighted subject scores.
- The subject-specific models use the same categorical predictors and do not include other subject scores as predictors.

## Future Improvements

- Explore interaction effects between student characteristics.
- Compare additional regression specifications.
- Investigate nonlinear relationships.
- Perform subgroup analysis.
- Explore classification approaches for academic performance categories.
- Improve Tableau dashboards with additional analytical insights.

## License

No license has been assigned to this repository.
