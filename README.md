# ml_workflow_assignment


ML Workflow Assignment

Task 1

Label column:
"repeat_purchase_flag"
This column is the target variable because it indicates whether the customer made a repeat purchase within 30 days, which the model aims to predict.

Data leakage column:
"discount_used_on_repeat_order"
This column introduces data leakage because it contains information about the repeat purchase event, which occurs after the prediction point.


Task 2

Step 1: Exploratory Data Analysis (EDA)
EDA is important to understand the dataset, identify missing values, detect outliers, and analyze relationships between features before building a model.

Step 2: Train-Test Split (and baseline model)
Splitting the data into training and testing sets ensures proper evaluation of the model on unseen data and helps prevent overfitting.
