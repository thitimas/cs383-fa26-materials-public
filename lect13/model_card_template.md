# Model card template (CS383)

Copy this file, fill in every section, and keep it short (one page). Use plain language. If you do not know something, say so instead of leaving it out.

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

## Performance
- **Overall results on a test set the model never saw (include a baseline):**
- **Results by group:** (for each group you can audit, report the count and the measures that matter for your decision, such as selection rate, TPR, FPR, precision)
- **How uncertain are the group results?** (small groups, intervals, warnings)

## Fairness and limitations
- **Which groups did you audit, and which important groups could you *not* see in the data?**
- **Where do the results differ across groups, and what might explain it? (Say what the audit does *not* show.)**
- **Known failure modes and risks:**

## Before any real use
- **What would you check, who would you involve, and how would you monitor the model over time?**
