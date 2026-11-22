# Capstone Checkpoint — Cleaning, EDA, and Baseline Model

**Due:** End of Week 13, on BrightSpace under **Capstone Baseline**

**Name:**

This checkpoint combines the cleaning, EDA, and baseline-model checkpoints into one, so that you have a
working pipeline from raw data to a first scored model. After this, the remaining weeks go to improving
the model, deploying it, and communicating what you found. It is meant to be short. A clean, honest, working
baseline is the goal, not a polished model.

You will submit **one Jupyter notebook** and the **link to your public GitHub repository**.

- Name the notebook `lastname_capstone_baseline.ipynb`.
- Create the GitHub repo now if you haven't already, and push the notebook to it.
- Before you submit, use **Restart Kernel → Run All Cells**. The notebook must run from top to bottom
  without errors.

---

## What your notebook needs

Use the same section names as the final project, and write a few sentences of markdown in each section
explaining what you did and why.

### 1. Define the problem
- Your specific question, in one or two sentences
- Classification or regression, your **target variable**, and the **features** you plan to use (one short
  reason for each feature group is enough)
- If your question or target has changed since your data verification, say what changed and why

### 2. Collect data
- The **source link** and a two- or three-sentence description of **provenance** (who collected the data,
  when, and for what original purpose)
- Data loaded directly in the notebook, with its **shape**, column names, and data types shown
- If your full dataset is large, say how you sampled it down for modeling and why

### 3. Clean the data
- Fix **at least two real issues** in your data (missing values, inconsistent formatting, duplicates, a
  join across sources, impossible values, and so on)
- For each one, explain in markdown what the problem was, what you did (drop, fill, or flag), and why
- If your data truly needed little cleaning, show how you checked and say so. Expect to be asked about it,
  because most real public data needs more work than it first appears

### 4. Explore the data
- **At least one labeled visualization** (title, axis labels, readable)
- Two or three sentences on what it shows and **how it affects your next choices**: which features to use,
  what to expect from the baseline, or what to watch out for

### 5. Build a model
- Make your **train/test split first**, before any other model development, with a fixed `random_state`.
  Do not touch the test set in this checkpoint
- Do all preprocessing (scaling, encoding, imputing) **inside a `Pipeline`** so it is fitted on training
  data only
- A **baseline**: `DummyClassifier(strategy="most_frequent")` for classification, or
  `DummyRegressor(strategy="mean")` for regression
- **One real model** from the approved list (Linear/Ridge/Lasso for regression; Logistic Regression, k-NN,
  Decision Tree, Random Forest, or XGBoost for classification), with reasonable settings and no tuning yet
- It must train in a few minutes. If it doesn't, sample down and say so

### 6. Evaluate the model (first pass)
- Score the baseline and your model using **5-fold cross-validation on the training set** (as in
  Lecture 11), not the test set. Keep the test set locked until your final evaluation
- Use **metrics that fit your problem**: not accuracy alone for an imbalanced classification problem, and
  not R² alone for regression
- A small **results table** with the baseline and your first model side by side
- Two or three sentences saying what the numbers mean for your problem, and whether the model beats the
  baseline by enough to matter

### 7. Next steps
- One short paragraph: what will you try to improve the model, and what do you think is holding it back
  right now? (Your improvement attempt is next week's work, so just plan it here.)

---

## Checklist before you submit

- [ ] Notebook runs with Restart Kernel → Run All Cells and no errors
- [ ] Source link and provenance are included
- [ ] At least two real cleaning issues, each explained in markdown
- [ ] At least one labeled plot, with a sentence on how it affects your choices
- [ ] The train/test split happens before model development, and the test set is untouched
- [ ] Preprocessing is inside a `Pipeline`
- [ ] A baseline and one real model are scored with cross-validation, in a results table
- [ ] Metrics fit the problem type, and you explain what they mean
- [ ] The GitHub repo is public and contains the notebook
- [ ] You can explain every line of code. AI-assisted work should be disclosed at the bottom of your
      notebook, as in the main project prompt

---

## A head start on deployment (not required this week)

A live app is part of the final project, and it is the step that most often goes wrong at the last
minute. Read the **[Capstone Deployment Guide](capstone_deployment_guide.md)** this week, and if you have
time, try saving your baseline model with `joblib` and getting a plain placeholder Streamlit app to
deploy. Next week's checkpoint asks for a live link, and a model that is not very good yet is fine.

### Examples to look at

- **The "Deploying Your Model" slides** ([deploying_your_model.pptx](deploying_your_model.pptx)) walk through
  the five steps: save the model, write `app.py`, run it locally, push to GitHub, and create the app on
  Streamlit.
- **Alberto's demo app:** [github.com/alberto077/stream_lit_test](https://github.com/alberto077/stream_lit_test)
  is a student's working demo you can look through.

Use them for ideas, but build your own app for your own model.

---

## Stuck, or behind?

Tell me early. If your data source isn't working or your question isn't going to work as written, it is
much easier to fix now than in Week 15. A simpler, well-explained project that runs beats an ambitious
one that doesn't.
