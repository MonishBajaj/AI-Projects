# Sonar Classification Notebook

An introductory binary-classification exercise on a labeled sonar benchmark. The notebook loads CSV data, makes a stratified train/test split, trains a logistic regression model, and reports training and test accuracy.

## Open the notebook

Open [`Rock_vs_mine_predictor.ipynb`](Rock_vs_mine_predictor.ipynb) in Colab or Jupyter. The notebook expects a headerless CSV at `/content/Copy of sonar data.csv`. Supply the dataset separately and adjust the path if you are running locally.

The main dependencies are NumPy, pandas, and scikit-learn.

## Executed notebook

![Executed notebook showing training and test accuracy for logistic regression](../docs/screenshots/sonar-notebook.jpg)

This capture shows the model and evaluation cells from a local run of the notebook.
