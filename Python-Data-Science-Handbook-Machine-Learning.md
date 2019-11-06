# [Machine Learning](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/05.00-Machine-Learning.ipynb)

> Fundamentally, machine learning involves building mathematical models to help understand data. "Learning" enters the fray when we give these models tunable parameters that can be adapted to observed data; in this way the program can be considered to be "learning" from the data. Once these models have been fit to previously seen data, they can be used to predict and understand aspects of newly observed data.

## Categories

> * Supervised learning: Models that can predict labels based on labeled training data
>     * Classification: Models that predict labels as two or more discrete categories
>     * Regression: Models that predict continuous labels
> * Unsupervised learning: Models that identify structure in unlabeled data
>     * Clustering: Models that detect and identify distinct groups in the data
>     * Dimensionality reduction: Models that detect and identify lower-dimensional structure in higher-dimensional data

## Model validation

* Do not use all data for training
* Use holdout sets to validate

## Bias-variance tradeoff

* Underfitting: the model is not complex enough to account for all variations in the data.
    * High bias
* Overfitting: the model is too complex and models noise in the data.
    * High variance


