# Student Academic Performance Analysis Using Python

## Project Overview

This project explores student academic performance using Python, data analysis, data visualization, and machine learning.

The goal is to identify patterns in students' Mathematics, Reading, and Writing scores and investigate how different factors relate to academic performance.

The project also develops machine learning models to predict Mathematics scores using student background information and examination results.

## Project Objectives

- Explore and understand the student performance dataset.
- Clean and prepare the data for analysis.
- Perform Exploratory Data Analysis (EDA).
- Visualize academic performance patterns.
- Examine relationships between examination scores.
- Build and evaluate machine learning models.
- Compare predictions using full features and background-only features.

## Dataset

The dataset contains **1,000 student records** and eight columns:

- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch
- Test Preparation Course
- Mathematics Score
- Reading Score
- Writing Score

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Workflow

1. Data loading and inspection.
2. Data cleaning and preparation.
3. Exploratory Data Analysis.
4. Data visualization.
5. Correlation analysis.
6. Feature engineering and preprocessing.
7. Machine learning model development.
8. Model evaluation and comparison.

## Data Cleaning

The dataset was inspected for missing values and duplicate records.

Results:

- Total records: 1,000
- Total columns: 8
- Missing values: 0
- Duplicate records: 0

The dataset was already clean, so no records needed to be removed.

## Exploratory Data Analysis

### Average Scores

| Subject | Average Score |
|---|---:|
| Mathematics | 66.09 |
| Reading | 69.17 |
| Writing | 68.05 |

### Key Findings

- Female students achieved higher average Reading and Writing scores, while male students achieved higher average Mathematics scores.
- Students whose parents had a master's degree recorded the highest average scores across the three subjects.
- Students who completed the test preparation course achieved higher average scores in all three subjects.
- Students receiving standard lunch recorded higher average scores than those receiving free/reduced lunch.
- Group E recorded the highest average scores across all three subjects in the dataset.

These findings describe patterns in the dataset and should not be interpreted as proof of cause and effect.

## Correlation Analysis

| Relationship | Correlation |
|---|---:|
| Mathematics and Reading | 0.818 |
| Mathematics and Writing | 0.803 |
| Reading and Writing | 0.955 |

Reading and Writing scores showed a particularly strong positive correlation.

## Machine Learning

The project used Linear Regression to predict Mathematics scores.

### Experiment 1: Full-Feature Model

The model used seven input features:

- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch
- Test Preparation Course
- Reading Score
- Writing Score

An 80/20 train-test split was used, giving 800 training records and 200 testing records.

### Experiment 2: Background-Only Model

This experiment used five background features:

- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch
- Test Preparation Course

Reading and Writing scores were excluded to examine how well background information alone could predict Mathematics scores.

### Model Evaluation Results

| Metric | Full-Feature Model | Background-Only Model |
|---|---:|---:|
| MAE | 4.21 | 11.27 |
| MSE | 29.10 | 200.51 |
| Test R² | 0.8804 | 0.1760 |
| Cross-Validation R² | 0.8686 | 0.2392 |

### Interpretation

The full-feature Linear Regression model performed considerably better than the background-only model.

The full model achieved an R² score of 0.8804, while the background-only model achieved 0.1760 on the test set.

This suggests that Reading and Writing scores provide important predictive information when estimating Mathematics scores in this dataset.

### Cross-Validation

Five-fold cross-validation was used to assess model performance across different training subsets.

- Full-feature model mean R²: 0.8686
- Background-only model mean R²: 0.2392

The results support the observation that the full-feature model performs better in this experiment.

## Key Project Lessons

Through this project, I gained practical experience in:

- Loading and inspecting datasets with Pandas.
- Identifying missing values and duplicate records.
- Performing exploratory data analysis.
- Creating visualizations using Matplotlib and Seaborn.
- Understanding correlations between numerical variables.
- Preparing categorical and numerical features for machine learning.
- Using ColumnTransformer and OneHotEncoder.
- Building machine learning pipelines.
- Training Linear Regression and Random Forest models.
- Evaluating models using MAE, MSE, and R².
- Applying cross-validation.
- Comparing models using different feature sets.

## Limitations

- The analysis uses one dataset containing 1,000 student records.
- The findings may not represent all schools or student populations.
- Relationships identified in the data do not establish causation.
- Model performance may differ when applied to new datasets.

## Future Improvements

- Experiment with additional machine learning algorithms.
- Perform hyperparameter tuning.
- Explore feature selection techniques.
- Develop an interactive dashboard.
- Test models on additional student performance datasets.
- Explore deployment of the prediction model as a web application.

## Repository Structure

```text
Student Academic Performance Analysis/
│
├── README.md
├── analysis.ipynb
├── requirements.txt
│
└── data/
    └── StudentsPerformance.csv
```

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/Izumahbenjamin2006/Student-Academic-Performance-Analysis.git
```

Navigate into the project folder:

```bash
cd Student-Academic-Performance-Analysis
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `analysis.ipynb` to explore the analysis.

## Author

**Izumah Benjamin Oshoke**

Computer Engineering Student | Aspiring Data Scientist and AI Engineer

GitHub: [Izumahbenjamin2006](https://github.com/Izumahbenjamin2006)

## Acknowledgements

Thanks to the creators and providers of the Student Performance dataset for making it available for educational and analytical purposes.