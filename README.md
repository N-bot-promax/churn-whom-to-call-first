# Customer churn: whom to call first

A phone company can call 300 customers a month. Which ones are most likely to leave, and how do you know if the calls work?

**Result:** in the final test, on customers the model had never seen, 52 of the 60 with the highest risk had really left. That is 86.7%, against 26.5% if you pick by chance.

- [Executive review](Telco_Executive_Review.pdf): the decision on two pages
- [Notebook](Telco_Analysis_Notebook.ipynb): the full analysis with code and charts

## What the project does

1. Compares logistic regression, random forest and gradient boosting with cross-validation.
2. Tests the chosen random forest once on 1,409 unseen customers (ROC-AUC 0.864).
3. Ranks the 5,174 current customers and makes a call list of 300.
4. Picks 90 of the 300 at random. They get no call, so the company can measure if calling keeps people.

## What the data shows

| Group | Share that left |
| --- | --- |
| All customers | 26.5% |
| Month-to-month contract | 42.7% |
| Month-to-month contract with fiber optic | 54.6% |
| Two-year contract | 2.8% |

## Limits

- The data is a snapshot without dates, so "leaves within a month" is an assumption.
- No calls have been made. The model finds risky customers. Only the comparison group can show if calling them helps.
- The list is short, so it holds only about 14% of all leavers in the test (52 of 374). It finds none with a one-year or two-year contract.

## How it was made

An AI agent workflow wrote the code and the first version of the texts. I made the key decisions: which customers count as churn, which model to use, the random no-call group, and how success is measured. I also corrected the AI where its success check was backwards.

## Run it

```
pip install -r requirements.txt
```

Then open `notebook/Analysis_Notebook.ipynb` and run it from top to bottom.

## Data

IBM sample dataset with 7,043 telecom customers, from [IBM/telco-customer-churn-on-icp4d](https://github.com/IBM/telco-customer-churn-on-icp4d) (Apache License 2.0).
