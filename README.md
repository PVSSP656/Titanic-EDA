# Titanic Survival — Exploratory Data Analysis

An exploratory analysis of the Kaggle Titanic passenger dataset, using Python to investigate how survival outcomes varied across passenger characteristics.

The project focuses on data quality, descriptive statistics, and visual exploration—not on claiming a deployable prediction system.

## Questions explored

- How did survival differ by passenger sex and passenger class?
- What patterns appear across age groups and fare ranges?
- Which variables show relationships with survival in this dataset?
- How do missing values and feature distributions affect interpretation?

## Analysis workflow

1. Inspect the dataset structure and data types.
2. Examine missing values and decide how to handle them.
3. Explore survival rates across selected categorical variables.
4. Visualize age, fare, and passenger-class distributions.
5. Inspect relationships among numerical variables.

## Tools

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Repository contents

- `titanic_cleaned_edited.ipynb` — exploratory analysis notebook
- `train.csv` — training data supplied for the Kaggle Titanic competition

## Run locally

```bash
git clone https://github.com/PVSSP656/Titanic-EDA.git
cd Titanic-EDA
python -m pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook titanic_cleaned_edited.ipynb
```

## Interpretation and limitations

This is a descriptive analysis of the supplied training dataset. Associations between variables and survival do not establish causation. The dataset reflects a specific historical passenger sample and should not be treated as representative of broader populations.

Any imputation, grouping, or filtering decisions in the notebook affect the resulting summaries. Review the notebook cells alongside the plots before relying on an individual finding. The project does not currently claim an independently validated predictive model.

## Author

**P. V. S. Subramanya Prasad**  
Integrated MSc Mathematics student | Interested in statistical analysis and machine learning
