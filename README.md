# Indian Kids Screen Time Analysis and Prediction

An exploratory data analysis and machine learning project that studies children's daily screen time and tests whether it can be predicted from basic details about the child.

## Objective
- Explore screen time patterns among children aged 8 to 18
- Predict average daily screen time using machine learning
- Compare the performance of different models

## Dataset
`Indian_Kids_Screen_Time.csv.xlsx` has 9,712 records and 8 columns.

| Column | Description |
|---|---|
| Age | Age of the child |
| Gender | Male or female |
| Avg_Daily_Screen_Time_hr | Average daily screen time in hours (target) |
| Primary_Device | Smartphone, TV, laptop or tablet |
| Exceeded_Recommended_Limit | Whether screen time exceeded the recommended limit |
| Educational_to_Recreational_Ratio | Ratio of educational to recreational use |
| Health_Impacts | Reported effects, such as poor sleep or eye strain |
| Urban_or_Rural | Area of residence |

## Workflow
1. Data loading and cleaning
2. Univariate, bivariate and multivariate analysis
3. Encoding, scaling and train-test split (80/20)
4. Model training and evaluation
5. K-Means clustering
6. Interactive demo with Gradio

## Results

| Model | Test result |
|---|---|
| Linear Regression | R² = 0.02 |
| Decision Tree Regressor | R² = -0.45 |
| Random Forest Regressor | R² = -0.26 |
| Logistic Regression (high or low screen time) | Accuracy = 54% |

## Key Findings
- Age, gender, device, education ratio and area explain very little of a child's screen time.
- Early models scored close to 100% because of **data leakage**. Some input columns were derived from, or resulted from, the target.
- After removing `PCA1`, `PCA2`, `Exceeded_Recommended_Limit` and `Health_Impacts` from the inputs, the scores reflect real performance.

## Tools Used
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Gradio, Google Colab

## How to Run
1. Download the notebook and dataset from this repository.
2. Open the notebook in [Google Colab](https://colab.research.google.com).
3. Run the first cell and upload `Indian_Kids_Screen_Time.csv.xlsx`.
4. Run the remaining cells in order.
