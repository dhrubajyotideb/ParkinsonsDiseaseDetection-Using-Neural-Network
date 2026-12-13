# Group 03 | Parkinson’s voice classification with Integrated Gradients

Open Group03_XAI.ipynb in Colab and run all cells in order on CPU. The notebook downloads the UCI Parkinsons dataset unless parkinsons.data is in the working directory. The saved run used Python 3.12 on Linux. For a local Jupyter kernel install the dependencies with `python -m pip install -r requirements.txt`. Keep a copy of the saved outputs before rerunning because the notebook writes files in the working directory.

The DNN uses 22 predictors in the original CSV column order after removing name and status. The .keras model and fitted scaler correspond to the supplied outputs. metrics.csv compares five classifiers. attributions.csv contains zero-based UCI row indices, 22 signed contributions, observed and predicted labels, class 1 score, reference and absolute reconstruction residual. global.png and local.png visualise the test set and its first error.

The DNN correctly classified 36/39 recordings. All 24 test speakers appeared in training. These are recording-level results for coursework only. Retraining across software versions may change scores.

Dataset and credit: Little, M. (2008). Parkinsons. UCI Machine Learning Repository. https://doi.org/10.24432/C59C74
Method: Sundararajan, Taly and Yan (2017). Axiomatic Attribution for Deep Networks. https://proceedings.mlr.press/v70/sundararajan17a.html
