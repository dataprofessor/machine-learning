# Build a machine learning model using AI

Open https://colab.research.google.com/ and choose File → Upload notebook.
Select build_ml_model_with_ai.ipynb and run the cells in order.
If you work offline in Jupyter, put the CSV beside the notebook and
change DATA_URL to "delaney_solubility_with_descriptors.csv".
Use Python with pandas, numpy, matplotlib, joblib and scikit-learn.
The reference run used scikit-learn 1.9.1.

For a guided exercise, use prompts.md to build your own notebook first.
After Prompt 8, open a fresh chat for the review. Compare your results
with the reference notebook. Your model settings and scores may differ.

## Check your run


- Start with 1,144 rows. There are 15 exact repeats and another five repeated records after rounding.
- Keep 225 rows for a single test. Split the other 899 into 719 fitting and 180 validation examples for experiments.
- Compare the candidates on the same five folds from the 899 rows. In the recorded example, the default forest averages 0.859 and scores 0.895 on the final test.
- Reload the saved model and try ethyl vanillin. Its estimated logS is about −2.17. This is a prediction, not a measurement.
- Try gradient boosting with the same folds. Keep the test scores out of model selection.

