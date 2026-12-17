# Build a machine learning model using AI

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dataprofessor/machine-learning/blob/main/first-ml-model-with-ai/build_ml_model_with_ai.ipynb) · [Get the 10 prompts](prompts.md)

How well can you predict a molecule’s water solubility from four features? In this Data Professor tutorial, you’ll ask AI to write Python code, check its work, and compare linear regression with a random forest.

## Follow along

1. **Build your own notebook.** Start a blank notebook in Google Colab and use [Prompts 1–8](prompts.md) one at a time. Check each result before moving on.
2. **Review your work.** Give your notebook to a fresh AI chat and use Prompts 9 and 10 to look for mistakes and explain the model.
3. **Compare your results.** Open the [reference notebook](build_ml_model_with_ai.ipynb) to see the code, charts and saved outputs. Your settings and scores may differ.

## Run the reference notebook

**Google Colab** — Click **Open in Colab** above. If you already downloaded the repository, you can also choose **File → Upload notebook** in Colab and select `build_ml_model_with_ai.ipynb`. Run the cells in order.

**Local Jupyter** — Clone the repository or download and extract the ZIP from **Code → Download ZIP**. Open the `first-ml-model-with-ai` folder. Install pandas, NumPy, joblib and scikit-learn in your notebook’s Python environment. The reference run used scikit-learn 1.9.1.

The notebook automatically uses the CSV in its working folder. If the file is missing, it downloads the data from the public source. Keep the CSV beside the notebook to run the analysis offline.

Follow the seven stages in order. Each stage opens with its position on the roadmap and a short explanation of what to do and what to look for. Prompts 9 and 10 review the whole workflow. Pause at each checkpoint and try the exercises. You can skip the deep dives on your first pass. The model report card at the end summarizes your run.

## About the diagrams

The diagrams show the reference run. When you change the model, compare your updated tables and report card with those images. The GitHub and Colab versions load images from GitHub. The offline learner kit uses the included `images/` folder.

To redraw the figures, install Matplotlib and run [diagrams.ipynb](diagrams.ipynb) in Jupyter from this folder. It runs the lesson, saves the model and writes the [19 PNGs](images/). The lesson itself requires no plotting code.

## Check your results

1. **Clean the data.** The 1,144 rows include 15 exact repeats. Rounding to 12 decimal places reveals five more, leaving 1,124 distinct rows after removing repeats.
2. **Split the data.** Reserve 225 rows for the final test. For initial experiments, split the remaining 899 into 719 fitting and 180 validation rows.
3. **Compare models.** Use the same five folds across the 899 training rows. The reference random forest averages **0.859 R²** in cross-validation and scores **0.895 R²** on the held-out test set.
4. **Reload the saved model.** For ethyl vanillin, the model predicts a logS of about **−2.17**. This value is an estimate.

**Try it yourself.** Can gradient boosting beat the forest’s cross-validation score on the same folds? Keep the test set out of model selection.

## Dataset

The [included CSV](delaney_solubility_with_descriptors.csv) comes from the [Data Professor data repository](https://github.com/dataprofessor/data/blob/master/delaney_solubility_with_descriptors.csv). It contains four molecular descriptors and the target, `logS`.

Original study by John S. Delaney (2004), [ESOL: Estimating Aqueous Solubility Directly from Molecular Structure](https://doi.org/10.1021/ci034243x).
