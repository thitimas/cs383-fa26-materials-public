# Model card template (CS383)

Copy this file, fill in every section, and keep it short (one page). Use plain language. If you do not know something, say so instead of leaving it out. Keep **what you observed**, **what might explain it**, and **what you could not check** in separate places.

## Model details
- **Name and version:**
- **What it does (one sentence):**
- **Model type and inputs:**
- **Who built it and when:**

## Intended use
- **Who is it for, and what decision does it support?**
- **What is the cost of a wrong prediction, and who bears it?**

## Not intended for
- **Uses that would be inappropriate or risky:**

## Data
- **Where the data came from, and how it was collected:**
- **How many rows, over what time period:**
- **What is missing or unrepresentative (who or what is not in the data):**
- **Cleaning steps and anything you dropped (with counts and reasons):**
- **Assumptions behind the label** (for example, what "closed", "default", or "positive" really means, and what it does not mean):

## Model and decision rule
- **Threshold or decision rule, and how it was chosen** (say whether it was chosen on validation data, fixed in advance, or tuned on the test set; it should not be the last one):

## Overall performance
- **Results on a test set the model never saw, with a baseline** (for example the majority-class baseline computed from the training data, or a simple rule):

## Observed performance by group
Report only what you measured. Include the number of cases behind each rate.

| Group | Cases | Positives | Negatives | Selection rate | TPR (recall) | FPR | Precision |
|---|---:|---:|---:|---:|---:|---:|---:|
| | | | | | | | |

- Mark any rate with too few cases behind it (for example fewer than 30) and leave it out of "lowest / highest" comparisons. Write `n/a` when a rate is undefined.
- **Gaps you observed** (selection rate, TPR, FPR, and the disparate impact ratio, labeled as a screening signal only):

For regression, clustering, or other project types, replace the table with the per-group checks that fit your project (for example average signed error per group, or the group makeup of each cluster).

## Possible explanations (not shown by this audit)
- **What might explain the gaps** (different base rates, proxies, how the label was recorded, ...). These are hypotheses, not findings.

## Limitations
- **Which groups did you audit, and which important groups could you *not* see in the data?** (Do not say or imply the model is "unbiased" or "fair". Say what you checked.)
- **Small groups and uncertainty:**
- **Known failure modes and risks:**

## Future validation and monitoring
- **What new data or time period would you test on before any real use?**
- **Who would you involve, and how would you monitor the model over time?**
