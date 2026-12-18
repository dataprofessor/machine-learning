# Build your first ML model with AI · 10 prompts

Start with a blank notebook. Run **Prompts 1–8** in one conversation, checking the code and results after each prompt. Use a fresh chat for **Prompts 9–10**. Compare your work with the [reference notebook](build_ml_model_with_ai.ipynb).

If you’re using a coding agent, start Prompt 1 with “Let’s work in a notebook.”

## Stage 1 · Frame the problem

Can four molecular properties predict how much of a compound dissolves in water? Our target is **logS**, a number, so this is a regression problem.

## Stage 2 · Collect and label data

The dataset already pairs each compound’s four calculated properties with its measured solubility. Check for missing values and repeated records.

### Prompt 1 · Inspect the data

```text
Load this CSV and check it for problems before we model anything. Tell me what you find in plain English: https://raw.githubusercontent.com/dataprofessor/data/master/delaney_solubility_with_descriptors.csv
```

## Stage 3 · Prepare data

Remove repeats before splitting. Keep the test rows separate until you’ve chosen a model.

### Prompt 2 · Clean the rows and reserve the test set

```text
I want to predict logS. Clean repeated rows first. Hold out 20% for testing and make the results reproducible.
```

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

## Stage 5 · Validate and choose

Compare the candidates on the same five folds of the development data. Choose the model with the highest mean validation R².

### Prompt 5 · Choose a model before opening the test set

```text
Which model is actually best? I want to compare them fairly, without using the test set to choose.
```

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

## Review and reflection

Open a **fresh chat** and attach the notebook you built. Ask for an independent review, then compare the explanation with your own.

### Prompt 9 · Ask a fresh session to audit the work

```text
Read this notebook and tell me what could be wrong or misleading in how the model was built and evaluated. What would you change?
```

### Prompt 10 · Explain the notebook in your own words

```text
Walk me through this notebook as if I'm new to machine learning.
```

## Bonus · One prompt for an AI coding agent

For a single run with a coding agent, replace `<DATASET_URL>` and `<TARGET_COL>` with the CSV link from Prompt 1 and `logS`.

```text
Build a reproducible scikit-learn regression notebook for <DATASET_URL> predicting <TARGET_COL>:
1. Load data with pandas, and check shape and missing values.
2. Clean repeated records. Separate X and y, then run an 80/20 train_test_split with random_state=100.
3. Evaluate LinearRegression and RandomForestRegressor(max_depth=2) using one reusable evaluation function, reporting training and validation MSE and R2.
4. Compare candidates by five-fold CV on training rows. Test only the winner.
5. Plot Actual vs. Predicted on the TEST set with an ideal y = x reference line.
6. Verify all cells run with zero errors.
```
