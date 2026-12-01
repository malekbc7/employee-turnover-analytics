# Employee Turnover Analytics

This project finds which employees are likely to leave, and why, so HR can talk to them before they leave instead of after.

## The problem

When someone quits, the company pays for recruitment, training and the time lost while the role is empty. HR currently reacts after the resignation. This project spots the risk early and points to what can be done about it.

The real question is not "who will quit" but "which people should be spoken to".

## The data

- From Kaggle: HR Analytics, file HR_comma_sep.csv
- 14,999 employees, 10 columns
- Target column: left, where 0 means stayed and 1 means left. 23.8% of people left.

| Column | What it means |
|---|---|
| satisfaction_level | How happy the employee is at work, 0 to 1 |
| last_evaluation | The last performance score, 0 to 1 |
| number_project | How many projects the employee has |
| average_montly_hours | Average hours worked per month |
| time_spend_company | Years at the company |
| Work_accident | Whether the employee had an accident at work |
| left | Target, 1 if the employee left |
| promotion_last_5years | Promotions in the last five years |
| sales | Department |
| salary | Salary band, low, medium or high |

## Steps taken

1. Checked the data for missing values, duplicates and odd values
2. Explored it with a correlation heatmap, distribution plots and turnover by segment
3. Used K-Means to group the employees who left into types
4. Prepared the data: text columns turned into numbers, split 80:20, SMOTE applied to the training set only
5. Trained three models, Logistic Regression, Random Forest and Gradient Boosting, each with 5 fold cross validation
6. Compared them with ROC curves and confusion matrices, then chose which metric matters
7. Predicted the probability of leaving for each employee, placed them into four risk zones and wrote recommendations

SMOTE was kept inside the cross validation pipeline instead of being applied once at the start, so no made up rows end up in the parts used for testing.

## Findings

**1. How happy someone is matters most, and how well they perform barely matters at all.**
Correlation with leaving: satisfaction -0.39, performance 0.01. Leavers and stayers have almost the same average performance score, 0.718 against 0.715. Good and bad performers leave at similar rates.

**2. Turnover by number of projects is a U shape.**

| Projects | Who left |
|---|---|
| 2 | 65.6% |
| 3 | 1.8% |
| 4 | 9.4% |
| 5 | 22.2% |
| 6 | 55.8% |
| 7 | 100.0% |

Too few projects and people leave. Too many projects and people leave. 3 to 4 is where people stay.

**3. The people who left fall into three types.**

| Type | How many | Satisfaction | Performance | Description |
|---|---|---|---|---|
| Burnt out | 939 | 0.11 | 0.87 | 272 hours a month, 6 or more projects |
| Poached | 965 | 0.81 | 0.92 | Happy, strong performers, about 5 years at the company |
| Underworked | 1,667 | 0.41 | 0.52 | 151 hours a month, only 2 projects |

**4. This is not a straight line problem, and tree models handle it better.** Random Forest scored AUC 0.991 against 0.829 for Logistic Regression. The U shape and the way satisfaction and performance combine cannot be captured with a straight line.

**5. The risk is very concentrated.** 90.8% of the people who actually left in the test set landed in the High Risk zone. That zone held 652 people, and 648 of them really did leave.

## Results

| Model | ROC AUC | Precision for leavers | Recall for leavers | F1 for leavers |
|---|---|---|---|---|
| Logistic Regression | 0.829 | 0.50 | 0.80 | 0.61 |
| Random Forest | 0.991 | 0.98 | 0.96 | 0.97 |
| Gradient Boosting | 0.988 | 0.93 | 0.93 | 0.93 |

Recall was chosen over precision because the two mistakes do not cost the same. Missing someone who leaves costs a resignation. A false alarm costs one conversation. Precision still matters, because flagging everybody would make the list useless.

## Risk zones and actions

| Zone | Employees | Actually left | Action |
|---|---|---|---|
| Safe, under 20% | 2,186 (72.9%) | 11 | No action needed |
| Low Risk, 20 to 60% | 109 (3.6%) | 7 | Give more meaningful work |
| Medium Risk, 60 to 90% | 53 (1.8%) | 48 | Rebalance workload, discuss promotion |
| High Risk, over 90% | 652 (21.7%) | 648 | Act now, but differently for each type |

Inside the High Risk zone the answer depends on how happy the person is:

- Unhappy ones, the burnt out group. Cut their workload now. They are exhausted, not bored, so a team building day will not fix it.
- Happy ones, the poached group. They are not unhappy, they are leaving for a better offer. So offer one: a bonus, a new role or a promotion.

Priority should go by expected cost, that is the probability multiplied by what it costs to replace that role, rather than by probability alone.

## Dashboard

[Power BI dashboard in progress]

## Repository contents

- README.md
- Employee_Turnover_Analytics.ipynb
- HR_comma_sep.csv
- requirements.txt

## How to run


Open Employee_Turnover_Analytics.ipynb and run all the cells. It reads HR_comma_sep.csv from the same folder.

## Tools

Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, imbalanced-learn

## Limitations

- The data is one snapshot with no dates, so trends over time cannot be checked.
- The shortest time at the company in this data is 2 years, so new hires are not covered.
- The 3,008 duplicate rows were kept. SMOTE builds new rows from the nearest neighbours, and with duplicates around, some of those new rows can look a lot like ones that already exist.
- This shows what goes together, not what causes what. Proving that workload causes people to leave would need a proper experiment.
- The scores are most useful at group level. They should start a conversation, not decide someone's future.

## Next steps

- Build the Power BI dashboard on top of the scored data
- Add feature importance or SHAP to explain a single prediction
- Move the cleaning steps into SQL or dbt and run the scoring on a schedule
- Test the recommendations on a pilot group of employees and measure the change in turnover
