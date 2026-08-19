# What Drives the Price of a Car?

## Summary of Findings

This project analyzes a dataset of 426K used car listings from Kaggle to figure out what features matter most when it comes to used car pricing. The goal was to provide actionable recommendations to a used car dealership.

**Key findings:**
- **Vehicle age** is the single biggest price driver. Newer cars sell for significantly more.
- **Mileage** is right behind it. Lower odometer readings = higher prices.
- **Fuel type** matters. Diesel and electric vehicles tend to carry a premium.
- **Vehicle type** plays a big role. Trucks and pickups hold value better than sedans.
- **Brand** has a clear impact. Some manufacturers consistently command higher prices.

**Models used:** Linear Regression, Ridge Regression (with GridSearchCV), and Lasso Regression (with GridSearchCV). All three performed similarly, with Ridge selected as the best model due to its ability to handle multicollinearity from one hot encoded features.

**Recommendation:** Focus on stocking newer, low mileage trucks and SUVs from popular brands. That's what consumers value the most.

## Notebook

The full analysis can be found in [prompt_II.ipynb](prompt_II.ipynb).
