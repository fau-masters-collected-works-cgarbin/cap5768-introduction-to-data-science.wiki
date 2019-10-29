# Notes from Think Stats, 2<sup>nd</sup> edition

## Chapter 1 Exploratory data analysis

What the book is about:

> The thesis of this book is that data combined with practical methods can answer questions and guide decisions under uncertainty.

Definitions:

* Types of studies
    * **Cross-sectional**: captures snapshots of a group at a point in time.
    * **Longitudinal**: observes a group repeatedly over a period of time.
* **Population**: the complete target of a study.
* **Sample**: a subset of that population.
* **Respondents**: the part of the sample that actually participated in the study that oversamples Hispanics, African-Americans, and teenagers.
* **Oversamplig**: using a larger number of samples of a population to have enough number of them to draw statistical conclusions about those samples. This, on the other hand, makes more difficult to draw conclusions about the general population.

The _National Survey of Family Growth_ study used in the book a cross-sectional study.

## Chapter 2 Distributions

How to describe a variable in a dataset:

* **Distribution**: how many times each value appears.
* **Frequency**: the number of times a specific value appears.
* **Histogram**: a graph that shows the frequency.

Summarizing distributions:

> Some of the characteristics we might want to report are:
> * central tendency: Do the values tend to cluster around a particular point?
> * modes: Is there more than one cluster?
> * spread: How much variability is there in the values?
> * tails: How quickly do the probabilities drop o as we move away from the modes?
> * outliers: Are there extreme values far from the modes?

**Summary statistics** are the statistics that answer those questions.

## Chapter 3 Probability mass functions

Probability mass function (PMF) maps values to their probabilities, i.e. frequency expressed as a fraction of the sample size.

Sample code to plot PMF:

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

iris = sns.load_dataset("iris")
versicolor_petal_length = iris[iris.species == 'versicolor'].petal_length

# Start with a "1" for each sample, i.e. 50 x 1's
sample_pct = np.ones(len(versicolor_petal_length))
# Now divide by the number of samples
# Each entry is now 1/50, i.e. the weight of each sample (2%)
sample_pct /= len(versicolor_petal_length)

plt.hist(versicolor_petal_length, weights=sample_pct)

plt.show()
```

Difference to histogram:

* A histogram maps values to integer counters.
* A PMF maps values to floating-point probabilities.

Why use PMF: we can compare distributions that have different sample sizes.

## Chapter 4 Cumulative distribution functions

A cumulative distribution function (CDF) maps a value to its _percentile rank_. The CDF of a value _x_ is the fraction of values that are less than or equal to _x_. Being a fraction of all values, CDF's range is [0,1]. The lowest value _x_ has CDF=0 and the highest value _x_ has CDF=1.

Side note: _The percentile rank of a score is the percentage of scores in its frequency distribution that are equal to or lower than it. For example, a test score that is greater than 75% of the scores of people taking the test is said to be at the 75th percentile, where 75 is the percentile rank._ ([Wikipedia](https://en.wikipedia.org/wiki/Percentile_rank))

Graphic of a CDF and its features (source: Think Stats 2):

![CDF example](https://github.com/fau-masters-collected-works-cgarbin/cap5768-introduction-to-data-science/blob/master/images/cdf-example.png)

In this graph we can see:

* About 10% of the pregnancies are shorter than 36 weeks.
* About 90% of the pregnancies are shorter than 41 weeks.
* Common values appear as vertical lines, e.g. the mode at 39 weeks.

CDF graphs are useful for comparison of distributions. The example below shows that firstborns are slightly lighter than other babies.

![CDF comparison](https://github.com/fau-masters-collected-works-cgarbin/cap5768-introduction-to-data-science/blob/master/images/cdf-comparison.png)

## Chapter 5 Modeling distributions

* **Empirical distribution**: based on empirical observations, therefore finite samples by definition. What we have seen so far (chapters above).
* **Analytic distribution**: based on a mathematical function, therefore infinite samples by definition.

Analytic distributions can be used to **model** empirical distributions.

Why create models:

* Remove measurement errors or quirks: the model leaves out the details, smoothing out errors and other issues cause by data collection.
* Data compression: the parameters of a model can summarize a large dataset.

## Chapter 6 Probability density functions

The probability density function (PDF) is the derivative of the cumulative distribution function (CDF).

The value of a PDF at a specific point _x_ is not a probability, it's a probability _density_. It's calculated by integrating the PDF to that point (i.e. it's the area under the graph up to that point).

Why it doesn't make sense to calculate a probability: analytic distributions have infinite values, thus the probability of a sample having an exact value is zero. For example, it is not possible for _x_ to be exactly 5. It would have to be 5.0000000.....(lots of zeros), which is not possible.

See [Wikipedia](https://en.wikipedia.org/wiki/Probability_density_function) for a helpful explanation.

## Chapter 7 Relationship between variables

> **Correlation** is a statistic intended to quantify the strength of the relationship between two variables.

If the variables are not in the same unit or come from the same distribution, we can apply transformations to make them comparable:

1. **Standard score**: number of standard deviations from the mean (subtract mean, divide by standard deviation) - **Pearson** product-moment correlation coefficient.
1. **Rank**: index in the sorted list of values - **Spearman** rank correlation coefficient.


> **Covariance**: is the measure of the tendency of the two variables to vary together.

![equation](https://latex.codecogs.com/svg.latex?Cov%28X%2CY%29%20%3D%20%5Ctfrac%7B1%7D%7Bn%7D%5Csum%7Bdx_i%20dy_i%7D)

Where _dx_ and _dy_ are deviations from the mean:

![equation](https://latex.codecogs.com/svg.latex?dx_i%20%3D%20x_i%20-%20%5Cbar%7Bx%7D)

![equation](https://latex.codecogs.com/svg.latex?dy_i%20%3D%20y_i%20-%20%5Cbar%7By%7D)

_Cov_ is the dot product of the deviations, divided by their lengths (which must be the same). It has, therefore, the same properties as the dot product:

* Maximized when the vectors are identical
* Zero if they are orthogonal
* Negative when they point to opposite directions

Covariance is rarely reported because it's hard to interpret, starting with its unit.

These alternatives are used:

* **Pearson's correlation**: a value between -1 and +1. Works for linear relationships with normally distributed variables; fails for non-linear, skewed distributions and outliers.
* **Spearman's rank correlation**: works with skewed distributions and outliers.

### Pearson's correlation

It divides the deviations by the standard deviation, which results in standard scores.

![equation](https://latex.codecogs.com/gif.latex?\rho&space;=&space;\frac{&space;(x_i&space;-&space;\bar{x})&space;}{S_x}\frac{&space;(y_i&space;-&space;\bar{y})&space;}{S_y}&space;=&space;\frac{Cov(X,Y)}{S_xS_y})

Where S<sub>x</sub> and S<sub>y</sub> are the standard deviations.

Because Pearson's correlation measures only linear relationships, when it is near zero we cannot conclude that there is no relationship. In those cases, we should look at the scatter plot of the data to verify if we have a non-linear relationship.

Pearson's correlation also does not work well for skewed (non-normal) distributions and in the presence of outliers.

### Spearman's correlation

Spearman's correlation mitigates the effect of skewed distributions and outliers, which affect Pearson's correlation.

It is calculated by calculating the Pearson's correlation of the rank of the variable, instead of the value of the variables.

From the book:

```python
def SpearmanCorr(xs, ys):
    xranks = pandas.Series(xs).rank()
    yranks = pandas.Series(ys).rank()
    return Corr(xranks, yranks)
``` 

### Correlation and causation

Just remember:

> Correlation does not imply causation

We need a **randomized controlled trial** to establish causation. The next best option is a **natural experiment**.

Other than that, we can find some evidence of causation (but not definitive proof) by:

* Using time: if A comes before B, then A _may_ have caused B.
* Using randomness: split a large sample into two groups, calculate their summary statistics. If one of the summary statistics varies across the groups, we can infer that there is some relationship between the variables (independent variables would result in similar summary statistics across the two groups).

## Chapter 8 Estimation

* **Estimation**: the process of inferring the parameters of a distribution from a sample.
* **Estimator**: a statistic used to estimate a parameter (e.g. mean, mode, etc.).
    * Maximum likelihood estimator (MLE): an estimator that has the highest chance of being right (it's not necessarily the mean).
* **Standard error** (SE): a measure of how far we expect the estimate to be off, on average. For example, MSE or RMSE.
* **Confidence interval** (CI): range that includes a given fraction of the sampling distribution, e.g. the 90% confidence interval is the range from the 5<sup>th</sup> to the 95<sup>th</sup> percentile.

## Chapter 9 Hypothesis testing

> The fundamental question we want to address is whether the effects we see in a sample are likely to appear in the larger population.

### Classical hypothesis testing

> The goal of classical hypothesis testing is to answer the question, "Given a sample and an apparent effect, what is the probability of seeing such an effect by chance?"

How to answer that question:

1. Quantify the size of the apparent effect with a **test statistic**.
1. Define a **null hypothesis**, a model of the system based on the assumption that the apparent effect is _not_ real. In other words, the apparent effect is caused by chance.
1. Compute a **p-value**, the probability of seeing the apparent effect if the null hypothesis is _not_ true (i.e. the probability that the effect could occur by chance).
1. Interpret the result: low p-value &rarr; **statistically significant** result &rarr; effect unlikely to have happened by chance &rarr; effect more likely to appear in the larger population.

Similar to **proof by contradiction**: assume that A is false, if the assumption leads to a contradiction (low p-value), A must be true.

## Chapter 10 Linear least squares

**Linear least square fit** measures the slope of a relationship. It complements correlation coefficient, which measures the strength and sign of the relationship.

_Least square_ &rarr; minimizes the mean squared error (MSE) between the fitted line and the data samples.

We use MSE because:

* It treats positive and negative residuals the same (otherwise they could cancel themselves out).
* It gives more weight to large residuals, but not that large (could cause them to dominate the error).

**Goodness of fit**: a measure of the quality of a linear model. One of the simplest is the standard deviation of the residual. For a linear model, std(res) = RMSE (root mean squared error).

## Chapter 11 Regression

**Regression**: fitting a model to data.

> The goal of regression analysis is to describe the relationship between one set
> of variables, called the dependent variables, and another set of variables,
> called independent or explanatory variables.

* Simple regression: only one explanatory variable.
* Multiple regression: more than one explanatory variable (goal of this chapter).

## Chapter 12 Time series analysis

...got nothing for this one. See highlights in the book.

## Chapter 13 Survival analysis

> Survival analysis is a way to describe how long things last. It is often used to study human lifetimes, but it also applies to \survival" of mechanical and electronic components, or more generally to intervals in time before an event.

"Survival" is the complement of CDF: S(t) = 1 - CDF(t).

> the hazard function maps from a time, t, to the fraction of [events] that continue until t and then end at t.

### Inferring survival curves

What we use to estimate a survival curve for an entire population when we have limited observations: samples that have had the event (e.g. pieces of equipment that had a defect) and samples that have not had the defect (e.g. pieces of equipment that are defect-free), the "survivors".

Kaplan-Meier estimation: use the samples to estimate the hazard function, then estimate the CDF from there (the survival curve is 1-CDF).

## Chapter 14 Analytical methods

### Central limit theorem

> if we add up _n_ values from almost any distribution, the distribution of the sum converges to normal as _n_ increases.

**To investigate**: understand why the CLT is important in hypotheses test. 
