# Model Card Template (CS383)

A **model card** is a short document that travels with a model, so a reader can decide whether to trust it. Use it for your capstone ethics and limitations reflection. About one page is enough.

**Rules for a good card**

- Be specific. Use real numbers, with the number of cases behind them.
- Keep three things apart: what you **observed**, what **might explain** it, and what you **could not check**.
- Avoid unqualified claims that your model is fair or unbiased. Describe what you evaluated, which groups you examined, which metrics you used, what you found, and what remains unknown.

Works for classification, regression, and clustering projects. The best measures depend on your model type; see the hints under section 3.

---

## Model card: *(project name)*

### 1. Intended use

What is the model designed to do, for whom, and what decision does it support? Also say what it is **not** meant for.

- Intended use:
- Not intended for:

### 2. Data limitations

What might be missing, biased, or underrepresented in the data?

- Where the data came from, and the period it covers:
- What the label or target really measures (is it a stand-in for what you care about?):
- Who or what is missing or thin in the data (groups, places, times):
- Groups you **cannot see** in the data (for example age, income, language, disability):

### 3. Model performance

How well does the model perform overall, and across the groups that matter? Always show the group sizes.

- Overall result, compared with a simple baseline:
- Results by group, with counts:

| Group | Number of cases | Measure 1 | Measure 2 | Notes (small group? undefined?) |
|---|---:|---:|---:|---|
| | | | | |

Which measures to use depends on your project:

| Project type | Compare across groups | Watch for |
|---|---|---|
| **Classification** | counts, true positive rate (TPR), false positive rate (FPR), flag rate | small groups, different base rates, the threshold you chose |
| **Regression** | average error and average *signed* error (over- or under-predicting?), with counts | accurate on average but consistently too low or too high for one group |
| **Clustering** | who is in each cluster; whether clusters mostly recreate group lines | there is no "correct" answer to check against, so be careful what a cluster "means" |
| **Other** (ranking, recommendation, text, image) | who is served, shown, or ranked; error or exposure by group | choose measures that match the harm, and say what you cannot measure |

If you chose a threshold or tuned anything, say whether you used **validation** data (not the test set) and that you evaluated the final choice once on the test set.

### 4. Potential harm

Who might be negatively affected when the model makes mistakes?

- Mistake type 1 (for example a false positive) affects:
- Mistake type 2 (for example a false negative) affects:
- Who bears the cost, and can they notice or appeal?

### 5. Responsible use

When should the model be used, and when should it **not** be?

- Use it for:
- Do **not** use it for:
- Needs a human to review:
- Before real use we would: validate on newer data, audit with the groups and measures that matter for the real decision, involve the people affected, and monitor results over time.

---

## Before you submit

- [ ] Every number has a count behind it.
- [ ] I separated observed results, possible explanations, and what I could not check.
- [ ] I named the groups I **could not** check.
- [ ] I made no unqualified claim that the model is "fair" or "unbiased."
