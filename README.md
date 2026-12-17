# Task 3 – Linear Regression

## Objective

Build a Linear Regression model to predict salary based on years of experience.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

Salary Data containing:

- Experience Years
- Salary

Total records: 40

## Project Workflow

1. Imported the required Python libraries.
2. Loaded and explored the dataset.
3. Visualized the relationship between experience and salary.
4. Separated input features (X) and target (y).
5. Split the dataset into training and testing sets.
6. Trained a Linear Regression model.
7. Generated salary predictions.
8. Evaluated model performance.
9. Visualized the regression line.
10. Predicted salary for new experience values.

## Model Performance

| Metric                    |      Result |
| ------------------------- | ----------: |
| Mean Absolute Error (MAE) |     6419.91 |
| Mean Squared Error (MSE)  | 48077731.17 |
| R² Score                  |      0.9069 |

The model achieved an R² score of approximately 90.69%, indicating a strong fit on the test dataset.

## Sample Prediction

- Experience: 5 years
- Predicted Salary: 73756.41

## Conclusion

The Linear Regression model successfully learned the relationship between years of experience and salary. It can estimate salaries for new experience values based on the training data.
