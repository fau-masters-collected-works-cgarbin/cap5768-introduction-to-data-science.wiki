Things I learned when reading [Python Data Science Handbook](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/Index.ipynb#scrollTo=Ncq4XiB_UDD0), one of the textbooks we used in the class.

While I had some experience with NumPy and Pandas, reading the book carefully taught me new concepts and features.

This wiki is not an intro to NumPy or Pandas. It describes things I knew in practical use, but lacked the conceptual understanding and lists what I learned beyond the basic usage of NumPy and Pandas. (for example, why certain features work in a certain way) and notes for items I tend to forget (slicing syntax - keep forgetting the details).

# [Introduction to NumPy](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.01-Understanding-Data-Types.ipynb#scrollTo=DHEFxUpkAMyU)

## NumPy vs. Python data structures

[Everything in Python is an object](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.01-Understanding-Data-Types.ipynb#scrollTo=DHEFxUpkAMyU):

    struct _longobject {
        long ob_refcnt;
        PyTypeObject *ob_type;
        size_t ob_size;
        long ob_digit[1];
    };

This representation has advantages and disadvantages: 

* The good: it allows Python to be a dynamic, garbage-collected language.
* The bad: it is not an efficient way to represent well-defined, typed data.

[Why NumPy arrays are more efficient than Python arrays](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.01-Understanding-Data-Types.ipynb#scrollTo=Szk2-0HKAMyW): 
NumPy stores arrays as a continuous memory block, while Python stores individual objects (see above).

![NumPy array vs. Python array](https://github.com/fau-masters-collected-works-cgarbin/cap5768-introduction-to-data-science/blob/master/images/numpy-array-vs-python-array.png)

This representation makes NumPy functions much, much faster than the equivalent Python function.

[For example](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.04-Computation-on-arrays-aggregates.ipynb):

```python
big_array = np.random.rand(1000000)
%timeit sum(big_array)    # Python sum()
%timeit np.sum(big_array) # NumPy np.sum()

> 10 loops, best of 3: 104 ms per loop    # Python
> 1000 loops, best of 3: 442 µs per loop  # NumPy
```

> ⚠️ Therefore, **always** prefer the NumPy function over the Python function.

But this representation has a cost: all elements of a NumPy array must be of the same data type. Usually it's not a problem, just need to keep in mind.

## [Slicing arrays](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.02-The-Basics-Of-NumPy-Arrays.ipynb#scrollTo=BJBRRxrqANNP)

How to interpret the slicing parameters:

    x[start:stop:step]

When not provided, they default to `start=0, stop=size of dimension, step=1`, which results in these examples from that section:

```python
x = np.arange(10)
> array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

x[:5]  # first five elements
> array([0, 1, 2, 3, 4])

x[5:]  # elements after index 5
> array([5, 6, 7, 8, 9])

x[4:7]  # middle sub-array
> array([4, 5, 6])

x[::2]  # every other element
> array([0, 2, 4, 6, 8])

x[1::2]  # every other element, starting at index 1
> array([1, 3, 5, 7, 9])
```

For multi-dimensional arrays:

```python
x2
> array([[12,  5,  2,  4],
       [ 7,  6,  8,  8],
       [ 1,  6,  7,  7]])

x2[:2, :3]  # two rows, three columns
> array([[12,  5,  2],
>        [ 7,  6,  8]])

x2[:3, ::2]  # all rows, every other column
> array([[12,  2],
>        [ 7,  8],
>        [ 1,  7]])
```

And accessing specific columns and rows:

```python
print(x2[:, 0])  # first column of x2
> [12  7  1]

print(x2[0, :])  # first row of x2
> [12  5  2  4]

print(x2[0])  # equivalent to x2[0, :] (above)
> [12  5  2  4]
```

## The `axis` parameters in the aggregate functions

[How to think about the `axis` parameter](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.04-Computation-on-arrays-aggregates.ipynb#scrollTo=EKWPHsd1Mx09):

> The way the axis is specified here can be confusing to users coming from other languages. **The axis keyword specifies the dimension of the array that will be collapsed**, rather than the dimension that will be returned. So specifying axis=0 means that the first axis will be collapsed: for two-dimensional arrays, this means that values within each column will be aggregated.

Examples:

```python
M = np.random.random((3, 4))
> [[ 0.8967576   0.03783739  0.75952519  0.06682827]
>  [ 0.8354065   0.99196818  0.19544769  0.43447084]
>  [ 0.66859307  0.15038721  0.37911423  0.6687194 ]]

M.min(axis=0) # columns
> array([ 0.66859307,  0.03783739,  0.19544769,  0.06682827])

M.max(axis=1) # rows
> array([ 0.8967576 ,  0.99196818,  0.6687194 ])
```

## The `np.newaxis` keyword

When [reshaping arrays](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.02-The-Basics-Of-NumPy-Arrays.ipynb#scrollTo=3_c8tAhhVjCn), the keyword `np.newaxis` can be used to more explicitly indicate we want to convert a one-dimensional array into a two-dimensional matrix.

```python
x = np.array([1, 2, 3])

# Standard reshaping
x.reshape((1, 3))
> array([[1, 2, 3]])

# Reshaping with np.newaxis
x[np.newaxis, :]
> array([[1, 2, 3]])

# Same for column reshaping
x[:, np.newaxis]
> array([[1],
>        [2],
>        [3]])
```

## [Visualizing broadcasting](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.05-Computation-on-arrays-broadcasting.ipynb#scrollTo=3rBTalQf83Q7)

How to visualize broadcasting (expanding dimensions):

![NumPy broadcast visualization](https://github.com/fau-masters-collected-works-cgarbin/cap5768-introduction-to-data-science/blob/master/images/numpy-broadcast-visualization.png)

## Counting entries

From the [_Working with Boolean Arrays section_](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.06-Boolean-Arrays-and-Masks.ipynb#scrollTo=fEWAeDyKaoGJ).

Since True and False are converted to 1 and 0 respectively, counting entries is a two-step process:apply a filter and call `np.sum`.

Given `x` as the matrix

```
[[5 0 3 3]
 [7 9 3 5]
 [2 4 7 6]]
```

We can count all elements less than 6:

    np.sum(x < 6)
    > 8

## `np.all` and `np.any`

From the [_Working with Boolean Arrays section_](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.06-Boolean-Arrays-and-Masks.ipynb#scrollTo=fEWAeDyKaoGJ).

Using the same `x` as in the previous section:

```python

# are there any values greater than 8?
np.any(x > 8)
> True

# are there any values less than zero?
np.any(x < 0)
> False

# are all values less than 10?
np.all(x < 10)
> True

# are all values equal to 6?
np.all(x == 6)
> False
```

They can also be used in a specific axis:

```python
# are all values in each row less than 8?
np.all(x < 8, axis=1)
> array([ True, False,  True], dtype=bool)
```

## [Complex filter with boolean operators](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.06-Boolean-Arrays-and-Masks.ipynb#scrollTo=ZDiHFHtGaoGg)

We can combine filters with the logical operators &, |, ^ and ~.

Example:

    np.sum((inches > 0.5) & (inches < 1))

**IMPORTANT**: parentheses are mandatory in this case, to resolve operator precedence. Without parentheses, it would be interpreted as:

    inches > (0.5 & inches) < 1

## [Using masks to operate on subsets of data](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.06-Boolean-Arrays-and-Masks.ipynb#scrollTo=kdZI3ONuaoGr)

First, build the filters (masks - arrays with only `True` and `False` entries):

```python
# construct a mask of all rainy days
rainy = (inches > 0)

# construct a mask of all summer days (June 21st is the 172nd day)
days = np.arange(365)
summer = (days > 172) & (days < 262)
```

Now use them to look into subset of data:

```python
print("Median precip on rainy days in 2014 (inches):   ",
      np.median(inches[rainy]))

print("Median precip on summer days in 2014 (inches):  ",
      np.median(inches[summer]))
print("Maximum precip on summer days in 2014 (inches): ",
      np.max(inches[summer]))
```

Filters can also be combined:

```python
print("Median precip on non-summer rainy days (inches):",
      np.median(inches[rainy & ~summer]))
``` 

## [Fancy Indexing](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.07-Fancy-Indexing.ipynb#scrollTo=x6BksTwFo5Nl)

Fancy indexing is indexing with an array of indices.

```python
x = [51 92 14 71 60 20 82 86 74 74]

ind = [3, 7, 4]
x[ind]
> array([71, 86, 60])
```

Example: select random samples from an array, commonly used to split datasets into train/split sets.

```python
X = ... # a two-dimensional array with two columns and 100 rows (samples)

# Select 20 random indices
indices = np.random.choice(X.shape[0], 20, replace=False)
indices
> array([93, 45, 73, 81, 50, 10, 98, 94,  4, 64, 65, 89, 47, 84, 82, 80, 25,
>        90, 63, 20])

# Extract them into their own array
selection = X[indices]  # fancy indexing here

# Plot the entire dataset, then the selected ones in a different way
plt.scatter(X[:, 0], X[:, 1], alpha=0.3)
plt.scatter(selection[:, 0], selection[:, 1],
            facecolor='none', s=200);
```

# [Data Manipulation with Pandas](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.00-Introduction-to-Pandas.ipynb)

## The Pandas `Series` and `DataFrame` objects

### `Series`

A `Series` object is a one-dimensional array of indexed data, with a `value` and an `index` attribute.

`index` can consist of any value that makes sense in the context. It defaults to integers is not specified.

```python
data = pd.Series([0.25, 0.5, 0.75, 1.0],
                 index=['a', 'b', 'c', 'd'])
data
> a    0.25
> b    0.50
> c    0.75
> d    1.00
> dtype: float64

data.values
> array([ 0.25,  0.5 ,  0.75,  1.  ])

data.index
> Index(['a', 'b', 'c', 'd'], dtype='object')
```

Series as a specialized dictionary

> In this way, you can think of a Pandas Series a bit like a specialization of a Python dictionary. A dictionary is a structure that maps arbitrary keys to a set of arbitrary values, and a Series is a structure which maps typed keys to a set of typed values. This typing is important: just as the type-specific compiled code behind a NumPy array makes it more efficient than a Python list for certain operations, the type information of a Pandas Series makes it much more efficient than Python dictionaries for certain operations.

### `DataFrame`

> Just as you might think of a two-dimensional array as an ordered sequence of aligned one-dimensional columns, you can think of a DataFrame as a sequence of aligned Series objects. Here, by "aligned" we mean that they share the same index.

```python
population_dict = {'California': 38332521,
                   'Texas': 26448193,
                   'New York': 19651127,
                   'Florida': 19552860,
                   'Illinois': 12882135}
population = pd.Series(population_dict)

area_dict = {'California': 423967, 'Texas': 695662, 'New York': 141297,
             'Florida': 170312, 'Illinois': 149995}
area = pd.Series(area_dict)

states = pd.DataFrame({'population': population,
                       'area': area})
states

>                 area     population
> California      423967   38332521
> Florida         170312   19552860
> Illinois        149995   12882135
> New York        141297   19651127
> Texas           695662   26448193
```

It has an `index` attribute and a `column` attribute (which is of the same data type as the `index` attribute):

```python
states.index
> Index(['California', 'Florida', 'Illinois', 'New York', 'Texas'], dtype='object')

states.column
> Index(['area', 'population'], dtype='object')
```

> Thus the DataFrame can be thought of as a generalization of a two-dimensional NumPy array, where both the rows and columns have a generalized index for accessing the data.

## [Data Selection in Series](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.02-Data-Indexing-and-Selection.ipynb#scrollTo=L15TOebzFDuM)

Note the analogies with NumPy arrays with the terminology, e.g. "slicing", "masking", "fancy indexing".

```python
import pandas as pd
data = pd.Series([0.25, 0.5, 0.75, 1.0],
                 index=['a', 'b', 'c', 'd'])
data
> a    0.25
> b    0.50
> c    0.75
> d    1.00
> dtype: float64

data['b']
> 0.5

# slicing by explicit index
data['a':'c']
> a    0.25
> b    0.50
> c    0.75
> dtype: float64

# slicing by implicit integer index
# NOTE how it does not include the final index.
# unlike the slicing by explicit index (above)
data[0:2]
> a    0.25
> b    0.50
> dtype: float64

# masking
data[(data > 0.3) & (data < 0.8)]
> b    0.50
> c    0.75
> dtype: float64

# fancy indexing
data[['a', 'e']]
> a    0.25
> e    1.25
> dtype: float64
```

### `loc`, `iloc`

What problem they solve: if a `Series` has an explicit integer index, an indexing operation such as `data[1]` users explicit indices, while a slicing operation such as `data[1:3]` uses implicit (Python-style) index.

```python
data = pd.Series(['a', 'b', 'c'], index=[1, 3, 5])
data
> 1    a
> 3    b
> 5    c
> dtype: object

# explicit (Pandas) index when indexing
data[1]
'a'

# implicit (Python) index when slicing
data[1:3]
> 3    b
> 5    c
> dtype: object
```

How they solve it:

* `loc` always refers to the explicit (Pandas) index
* `iloc` always refers to the implicit (Python) index

```python
data.loc[1]
> 'a'

data.loc[1:3]
> 1    a
> 3    b
> dtype: object

data.iloc[1]
> 'b'

data.iloc[1:3]
> 3    b
> 5    c
> dtype: object
```
