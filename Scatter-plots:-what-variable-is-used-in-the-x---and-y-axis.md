When drawing a scatter plot we need to choose which variable goes into the x- and y-axis.

According to [Wikipedia](https://en.wikipedia.org/wiki/Scatter_plot):

> If a parameter exists that is systematically incremented and/or decremented by the other, it is called the control parameter or independent variable and is customarily plotted along the horizontal axis. The measured or dependent variable is customarily plotted along the vertical axis. 

And the same guideline is given in the [NIST Engineering Statistics Handbook](https://www.itl.nist.gov/div898/handbook/eda/section3/scatterp.htm).

> * Vertical axis: variable Y--usually the response variable
> * Horizontal axis: variable X--usually some variable we suspect may ber (_sic_) related to the response

See also a more detailed discussion in [this Stackoverflow answer](https://stats.stackexchange.com/a/123952).

That's why in the "cars" section of [assignment 1](https://github.com/fau-masters-collected-works-cgarbin/cap5768-introduction-to-data-science/tree/master/assignment1), the scatter plots put `mpg` in the y-axis. It is the "measured" variable, according to Wikipedia's definition.

