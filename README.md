Red Wine Quality Analysis
Project Overview
This project performs exploratory data analysis (EDA) on the Red Wine Quality dataset using Python. It examines the physicochemical properties of red wine, explores their distributions, and investigates how these properties are related to wine quality ratings.

The analysis is documented in the Jupyter Notebook red_wine_analysis.ipynb.
Dataset
- Dataset file expected by the notebook: winequality-red.csv
- Rows: 1,599
- Columns: 12
- Dataset source: UCI Machine Learning Repository – Wine Quality Dataset
Dataset Columns
Column	Description
fixed acidity	Amount of non-volatile acids in wine
volatile acidity	Amount of volatile acids in wine
citric acid	Amount of citric acid in wine
residual sugar	Amount of sugar remaining after fermentation
chlorides	Amount of salt in wine
free sulfur dioxide	Amount of free sulfur dioxide
total sulfur dioxide	Total amount of sulfur dioxide
density	Density of wine
pH	Acidity or alkalinity level
sulphates	Amount of sulphates in wine
alcohol	Alcohol percentage by volume
quality	Sensory quality score of wine
Project Objectives
- Inspect the red wine dataset and understand its structure.
- Check missing values and duplicate records.
- Review data types and descriptive statistics.
- Analyse the distribution of wine quality scores.
- Explore relationships between physicochemical properties.
- Identify potential outliers in numerical columns.
- Examine how alcohol content and acidity relate to quality.
- Calculate and interpret correlations between features.
- Present findings using suitable tables and visualizations.
Technologies and Libraries
- Python – Programming language used for analysis.
- Jupyter Notebook – Interactive environment for code and results.
- Pandas – Data loading, cleaning, grouping, and aggregation.
- NumPy – Numerical operations.
- Matplotlib – Chart creation.
- Seaborn – Statistical data visualization.
Repository Structure
Keep the notebook and dataset in the same folder.
Red-Wine-Quality-Analysis/
│
├── red_wine_analysis.ipynb
├── winequality-red.csv
└── README.md


The notebook reads the CSV file named winequality-red.csv. If your dataset has a different filename, update the file path in the notebook.
Installation
Install the required packages if they are not already installed:
pip install pandas numpy matplotlib seaborn jupyter


How to Run
1. Download or clone this repository.
2. Place red_wine_analysis.ipynb and winequality-red.csv in the same folder.
3. Open a terminal or command prompt in that folder.
4. Start Jupyter Notebook:
jupyter notebook


5. Open red_wine_analysis.ipynb.
6. Run the notebook cells from top to bottom.
Analysis Highlights
The notebook explores:
- Dataset overview and descriptive statistics.
- Data quality checks, including missing values and duplicates.
- Feature distributions and potential outliers.
- Wine quality score distribution.
- Correlations between physicochemical properties.
- Relationships between selected features and wine quality.
Conclusion
This project uses exploratory data analysis to understand the characteristics of red wine samples and examine how physicochemical properties are associated with wine quality ratings.

The analysis provides a foundation for further work, such as building a machine learning model to predict wine quality.
Author
Aritra Chakrabarty
