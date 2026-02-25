# Logistic Regression — Coronary Heart Disease (CHD) Prediction

A machine learning project demonstrating **Logistic Regression** to predict the probability of Coronary Heart Disease (CHD) based on age.

## Overview

Logistic Regression is used when the probability of an event occurring has to be predicted. In this project, we use a CHD dataset that gives details about the chances of having coronary heart disease given the age of a person.

## Dataset

The dataset (`datasets/chd_data.csv`) contains two columns:
- **age** — Age of the individual
- **chd** — Coronary Heart Disease indicator (0 = No, 1 = Yes)

## Project Structure

```
├── Logistic Regression CHD.ipynb   # Main Jupyter Notebook
├── datasets/
│   └── chd_data.csv                # CHD dataset
├── .gitignore
└── README.md
```

## Steps Covered

1. **Data Loading** — Reading the CHD dataset using Pandas
2. **Feature Engineering** — Visualizing Age vs. CHD using scatter plots
3. **Model Building** — Splitting data (70:30) and training a Logistic Regression model using scikit-learn
4. **Prediction** — Predicting CHD probabilities for new data points
5. **Visualization** — Plotting actual vs. predicted probabilities

## Requirements

- Python 3.x
- numpy
- pandas
- matplotlib
- scikit-learn

## Installation

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

## Usage

```bash
jupyter notebook "Logistic Regression CHD.ipynb"
```

## License

This project is for educational purposes.
