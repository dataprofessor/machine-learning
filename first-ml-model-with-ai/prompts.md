# Build your first ML model with AI · 10 prompts

In **human-in-the-loop (HITL) agentic ML**, an AI agent can propose a plan, write code and revise it based on results. You set the rules, check the evidence and decide when to proceed. In this tutorial, Gemini drafts the code and you control what runs in Colab.

**Ask → Check → Run → Decide** · Ask for one step, check the proposed code against your goal, run it and decide whether to continue or request a revision.

Start with a blank notebook. Run **Prompts 1–8** in one conversation. Use a fresh chat for **Prompts 9–10**. Compare your work with the [reference notebook](build_ml_model_with_ai.ipynb).

If you’re using a coding agent, start Prompt 1 with “Let’s work in a notebook.”

## Stage 1 · Frame the problem

Can four molecular properties predict how much of a compound dissolves in water? Our target is **logS**, a number, so this is a regression problem. Set one rule up front. Keep test examples out of training and model selection until the final evaluation is complete.

## Stage 2 · Collect and label data

The dataset already pairs each compound’s four calculated properties with its measured solubility. Check for missing values and repeated records.

### Prompt 1 · Inspect the data

```text
Load this CSV and check it for problems before we model anything. Tell me what you find in plain English: https://raw.githubusercontent.com/dataprofessor/data/master/delaney_solubility_with_descriptors.csv
```

**Pause before splitting.** The risk of vibe coding is accepting a pipeline just because it runs and the score looks good. Check the output of `raw.duplicated().sum()` if your table is named `raw`. The reference CSV has 15 exact repeats. If the AI suggests splitting now, ask it to handle repeats first.

## Stage 3 · Prepare data

Remove repeats before splitting. Keep the test rows separate until you’ve chosen a model.

### Prompt 2 · Clean the rows and reserve the test set

```text
I want to predict logS. Clean repeated rows first. Hold out 20% for testing and make the results reproducible.
```

**Check the split.** In the reference notebook, rounding to 12 decimal places reveals five more repeats. After cleaning, you should have 899 development rows and 225 test rows. Verify that no full row appears in both sets.

## Stage 4 · Train models

Start with linear regression, then try a random forest. Compare both on the same validation rows.

### Prompt 3 · Set a linear regression baseline

```text
Build a linear regression baseline. Compare training and validation scores.
```

### Prompt 4 · Try a random forest

```text
Now try a random forest and compare it to the baseline. What do its settings do, and how do the scores change if I make the trees shallower or deeper?
```

## Stage 5 · Validate and select models

Compare the candidates on the same five folds of the development data. Choose the model with the highest mean validation R².

### Prompt 5 · Choose a model before opening the test set

```text
Which model is actually best? I want to compare them fairly, without using the test set to choose.
```

**Decide before testing.** Name the winner and point to its mean validation R². If the agent used the test score to choose, stop and revisit the evaluation plan.

## Stage 6 · Evaluate and interpret

Fit the winner on all development rows and score it once on the reserved test set. Then explore which features matter and where predictions miss.

### Prompt 6 · Which features matter?

```text
Which features matter most, and what does that say about solubility? Show it in a plot and explain in plain English.
```

### Prompt 7 · Find the largest prediction errors

```text
Show me predicted vs. actual solubility on the test set, and tell me where the model does worst.
```

## Stage 7 · Deploy and monitor

Save and reload the model for a local prediction. In a live app, you’d also track changes in the inputs and prediction errors.

### Prompt 8 · Save, reload and predict

```text
How would I use this on a new molecule? Save it so I can reuse it.
```

**Check the saved model.** Verify that reloading preserves the prediction. If you refit on all rows, the test score belongs to the earlier fit.

## Review and reflection

Open a **fresh chat** and attach the notebook you built. Ask for an independent review, then compare the explanation with your own.

### Prompt 9 · Ask a fresh session to audit the work

```text
Read this notebook and tell me what could be wrong or misleading in how the model was built and evaluated. What would you change?
```

**Verify one claim.** In the video’s example split before cleaning, training row 251 and test row 345 match. Compare `raw.loc[[251, 345]]` in the reference notebook, then check the overlap count after cleaning.

### Prompt 10 · Explain the notebook in your own words

```text
Walk me through this notebook as if I'm new to machine learning.
```

## Bonus · One prompt for an AI coding agent

Use this as a single request with two review pauses. Replace `<DATASET_URL>` with the CSV link from Prompt 1 and `<TARGET_COL>` with `logS`. Review the proposed cleaning rule and the evidence for the winning model before you approve each step.

```text
Build a reproducible scikit-learn regression notebook for <DATASET_URL> predicting <TARGET_COL>.
1. Load the CSV with pandas. Show the shape, missing values and repeated records. Propose a cleaning rule and wait for my approval before cleaning or splitting.
2. Apply the approved rule. Separate X and y, reserve 20% for testing with random_state=100 and check for overlap.
3. Compare linear regression and random forests (depth 2 and default depth). Report training and validation MSE and R² on the same split.
4. Rank the candidates by mean R² on the same five folds of the development data. Show the evidence and wait for my approval before using the test set.
5. Fit the approved winner on the development data. Evaluate it once on the test set and plot predicted vs. actual values with a y = x reference line.
6. Explain the largest errors. Refit on all cleaned rows, save and reload the model, and verify a prediction. State which fit earned the test score.
```
