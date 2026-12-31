# Regork Telecom | Customer churn prediction

**Yen (Ellie) Phan** · University of Cincinnati · BANA 4080 Data Mining

If the retention team can contact 100 customers, who should it reach first? I compared three classifiers on 6,000 labeled records, then used a tuned random forest to rank 1,000 additional customers for a retention pilot.

[Interactive dashboard](https://ellieephan.github.io/Regork-Telecom-Churn/) · [Business report](https://ellieephan.github.io/Regork-Telecom-Churn/report.html) · [Python notebook](Yen_Phan_Telecom_Churn.ipynb)

![Historical churn by contract and the top 100 outreach scores](preview.svg)

## What the ranking shows

All 100 highest scores belong to month-to-month customers. Their mean score is **26.66%**, compared with **10.06%** across the full scoring pool. Expanding to 300 contacts brings the mean down to **21.13%**. The dashboard lets you change the outreach limit in increments of 50.

## How I evaluated the models

| Objective | Model | Result |
| --- | --- | --- |
| Classify departures at the default threshold | Decision tree | Best cross-validation F1 of 0.215, holdout F1 of 0.176 |
| Rank customers for outreach | Tuned random forest | Best mean ROC AUC of 0.784 in five-fold model selection |

The metrics answer different questions. The scoring pool has no outcome labels. Its scores do not measure actual departures or the effect of an offer.

## What to test

Randomly assign high-scoring customers to outreach or usual service. Compare 60-day churn and retained margin after contact and incentive costs. Check whether the model improves on targeting month-to-month customers alone before expanding.

## Reproduce the analysis

Use Python 3 with pandas, NumPy and scikit-learn. Keep the [training data](customer_retention_training.csv) and [unlabeled features](test_features.csv) beside the notebook. Run the last cell alone with the supplied [predictions](predictions.csv) to reproduce the dashboard summaries. Running the full notebook refits the models and overwrites the predictions. IDs are one-based row positions, so preserve the order of the features file.

The notebook retains the original coursework and adds an outreach analysis. The optional split after tuning is not independent validation. The data is provided for this academic case study.
