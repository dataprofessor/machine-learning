# Build a machine learning model using AI

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dataprofessor/machine-learning/blob/main/build_ml_model_with_ai.ipynb) · [Get the 10 prompts](prompts.md) · [Download the learner kit](https://github.com/dataprofessor/machine-learning/archive/refs/heads/main.zip)

How well can you predict a molecule’s water solubility from four features? In this Data Professor tutorial, you’ll ask AI to write Python code, check its work, and compare linear regression with a random forest.

## Follow along

1. **Build your own notebook.** Start a blank notebook in Google Colab and use [Prompts 1–8](prompts.md) one at a time. Check each result before moving on.
2. **Review your work.** Give your notebook to a fresh AI chat and use Prompts 9 and 10 to look for mistakes and explain the model.
3. **Compare your results.** Open the [reference notebook](build_ml_model_with_ai.ipynb) to see the code, charts and saved outputs. To run it yourself, use the Colab button above or follow the [local Jupyter instructions](START-HERE.md).

## Check your model

The reference run starts with 1,144 rows. After cleaning repeated records, it reserves 225 rows for testing and uses the other 899 to train and compare models. The random forest averages **0.859 R²** across five folds and scores **0.895 R²** on the held-out test set.

Try gradient boosting on the same five folds. Can you beat the forest’s cross-validation score?

## Dataset

The [included CSV](delaney_solubility_with_descriptors.csv) comes from the [Data Professor data repository](https://github.com/dataprofessor/data/blob/master/delaney_solubility_with_descriptors.csv). It contains four molecular descriptors and the target, `logS`.

Original study by John S. Delaney (2004), [ESOL: Estimating Aqueous Solubility Directly from Molecular Structure](https://doi.org/10.1021/ci034243x).
