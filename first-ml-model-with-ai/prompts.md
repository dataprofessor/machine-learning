# Prompts: How to Build a Machine Learning Model Using AI (Step-by-Step)

## How to use these prompts

**1. Pick where to run them**

| Tool | Notebook? | What to do |
|---|---|---|
| Google Colab AI | The notebook is the medium, so you get one automatically | Use the prompts as written |
| An AI coding agent (Claude Code, Antigravity, Cursor) | Not by default: agents often write a script instead | Add "Let's work in a notebook." to the start of Prompt 1 |

**2. Run Prompts 1 to 8 in one conversation, in order**
Each prompt builds on the one before it, so the AI remembers what it named things. That is why the prompts don't need variable names. After each one, **inspect** the code and output before moving on. By Prompt 8 you will have a working notebook.

**3. Run Prompts 9 and 10 in a new session**
Open a fresh chat or session and give it the notebook you just built (a downloaded `.ipynb`, a Colab link, or a file path). A session that did not build the notebook reviews it independently and explains it without relying on memory of writing it.

**4. Expect your results to differ from the reference notebook**
`build_ml_model_with_ai.ipynb` is an answer key, not an input. Variable names, the random seed and exact numbers will differ in your run. That's expected. If a later step breaks because a name changed, tell the AI to rename it or adapt the next prompt to the names it chose.

## Why not just one prompt?

A single prompt (`Build me a machine learning model on this CSV file: <URL>`) works well in modern AI tools. In 6 test runs (3 with Sonnet 5.5, 3 with Opus 5.5, in cloud sandboxes) it produced strong models with a baseline, a held-out test set and cross-validation. What it did not give:
- training scores next to test scores, so overfitting is invisible
- a check of the data before modeling
- an explanation of its choices (seed, number of trees, metrics)
- a notebook a beginner can follow step by step
- a way to verify the result independently

The prompts below are about understanding and checking the work, not just getting a model.

## Act 1: your first model

**1. Check the data**

```text
Load this CSV and check it for problems before we model anything. Tell me what you find in plain English: https://raw.githubusercontent.com/dataprofessor/data/master/delaney_solubility_with_descriptors.csv
```

*Agent users: start with `Let's work in a notebook.` on its own line before the prompt above.*

**2. Set up the prediction task**

```text
I want to predict logS. Clean repeated rows first. Hold out 20% for testing and make the results reproducible.
```

**3. Baseline**

```text
Build a linear regression baseline. Compare training and validation scores.
```

**Check before continuing** — Fit and validate using only the training rows. Leave the 20% test set untouched until you select a winner in Prompt 5.

**4. Second model and its settings**

```text
Now try a random forest and compare it to the baseline. What do its settings do, and how do the scores change if I make the trees shallower or deeper?
```

## Act 2: compare, explain and reuse

**5. Compare fairly**

```text
Which model is actually best? I want to compare them fairly, without using the test set to choose.
```

**6. Interpret**

```text
Which features matter most, and what does that say about solubility? Show it in a plot and explain in plain English.
```

**7. Check the predictions**

```text
Show me predicted vs. actual solubility on the test set, and tell me where the model does worst.
```

**8. Reuse the model**

```text
How would I use this on a new molecule? Save it so I can reuse it.
```

## Fresh session: independent check

Open a new session and give it the notebook from Prompts 1 to 8.

**9. Audit**

```text
Read this notebook and tell me what could be wrong or misleading in how the model was built and evaluated. What would you change?
```

**10. Walkthrough**

```text
Walk me through this notebook as if I'm new to machine learning.
```

## Bonus: one-shot spec for an AI coding agent

Once you understand every step above, you can hand an agent one structured spec. Replace the placeholders:

```text
Build a reproducible scikit-learn regression notebook for <DATASET_URL> predicting <TARGET_COL>:
1. Load data with pandas, and check shape and missing values.
2. Clean repeated records. Separate X and y, then run an 80/20 train_test_split with random_state=100.
3. Evaluate LinearRegression and RandomForestRegressor(max_depth=2) using one reusable evaluation function, reporting Training and Validation MSE and R2.
4. Use five-fold cross-validation on the training rows to pick a winner. Evaluate the winner once on the test set.
5. Plot Actual vs. Predicted on the TEST set with an ideal y = x reference line.
6. Verify all cells run with zero errors.
```

*This spec is intentionally more prescriptive than the prompts above, because an agent works unattended and needs a complete specification.*
