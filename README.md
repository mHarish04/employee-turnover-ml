Project Objective Recap

The primary objective of this project was to develop a machine learning model that predicts employee turnover (attrition) based on organizational and behavioral factors such as satisfaction level, evaluation score, working hours, number of projects, and salary.

The analysis involved:

Data quality checks and exploratory data analysis (EDA)

Clustering to understand employee groupings

Model training and evaluation using Logistic Regression, Random Forest, and Gradient Boosting

Class imbalance handling through SMOTE

Probability-based risk categorization and actionable HR insights

Best Model Identification

Based on performance metrics and ROC-AUC analysis, the Random Forest model achieved the best results, with:

Accuracy = 98%

Recall = 0.80

AUC = 0.995

This indicates the model can reliably distinguish employees who are likely to leave from those who will stay, with minimal false positives or false negatives.

While Gradient Boosting offered slightly better generalization, Random Forest was chosen as the final model due to its superior predictive accuracy and interpretability.


Key Insights from Model Predictions

Employees with low satisfaction levels, extreme workloads (too high or too low), and limited promotion history were the most likely to leave.

The probability distribution showed two clear groups — employees confidently predicted to stay (low probabilities near 0) and employees highly likely to leave (probabilities near 1).

Using model-predicted probabilities, employees were categorized into four risk zones:

🟩 Safe Zone (<20%) — Majority of employees, stable and satisfied

🟨 Low Risk (20–60%) — Potentially disengaged but manageable

🟧 Medium Risk (60–90%) — Early warning signs of dissatisfaction

🟥 High Risk (>90%) — Critical employees likely to leave soon

Recommended Retention Strategies
Risk Zone	Suggested HR Action
🟩 Safe Zone	Continue recognition, rewards, and transparent communication.
🟨 Low-Risk Zone	Strengthen engagement programs and provide development opportunities.
🟧 Medium-Risk Zone	Conduct focused retention interviews, identify workload or growth issues.
🟥 High-Risk Zone	Offer tailored retention plans — compensation adjustments, mentorship, or fast-track promotions.

These interventions allow HR teams to prioritize efforts and reduce overall attrition by focusing on employees most likely to leave.
