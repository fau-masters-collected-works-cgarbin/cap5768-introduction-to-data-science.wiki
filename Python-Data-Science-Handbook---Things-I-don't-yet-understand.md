Things from the textbook [Python Data Science Handbook](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.00-Introduction-to-Pandas.ipynb) that I don't yet understand.

# `np.newaxis` used to calculate the distance between points

From the [k-nearest neighbor example](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.08-Sorting.ipynb#scrollTo=ocmCQFHJHWNz): why do we need `np.newaxis` in these particular places?

Is starts with a 10x2 matrix, where each row is the (x,y) coordinate for the point:

```python
X = rand.rand(10, 2)
display(X)
> array([[0.00706631, 0.02306243],
>        [0.52477466, 0.39986097],
>        [0.04666566, 0.97375552],
>        [0.23277134, 0.09060643],
>        [0.61838601, 0.38246199],
>        [0.98323089, 0.46676289],
>        [0.85994041, 0.68030754],
>        [0.45049925, 0.01326496],
>        [0.94220176, 0.56328822],
>        [0.3854165 , 0.01596625]])
```

Then it calculates the distance squared as

    dist_sq = np.sum((X[:, np.newaxis, :] - X[np.newaxis, :, :]) ** 2, axis=-1)

Unpacking the first part:

    # for each pair of points, compute differences in their coordinates
    differences = X[:, np.newaxis, :] - X[np.newaxis, :, :]

But it's still not clear why we need the `np.newaxis` in those specific places. I know it's related to the broadcast of the `-` operator, but still can't see why.

The first part results in:

```python
X[:, np.newaxis, :]
> array([[[0.00706631, 0.02306243]],
>        [[0.52477466, 0.39986097]],
>        [[0.04666566, 0.97375552]],
>        [[0.23277134, 0.09060643]],
>        [[0.61838601, 0.38246199]],
>        [[0.98323089, 0.46676289]],
>        [[0.85994041, 0.68030754]],
>        [[0.45049925, 0.01326496]],
>        [[0.94220176, 0.56328822]],
>        [[0.3854165 , 0.01596625]]])
```

The second part results in:

```python:
X[np.newaxis, :, :]
> array([[[0.00706631, 0.02306243],
>         [0.52477466, 0.39986097],
>         [0.04666566, 0.97375552],
>         [0.23277134, 0.09060643],
>         [0.61838601, 0.38246199],
>         [0.98323089, 0.46676289],
>         [0.85994041, 0.68030754],
>         [0.45049925, 0.01326496],
>         [0.94220176, 0.56328822],
>         [0.3854165 , 0.01596625]]])
```

They can be visualized as

```
X[:, np.newaxis, :]             X[np.newaxis, :, :]
Shape = (10, 1, 2)              Shape = (1, 10, 2)
 +-----------------------+      +-----------------------+
 | +-------------------+ |      | +-------------------+ |
 | | +---------------+ | |      | | +---------------+ | |
 | | | x, y          | | |      | | | x, y          | | |
 | | +---------------+ | |      | | +---------------+ | |
 | +-------------------+ |      | | +---------------+ | |
 | +-------------------+ |      | | | x, y          | | |
 | | +---------------+ | |      | | +---------------+ | |
 | | | x, y          | | |      | +-------------------+ |
 | | +---------------+ | |      ...
 | +-------------------+ | 
 ...    
```

# `transform` is called for `Series` and `DataFrame`

Not so much about the book, but Pandas itself.

When using `transform`, the transformation function is called for the `Series` in the DataFrame and the DataFrame itself. Seems to be an extra call?

```python
rng = np.random.RandomState(0)
df = pd.DataFrame({'key': ['A', 'B', 'C', 'A', 'B', 'C'],
                   'data1': range(6),
                   'data2': rng.randint(0, 10, 6)},
                   columns = ['key', 'data1', 'data2'])

def fmean(x):
  print("---------")
  print(type(x))
  print(x)
  transformed = x - x.mean()
  print(transformed)
  return transformed

df.groupby('key').transform(fmean)
```

Results in:

```
---------
<class 'pandas.core.series.Series'>
0    0
3    3
Name: data1, dtype: int64
0   -1.5
3    1.5
Name: data1, dtype: float64
---------
<class 'pandas.core.series.Series'>
0    0
3    3
Name: data1, dtype: int64
0   -1.5
3    1.5
Name: data1, dtype: float64
---------
<class 'pandas.core.series.Series'>
0    5
3    3
Name: data2, dtype: int64
0    1.0
3   -1.0
Name: data2, dtype: float64
---------
<class 'pandas.core.frame.DataFrame'>
   data1  data2
0      0      5
3      3      3
   data1  data2
0   -1.5    1.0
3    1.5   -1.0
---------
<class 'pandas.core.series.Series'>
1    1
4    4
Name: data1, dtype: int64
1   -1.5
4    1.5
Name: data1, dtype: float64
---------
<class 'pandas.core.series.Series'>
1    1
4    4
Name: data1, dtype: int64
1   -1.5
4    1.5
Name: data1, dtype: float64
---------
<class 'pandas.core.series.Series'>
1    0
4    7
Name: data2, dtype: int64
1   -3.5
4    3.5
Name: data2, dtype: float64
---------
<class 'pandas.core.series.Series'>
2    2
5    5
Name: data1, dtype: int64
2   -1.5
5    1.5
Name: data1, dtype: float64
---------
<class 'pandas.core.series.Series'>
2    2
5    5
Name: data1, dtype: int64
2   -1.5
5    1.5
Name: data1, dtype: float64
---------
<class 'pandas.core.series.Series'>
2    3
5    9
Name: data2, dtype: int64
2   -3.0
5    3.0
```

# Using double brackets `[[...]]` in Pandas

Noticed in the [pivot table chapter](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.09-Pivot-Tables.ipynb#scrollTo=EI6Q0RoYwDsB): the code below uses double brackets `[[...]]`:

```python
import numpy as np
import pandas as pd
import seaborn as sns
titanic = sns.load_dataset('titanic')

print(type(titanic.groupby('sex')[['survived']].mean()))
titanic.groupby('sex')[['survived']].mean()
```

Why do we need double, instead of single brackets?

## Answer

Double brackets return a `DataFrame`, while single brackets return a `Series`:

```python
print(type(titanic.groupby('sex')[['survived']].mean()))
> <class 'pandas.core.frame.DataFrame'>

print(type(titanic.groupby('sex')['survived'].mean()))
> <class 'pandas.core.series.Series'>
```

The double brackets is not a Pandas syntax. It's the Python syntax for an array. Therefore, when we use double brackets we are passing an array of column names to the function. It may have one or more columns.
