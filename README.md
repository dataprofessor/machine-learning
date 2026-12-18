# Machine Learning Curriculum

Learn how to build a model in Python, decide whether to trust its predictions, and put it to work in an app. This hands-on curriculum from Data Professor uses Jupyter notebooks, Google Colab, scikit-learn and Streamlit.

In your first project, you’ll use AI to help write Python code. You’ll inspect the data, compare models and test the one you choose on examples it hasn’t seen.

## Table of contents

Each published lesson has its own folder. Select a lesson for instructions, code and data, or open its notebook directly in Colab.

| Lesson folder | What you’ll practice | Resources |
| --- | --- | --- |
| [Build your first ML model with AI](first-ml-model-with-ai/) | Compare linear regression and a random forest, check for data leakage and reuse a saved model. | [Open in Colab](https://colab.research.google.com/github/dataprofessor/machine-learning/blob/main/first-ml-model-with-ai/build_ml_model_with_ai.ipynb) · [10 prompts](first-ml-model-with-ai/prompts.md) |

## Curriculum roadmap

[![Seven stages flow from left to right, from framing the problem to deployment and monitoring. Observability spans all seven stages.](assets/curriculum-roadmap.png)](assets/curriculum-roadmap.png)

Observability connects all seven stages. For example, if prediction errors rise after deployment, check the input data and training records before deciding whether to retrain.

| Stage | Question you’ll answer |
| --- | --- |
| 1. Frame the problem | What do you want to predict, and how accurate does the prediction need to be? |
| 2. Collect and label data | Where do the labels come from, and what should you do when some are missing? |
| 3. Prepare data | How do you split the data, handle missing values and keep future information out of training? |
| 4. Train models | Can linear regression, a decision tree or a random forest beat a simple baseline? |
| 5. Validate and select models | Which model performs consistently across the same validation folds? |
| 6. Evaluate and interpret | How far off are predictions on the held-out test set, and which examples have the largest errors? |
| 7. Deploy and monitor | How do you serve predictions in an app and decide when to retrain the model? |

Follow the core lessons to build the project end to end. Planned deep dives explore topics such as feature scaling, gradient boosting and prediction intervals.

[Notebook design standard for lesson authors](NOTEBOOK_STYLE.md)
