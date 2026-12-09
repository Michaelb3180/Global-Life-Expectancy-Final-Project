
# Predicting Global Life Expectancy: The Role of Economic Development and Healthcare

DS-201: Principles of Data Science  
Lafayette College | Fall 2026  
Author: Michael Barrera-Hernandez

## Project Overview

This project examines how economic, healthcare, and social development indicators can be used to predict life expectancy across countries.

Using data from the World Bank's World Development Indicators from 2010 to 2023, this project applies the data science process to explore global disparities in life expectancy and evaluate the predictive performance of multiple linear regression and random forest regression.

## Research Question

To what extent can economic, healthcare, and social development indicators predict life expectancy across countries?

## Dataset

- Source: World Bank World Development Indicators
- Time period: 2010–2023
- Final observations: 1,879
- Countries and territories: 182

### Predictor Variables

- GDP per capita
- Healthcare expenditure per capita
- Secondary school enrollment
- Access to basic sanitation services
- Access to basic drinking water services

## Methodology

1. Business Understanding
2. Data Collection and Understanding
3. Data Preparation
4. Exploratory Data Analysis
5. Machine Learning
6. Model Evaluation
7. Deployment

## Key Findings

- Sanitation access demonstrated the strongest correlation with life expectancy (0.85).
- Healthcare expenditure had the highest permutation importance in the random forest model.
- Multiple linear regression slightly outperformed random forest regression when predicting life expectancy in previously unseen countries.
- The linear regression model predicted life expectancy with an average absolute error of approximately 2.43 years.

## Model Performance

| Model | RMSE | MAE | R-squared |
|---|---:|---:|---:|
| Linear Regression | 3.237 | 2.429 | 0.790 |
| Random Forest | 3.389 | 2.492 | 0.769 |



## Key Visualizations

### Correlation Analysis

![Correlation Matrix](./Correlation.png)

Sanitation access demonstrated the strongest correlation with life expectancy (0.85), followed by drinking water access (0.79) and secondary school enrollment (0.76).

### Actual vs. Predicted Life Expectancy

![Model Predictions](./Predictions.png)

Multiple linear regression slightly outperformed random forest regression when predicting life expectancy in previously unseen countries.

### Random Forest Variable Importance

![Variable Importance](./variable_importance.png)

Healthcare expenditure demonstrated the highest permutation importance within the random forest model, followed by education and sanitation access.



## Policy Implications

The findings highlight the importance of considering economic development, healthcare investment, education, and access to basic services when addressing global disparities in life expectancy.

The results demonstrate predictive relationships rather than causal relationships.




## Project Resources

- [R Markdown Source Code](global_life_expectancy.Rmd)
- [GitHub Pages Website](https://michaelb3180.github.io/Global-Life-Expectancy-Final-Project/)
- [Interactive Cloud Environment (Posit Cloud)](https://posit.cloud/content/13517593)
- [Tutorial Video](https://youtu.be/KCfjyWdT1x4)
- [Presentation Video](https://youtu.be/YO0_QWrVT58)



## Data Source

[World Bank World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)
