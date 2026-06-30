# Bike Sharing Demand Prediction using Multiple Linear Regression

## Project Overview
This project builds a multiple linear regression model to predict daily shared bike demand for BoomBikes using the `day.csv` dataset.

The business objective is to identify the variables that significantly affect bike demand and quantify how well those variables explain demand variations.

## Files Included
- `Bike_Sharing_Assignment.ipynb` - complete notebook with EDA, preprocessing, model building, residual analysis, predictions, and conclusions
- `Linear_Regression_Subjective_Answers.pdf` - answers to all subjective questions
- `README.md` - project summary and run instructions
- `submission_link_template.pdf` - placeholder PDF where you can add your public GitHub repository link before submission
- `plots/` - generated charts used in analysis

## Dataset
Input file used:
- `day.csv`

Additional reference files used:
- `Readme.txt`
- `AI ML Project 2 Instruction.docx`
- `Linear-Regression-Subjective-Questions.pdf`

## Problem Statement
BoomBikes wants to understand the factors driving daily bike rental demand in the American market so management can make better post-lockdown business decisions.

## Approach Summary
1. Loaded and inspected the dataset
2. Converted categorical codes into readable labels
3. Dropped identifier and leakage columns (`instant`, `dteday`, `casual`, `registered`)
4. Created dummy variables with `drop_first=True`
5. Split the data into train and test sets (70:30, random state 100)
6. Applied Min-Max scaling to numeric variables
7. Built a multiple linear regression model
8. Performed iterative feature selection using p-values and VIF
9. Validated the model using residual plots and a Q-Q plot
10. Evaluated model performance on the test set

## Final Model Performance
- Train R-squared: 0.8478
- Adjusted R-squared (train): 0.8422
- Test R-squared: 0.8420

## Final Significant Features
yr, workingday, atemp, hum, windspeed, season_spring, season_winter, mnth_dec, mnth_feb, mnth_jan, mnth_jul, mnth_may, mnth_nov, mnth_sep, weekday_mon, weekday_sat, weathersit_light_snow_rain, weathersit_mist_cloudy

## Top 3 Contributing Features
1. `atemp`
2. `weathersit_light_snow_rain`
3. `yr`

## Key Insights
- Bike demand is substantially higher in 2019 (`yr=1`) than in 2018.
- Pleasant perceived temperature (`atemp`) strongly increases demand.
- Bad weather, especially `light_snow_rain`, significantly reduces rentals.
- Higher humidity and windspeed negatively impact demand.
- Spring has lower demand relative to the dropped baseline season, while winter shows a positive lift in the final model.

## How to Run
1. Keep `day.csv` in the same working location expected by the notebook or update the file path.
2. Open `Bike_Sharing_Assignment.ipynb`.
3. Run the notebook from top to bottom.
4. Review the generated plots and model summary sections.

## Submission Note
After uploading these files to a public GitHub repository, add your GitHub repo link to `submission_link_template.pdf` and submit that file as required by your assignment portal.
