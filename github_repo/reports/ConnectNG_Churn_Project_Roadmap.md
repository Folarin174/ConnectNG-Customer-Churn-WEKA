# ConnectNG Telecom Churn Prediction — Project Roadmap
**Analyst:** Musa Umar | **Tool:** WEKA GUI (No-Code) | **Dataset:** Telco Customer Churn

---

## A. COMPLETE PROJECT ROADMAP

| Phase | Focus | WEKA Tab | Output |
|---|---|---|---|
| 1 | Business Understanding | — | Problem/objective statement, prediction vs explanation distinction |
| 2 | Data Understanding | Preprocess | Attribute inventory, missing values, class balance |
| 3 | Data Preparation | Preprocess | Clean ARFF/CSV ready for modeling |
| 4 | Feature Selection | Select Attributes | Ranked driver table (InfoGain) |
| 5 | Classification Modeling | Classify | 4 trained models (J48, NaiveBayes, Logistic, RandomForest) |
| 6 | Confusion Matrix Analysis | Classify output | FP/FN business interpretation |
| 7 | Churn Driver Analysis | Cross-reference Phase 4 & 5 | Service vs spending vs demographic breakdown |
| 8 | Clustering | Cluster | 3 named customer segments |
| 9 | Call-List Threshold | Classify (output probabilities) + Excel | Actionable risk tiers |
| 10 | Fairness Review | Analysis (no WEKA tab) | Fairness statement |
| 11 | Business Recommendations | — | Action list tied to real results |
| 12 | PowerPoint | — | 12–15 slide deck |

**Governing rule for this whole project:** every number in your final deck must trace back to a WEKA screen you actually saw. I will never hand you a made-up accuracy or ranking — I'll tell you exactly where to read it, and you paste/describe it back to me so we record it correctly.

---

## B. EXACT DATASET PREPARATION PROCEDURE

1. **Get the dataset**: Telco Customer Churn (IBM sample, widely mirrored on Kaggle). Download the CSV (~7,043 rows, 21 columns).
2. **Open in WEKA Explorer** → *Preprocess* tab → **Open file** → select the CSV. WEKA auto-detects types on CSV import.
3. **Immediately check `TotalCharges`**: this column is notorious for importing as *nominal/string* because it contains blank spaces (`" "`) for customers with 0 tenure, instead of numeric 0.
   - Click the `TotalCharges` attribute in the list on the left. If the panel shows it as Nominal with a small number of "Distinct" values close to the row count, it's misread as a string.
   - Fix: **Filter → unsupervised → attribute → NumericToNominal** (if reverse is needed) — but more likely you need **NumericToNumeric** isn't a real filter; the correct fix is:
     - Use **Filter → unsupervised → attribute → ReplaceMissingValues** *after* first converting the string blanks. The clean no-code path: use **Filter → unsupervised → instance → RemoveWithValues** to find/remove the ~11 rows where TotalCharges is blank, OR use **Filter → unsupervised → attribute → NumericTransform**... 
     - Simplest reliable method: If TotalCharges loaded as String/Nominal, apply **Filter → unsupervised → attribute → StringToNominal** first (if String), then **NominalToBinary** is wrong — instead just re-import: open the CSV in a text editor or Excel, replace blank TotalCharges cells with `0`, save, and re-import into WEKA. This is the standard no-code fix and avoids filter chain confusion. Record this decision — it's a defensible, explainable data-cleaning step for your presentation.
4. **Remove `customerID`**: Select it in the attribute list → click **Remove**. It's a unique identifier with no predictive value and would be a form of data leakage/noise if left in.
5. **Confirm `Churn` is set as the class attribute**: bottom-left dropdown near the attribute list should show `Churn` selected as class (usually defaults to the last column).
6. **Check class distribution**: click `Churn` in the attribute list — right panel histogram shows Yes/No counts. Telco data is typically ~73% No / ~27% Yes (imbalanced) — this matters for evaluation later (accuracy alone will be misleading).
7. **Save the cleaned file**: **Save** button → `ConnectNG_Churn_Clean.arff`. Use this file for every subsequent phase so all models are compared on identical data.

---

## C. EXACT WEKA WORKFLOW (Quick Reference)

```
Preprocess:
  Open file → inspect attributes → remove customerID → fix TotalCharges → confirm Churn as class

Select Attributes:
  Attribute Evaluator: InfoGainAttributeEval
  Search Method: Ranker
  → Start → record ranked list

Classify (repeat 4x, same test option each time):
  Test options: Cross-validation, Folds = 10
  1. trees → J48 (defaults first, note pruning)
  2. bayes → NaiveBayes
  3. functions → Logistic
  4. trees → RandomForest
  → Start → record Accuracy, Precision, Recall, F1, ROC Area, Confusion Matrix for each

Cluster:
  Clusterer: SimpleKMeans
  numClusters = 3
  → Start → right-click result in Result list → Visualize cluster assignments
  → record centroid characteristics per cluster
```

---

## D. RESULTS-RECORDING SPREADSHEET STRUCTURE

Build one Excel workbook, `ConnectNG_Churn_Results.xlsx`, with these tabs:

**Tab 1 — Dataset_Overview**
| Metric | Value |
|---|---|
| Total instances | |
| Total attributes | |
| Class distribution (Yes/No %) | |
| Attributes removed | customerID |
| Attributes with missing values | |
| Cleaning actions taken | |

**Tab 2 — Feature_Ranking**
| Rank | Feature | Information Gain | Category (Service/Spending/Demographic) | Business Note |
|---|---|---|---|---|

**Tab 3 — Model_Comparison**
| Model | Correctly Classified (n, %) | Incorrectly Classified (n, %) | Precision | Recall | F1 | ROC Area | Notes |
|---|---|---|---|---|---|---|---|
| J48 | | | | | | | |
| NaiveBayes | | | | | | | |
| Logistic | | | | | | | |
| RandomForest | | | | | | | |

**Tab 4 — Confusion_Matrices**
One small 2x2 block per model (TP/FP/FN/TN labeled in churn business terms).

**Tab 5 — Cluster_Profiles**
| Cluster | Size (n, %) | Avg Tenure | Avg MonthlyCharges | Contract Type Pattern | Service Attributes Pattern | Proposed Business Name |
|---|---|---|---|---|---|---|

**Tab 6 — CallList_Threshold**
| Risk Tier | Probability Range | Action | Estimated # Customers | Rationale |
|---|---|---|---|---|

**Tab 7 — Fairness_Notes**
| Attribute | Role (Excluded/Retained-cautious/Proxy risk) | Justification |
|---|---|---|

---

## E. SCREENSHOTS / EVIDENCE TO COLLECT

1. Preprocess tab showing raw dataset (attribute list + instance count) — *before* cleaning.
2. Preprocess tab after removing customerID and fixing TotalCharges — *after* cleaning.
3. Histogram of `Churn` class distribution.
4. Select Attributes output box (full InfoGain ranked list, text output).
5. Classify output box for **each** of the 4 models — full text panel showing Correctly/Incorrectly Classified Instances, Detailed Accuracy by Class, and Confusion Matrix (4 separate screenshots).
6. Cluster output box (SimpleKMeans result — centroid table).
7. Cluster visualization (right-click → Visualize cluster assignments) — at least one 2D plot image.
8. Your Excel spreadsheet tabs (Model_Comparison and Cluster_Profiles at minimum) as clean exported images/tables for slides.

---

*Next: we start Phase 1 — Business Understanding — together, then move into WEKA for Phase 2.*
