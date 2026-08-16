# ConnectNG Customer Churn Prediction

**A no-code machine learning project built in WEKA, predicting telecom customer churn and turning it into an actionable, fairness-tested retention strategy.**

Prepared by **Musa Umar** | 3MTT Mentorship Program | Group C3 — No Code Azure/WEKA | Mentor: Maryam Sarki

---

## Project Summary

ConnectNG, a telecom company, was losing customers every quarter and only discovering it after they had already switched providers. A previous churn model made things worse by mostly flagging low-spending customers instead of customers with genuine service problems.

This project builds a full churn-prediction pipeline in WEKA — a no-code machine learning tool — to:

1. Predict which customers are likely to churn next billing cycle
2. Identify the real, actionable drivers of churn (not just spending level)
3. Build a practical, capacity-aware call-list threshold for the retention team
4. Test fairness directly — confirming the model targets service problems, not a spending/demographic proxy

Every number in this repo is sourced directly from WEKA screenshots and Excel calculations — nothing is estimated or invented.

---

## Dataset

Telco Customer Churn dataset (Kaggle / UCI)

| Property | Value |
|---|---|
| Instances | 7,043 customers |
| Attributes | 21 (20 after removing customerID) |
| Target variable | Churn (Yes / No) |
| Class distribution | No: 5,174 (73.46%) · Yes: 1,869 (26.54%) |
| Missing values | 11 in TotalCharges — imputed via ReplaceMissingValues |

---

## Tools

- WEKA Explorer — Preprocess, Select Attributes, Classify, Cluster (100% no-code)
- Microsoft Excel — threshold trade-off calculations, subgroup fairness calculations, post-processing of WEKA's raw prediction exports
- No Python / R / SQL used — fully within the No-Code ML program scope

---

## Workflow

Preprocess -> Select Attributes -> Classify -> Evaluate -> Cluster -> Interpret -> Retention Strategy

1. Preprocess — loaded dataset, removed customerID, imputed 11 missing TotalCharges values
2. Select Attributes — ranked all 19 predictor variables by Information Gain
3. Classify — trained and compared 4 supervised models under identical 10-fold stratified cross-validation
4. Evaluate — compared Accuracy, Precision, Recall, F1, ROC AUC, and confusion matrices
5. Cluster — ran SimpleKMeans (k=3, unsupervised) to discover natural customer segments
6. Interpret & Recommend — translated findings into a fairness-tested call-list threshold and retention strategy

---

## Model Results (10-fold cross-validation)

| Model | Accuracy | Churn Recall | Churn F1 | ROC AUC |
|---|---|---|---|---|
| J48 (Decision Tree) | 77.99% | 0.490 | 0.541 | 0.758 |
| Naive Bayes | 72.63% | 0.801 | 0.608 | 0.819 |
| Logistic Regression (selected) | 80.22% | 0.544 | 0.594 | 0.845 |
| Random Forest | 78.73% | 0.487 | 0.549 | 0.821 |

Selected model: Logistic Regression — strongest overall discrimination (ROC AUC) and it outputs calibrated probabilities, needed for the call-list threshold. Naive Bayes is noted as a strong alternative when maximizing recall (catching more real churners) matters more than call-list precision.

---

## Top Churn Drivers (Information Gain)

| Rank | Attribute | Information Gain |
|---|---|---|
| 1 | Contract | 0.1420 |
| 2 | tenure | 0.1101 |
| 3 | OnlineSecurity | 0.0933 |
| 4 | TechSupport | 0.0909 |
| 5 | InternetService | 0.0802 |
| 6 | OnlineBackup | 0.0675 |
| 9 | MonthlyCharges | 0.0626 |
| 10 | TotalCharges | 0.0543 |

Key finding: the top 6 predictive drivers are all service-related — Contract, tenure, and technical support/security variables — not spending. MonthlyCharges and TotalCharges rank 9th and 10th.

---

## Fairness Validation — Directly Tested, Not Assumed

To answer ConnectNG's core concern — "is this model just a proxy for spending?" — Logistic Regression was rebuilt with MonthlyCharges and TotalCharges completely removed.

| Metric | Full Model | Service-Only Model (spend removed) |
|---|---|---|
| Accuracy | 80.22% | 80.22% (unchanged) |
| ROC AUC | 0.845 | 0.843 (-0.002) |

Result: removing spending data entirely changed accuracy by 0.00 percentage points. This is direct evidence that ConnectNG can identify at-risk customers using service and relationship data alone.

A subgroup false-negative-rate check was also run for gender and SeniorCitizen:

| Subgroup | False Negative Rate |
|---|---|
| Male | 46.8% |
| Female | 44.3% |
| SeniorCitizen = Yes | 31.5% |
| SeniorCitizen = No | 50.3% |

Gender showed no meaningful disparity (2.5pp gap). SeniorCitizen showed a real 18.8pp gap, flagged for ongoing monitoring rather than asserted as bias.

---

## Customer Segmentation (SimpleKMeans, k=3, unsupervised)

| Segment | Size | Actual Churn Rate | Profile |
|---|---|---|---|
| Cluster 0 | 48% | 43.4% | Short tenure, no add-ons, month-to-month, Fiber optic |
| Cluster 1 | 22% | 7.4% | No internet service, two-year contract, lowest spend |
| Cluster 2 | 30% | 13.0% | Long tenure, full add-ons, two-year, auto-pay, highest spend |

Note: Cluster 2 has the highest spend and lowest churn of the two low-risk groups — further evidence against spend-as-churn-driver.

---

## Call-List Threshold

| Threshold | Customers Flagged | Real Churners Caught | Precision | Recall |
|---|---|---|---|---|
| >= 0.60 (selected) | 1,031 | 726 | 70.4% | 38.8% |
| >= 0.65 | 735 | 552 | 75.1% | 29.5% |
| >= 0.70 | 466 | 367 | 78.8% | 19.6% |

Threshold selected: 0.60 — catches nearly 2x more real churners than the stricter 0.70 cutoff, matching ConnectNG's priority of not missing at-risk customers. The flagged list (1,031 customers) exceeds a typical team's weekly capacity, so it's rolled out over a 2-week cycle, highest-risk customers first.

---

## Repository Structure

```
README.md                          - this file
/screenshots                       - WEKA Preprocess, Classify, Cluster, Select Attributes outputs (15 files)
/data                              - Exported WEKA prediction output (Excel)
/reports
  ConnectNG_Churn_Final_Report.docx           - full evidence-based analysis report
  ConnectNG_Deep_Tech_Executive_Summary.docx  - 40-50 word summary per section
  ConnectNG_Churn_Project_Roadmap.md          - original project roadmap
/presentations
  ConnectNG_16Slide_3MTT_Presentation.pptx    - full 3MTT defense deck
  ConnectNG_7Slide_3MTT_Presentation.pptx     - condensed 7-slide version
  ConnectNG_Executive_Presentation.pptx       - executive-audience deck
  ConnectNG_Beginner_Presentation.pptx        - beginner-friendly teaching deck
```

---

## Key Takeaways

1. Churn affects 26.54% of customers in this dataset
2. Logistic Regression gives the strongest overall discrimination (ROC AUC 0.845); Naive Bayes gives the strongest churn recall (80.1%)
3. Contract type and tenure are the strongest predictors — not spending
4. Removing spend data changed model accuracy by 0.00 points, proving service factors drive churn
5. Three distinct customer segments exist, requiring different retention strategies
6. A tested, evidence-based 60% threshold turns predictions into a practical, capacity-aware call list

---

## Contact

Musa Umar — Retention Analyst, ConnectNG Telecom
3MTT Mentorship Program, Group C3 (No Code Azure/WEKA)

