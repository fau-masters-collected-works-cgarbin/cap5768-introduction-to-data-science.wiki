# [Data Manipulation with Pandas](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.00-Introduction-to-Pandas.ipynb)

Notes from chapter 3, [Data Manipulation with Pandas](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.00-Introduction-to-Pandas.ipynb).

Other references:

* [Official Pandas guide](https://pandas.pydata.org/pandas-docs/stable/user_guide/index.html)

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

### [`loc`, `iloc`](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.02-Data-Indexing-and-Selection.ipynb#scrollTo=qiJoM0BKfCQl)

What problem they solve: if a `Series` has an explicit integer index, an indexing operation such as `data[1]` uses explicit indices, while a slicing operation such as `data[1:3]` uses implicit (Python-style) index.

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

## [Data selection in DataFrame](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.02-Data-Indexing-and-Selection.ipynb#scrollTo=qipFNrLqfCQ1)

Given the DataFrame:

```
              area       pop     density 
California  423967  38332521   90.413926
Texas       695662  26448193   38.018740
New York    141297  19651127  139.076746
Florida     170312  19552860  114.806121
Illinois    149995  12882135   85.883763
```

The underlying data structure (a two-dimensional matrix) can be accessed with `values`:

```python
data.values

> array([[4.23967000e+05, 3.83325210e+07, 9.04139261e+01],
>        [6.95662000e+05, 2.64481930e+07, 3.80187404e+01],
>        [1.41297000e+05, 1.96511270e+07, 1.39076746e+02],
>        [1.70312000e+05, 1.95528600e+07, 1.14806121e+02],
>        [1.49995000e+05, 1.28821350e+07, 8.58837628e+01]])
```

Indexing with a name returns a column:

```python
data['area']

> California    423967
> Texas         695662
> New York      141297
> Florida       170312
> Illinois      149995
```

Contrast with indexing an array (the underlying array) with an integer, which returns a _row_:

```python
data.values[0]

> array([4.23967000e+05, 3.83325210e+07, 9.04139261e+01])
```

Thus the syntax to address specific rows and columns using array-style indexing needs a different convention.

To address specific pieces we use `loc`:

```python
data.loc['Texas':'Florida', 'pop':'density']

>                pop       density
> Texas     26448193	 38.018740
> New York  19651127	139.076746
> Florida   19552860	114.806121
```

The same can be done with `iloc`:

```python
data.iloc[1:4, 1:3]

>                pop       density
> Texas     26448193	 38.018740
> New York  19651127	139.076746
> Florida   19552860	114.806121
```

Slicing and masking return rows (compare with `data['area']` above, returning a column):

```python
data['Florida':'Illinois']

>             area       pop     density
> Florida   170312  19552860  114.806121
> Illinois  149995  12882135    85.88376
```

```python
data[data.density > 100]

>             area       pop     density
> Florida   170312  19552860  114.806121
> New York  141297  19651127  139.076746
```

## [Operating on Data in Pandas](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.03-Operations-in-Pandas.ipynb#scrollTo=ML-pOA67l_av)

### [Index alignment](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.03-Operations-in-Pandas.ipynb#scrollTo=HgPC6ZJQl_a_)

Pandas automatically aligns indices when performing operations in Series and DataFrames.

```python
area = pd.Series({'Alaska': 1723337, 'Texas': 695662,
                  'California': 423967}, name='area')
population = pd.Series({'California': 38332521, 'Texas': 26448193,
                        'New York': 19651127}, name='population')

population / area

> Alaska              NaN
> California    90.413926
> New York            NaN
> Texas         38.018740
```

It is also possible to specify a value for missing indices to avoid `NaN`:

```python
A = pd.Series([2, 4, 6], index=[0, 1, 2])
B = pd.Series([1, 3, 5], index=[1, 2, 3])

A.add(B, fill_value=0)

> 0    2.0
> 1    5.0
> 2    9.0
> 3    5.0
```

### Row-wise and column-wise

Operations between DataFrames and Series are applied row-wise by default.

Given the DataFrame `df`:

```
  Q R S T
0 3 8 2 4
1 2 6 4 8
2 6 1 3 8
```

Then an operation acts on the rows:

```python
df - df.iloc[0]

>    Q  R  S  T
> 0  0  0  0  0
> 1 -1 -2  2  4
> 2  3 -7  1  4
```

Use `axis=0` to apply the operation column-wise. But to do that we need to use the function form of the operation.

```python
df.subtract(df['R'], axis=0)

>    Q  R  S  T
> 0 -5  0 -6 -4
> 1 -4  0 -2  2
> 2  5  0  2  7
```

## [Hierarchical Indexing](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.05-Hierarchical-Indexing.ipynb#scrollTo=npcfBNu0E9sW)

### stack/unstack

```
California  2000    33871648  unstack
            2010    37253956  --------------->                     2000       2010
New York    2000    18976457                      California   33871648   37253956
            2010    19378102                      New York     18976457   19378102
Texas       2000    20851820            stack     Texas        20851820   25145561
            2010    25145561  <--------------
```

### `set_index`

A handy way to create multi-index DataFrames: use existing columns (that have repeated data).

```python
>    state       year  population
> 0  California  2000    33871648
> 1  California  2010    37253956
> 2  New York    2000    18976457
> 3  New York    2010    19378102
> 4  Texas       2000    20851820
> 5  Texas       2010    25145561

df.set_index(['state', 'year'])

>                   population
>      state  year
> California  2000    33871648
>             2010    37253956
> New York    2000    18976457
>             2010    19378102
> Texas       2000    20851820
>             2010    25145561
```

## [Aggregation and Grouping](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.08-Aggregation-and-Grouping.ipynb#scrollTo=mBVoVkCpjjWV)

DataFrame aggregation returns results within columns by default.

```
>           A         B
> 0  0.155995  0.020584
> 1  0.058084  0.969910
> 2  0.866176  0.832443
> 3  0.601115  0.212339
> 4  0.708073  0.181825

df.mean()

> A  0.477888
> B  0.443420
```

Use `axis` to aggregate by row (note that `axis` specifies the dimension to be collapsed).

```python
df.mean(axis='columns')

> 0    0.088290
> 1    0.513997
> 2    0.849309
> 3    0.406727
> 4    0.444949
```
Quick way to get common aggregated values for a DataFrame:

```
df.dropna().describe()
```

### [GroupBy: Split, Apply, Combine](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.08-Aggregation-and-Grouping.ipynb#scrollTo=5Hu0q2NKjjWn)

<img src="https://github.com/fau-masters-collected-works-cgarbin/cap5768-introduction-to-data-science/blob/master/images/pandas-groupby-split-apply-combine.png" width="500">

>  This makes clear what the groupby accomplishes:
>
> * The split step involves breaking up and grouping a DataFrame depending on the value of the specified key.
> * The apply step involves computing some function, usually an aggregate, transformation, or filtering, within the individual groups.
> * The combine step merges the results of these operations into an output array.
>
> While this could certainly be done manually using some combination of the masking, aggregation, and merging commands covered earlier, an important realization is that the intermediate splits do not need to be explicitly instantiated. Rather, the GroupBy can (often) do this in a single pass over the data, updating the sum, mean, count, min, or other aggregate for each group along the way. The power of the GroupBy is that it abstracts away these steps: the user need not think about how the computation is done under the hood, but rather thinks about the operation as a whole.

`groupby` does not return a `DataFrame`; it returns a `DataFrameGroupBy`. It is conceptually a view into the `DataFrame`, from which aggregate functions and other operations can be used. This results in an efficient implementation.

```
planets.groupby('method')
> <pandas.core.groupby.DataFrameGroupBy object at 0x117272160>

planets.groupby('method')['orbital_period']
> <pandas.core.groupby.SeriesGroupBy object at 0x117272da0>

planets.groupby('method')['orbital_period'].median()
> Astrometry                         631.180000
> Eclipse Timing Variations         4343.500000
> Imaging                          27500.000000
> Microlensing                      3300.000000
> Orbital Brightness Modulation        0.342887
> Pulsar Timing                       66.541900
> Pulsation Timing Variations       1170.000000
> Radial Velocity                    360.200000
> Transit                              5.714932
> Transit Timing Variations           57.011000
```

### [Aggregate, filter, transform, apply](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.08-Aggregation-and-Grouping.ipynb#scrollTo=dSZIO-2bjjXC)

Using this DataFrame for the examples:

```
      key   data1   data2
0       A       0       5
1       B       1       0
2       C       2       3
3       A       3       3
4       B       4       7
5       C       5       9
```

#### Aggregate

Can take multiple functions or different functions for each column.

```python
df.groupby('key').aggregate(['min', np.median, max])

df.groupby('key').aggregate({'data1': 'min',
                             'data2': 'max'})
```

#### Filtering

Drop data based on _group_ properties.

The result is (usually) a reduced version of the original dataset.

```python
def filter_func(x):
    return x['data2'].std() > 4

df.groupby('key').filter(filter_func)

>       key   data1   data2
> 1       B       1       0
> 2       C       2       3
> 4       B       4       7
> 5       C       5       9
```

How it works.

1. `groupby` groups the data set on the given column
1. The filter function is applied to each group created from the DataFrame
1. If the filter returns `True`, the group is kept; otherwise, it's removed

We can see that happening if we add logs the filter function:

```python
def filter_func(x):
    print(type(x))
    print(x)
    
    s = x['data2'].std()
    print("std = {:.2f} - will {}".format(s, "keep" if s > 4 else "reject"))
          
    return s > 4

df.groupby('key').filter(filter_func)

> <class 'pandas.core.frame.DataFrame'>
>   key  data1  data2
> 0   A      0      5
> 3   A      3      3
> std = 1.41 - will reject
> <class 'pandas.core.frame.DataFrame'>
>   key  data1  data2
> 1   B      1      0
> 4   B      4      7
> std = 4.95 - will keep
> <class 'pandas.core.frame.DataFrame'>
>   key  data1  data2
> 2   C      2      3
> 5   C      5      9
> std = 4.24 - will keep
> <class 'pandas.core.frame.DataFrame'>
>   key  data1  data2
> 0   A      0      5
> 3   A      3      3
> std = 1.41 - will reject
> <class 'pandas.core.frame.DataFrame'>
>   key  data1  data2
> 1   B      1      0
> 4   B      4      7
> std = 4.95 - will keep
> <class 'pandas.core.frame.DataFrame'>
>   key  data1  data2
> 2   C      2      3
> 5   C      5      9
> std = 4.24 - will keep
```

From the logs we can see that:

* The filter function gets a DataFrame created with `groupby`.
* We see the same DataFrame multiple times (one for each column - guess).
* Since we have a DataFrame, we can operate on it anyway we need - in this case it's the `std()` function.
* `std()` is greater than 4 when `key` is `B` or `C` - these are kept

#### Transformation

Transformation applies an operation to all items.

It results in a DataFrame of the same _length_ as the original one, with new (transformed) data.

```python
df.groupby('key').transform(lambda x: x - x.mean())

>      data1    data2
> 0     -1.5      1.0
> 1     -1.5     -3.5
> 2     -1.5     -3.0
> 3      1.5     -1.0
> 4      1.5      3.5
> 5      1.5      3.0
```

It is possible to use more than one function ([source](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.transform.html)):

```
s.transform([np.sqrt, np.exp])
```

#### `apply()`

This is the "do what you want" option: the function can do whatever it needs to, as long as it returns a DataFrame, a Series or a scalar. The `apply()` function will combine the results into a DataFrame.

But the [Pandas documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.core.groupby.GroupBy.apply.html) has this warning:

> While apply is a very flexible method, its downside is that using it can be quite a bit slower than using more specific methods like agg or transform. Pandas offers a wide range of method that will be much faster than using apply for their specific purposes, so try to use them before reaching for apply.

```python
def norm_by_data2(x):
    # x is a DataFrame of group values
    x['data1'] /= x['data2'].sum()
    return x

display('df', "df.groupby('key').apply(norm_by_data2)")
```

#### [Specifying a split key](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.08-Aggregation-and-Grouping.ipynb#scrollTo=OsYC3h5AjjXQ)

All examples above used a column name to split the DataFrame.

It is also possible to split in other ways:

* Specific index names
* A dictionary that maps groups of keys into one key
* Any Python function

## [Pivot Tables](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.09-Pivot-Tables.ipynb)

### Aggregation vs. Pivot Tables

The dataset:

```python
import numpy as np
import pandas as pd
import seaborn as sns
titanic = sns.load_dataset('titanic')
``` 

Survivors by genre and class, using aggregation: 

```python
titanic.groupby(['sex', 'class'])['survived'].aggregate('mean').unstack()
```

Using pivot table:

```python
titanic.pivot_table('survived', index='sex', columns='class')
```

```
class      First      Second       Third
sex			
female  0.968085    0.921053    0.500000
male    0.368852    0.157407    0.135447
```

## [Working with Strings](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.10-Working-With-Strings.ipynb)

See also [Pandas documentation on this topic](https://pandas.pydata.org/pandas-docs/stable/user_guide/text.html).

`Series` support vectorized string operations with `.str`. It also handles missing values (e.g. `None`).

```python
names.str.capitalize()
```

## [Working with Time Series](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.11-Working-with-Time-Series.ipynb)

### NumPy `datetime64` unit is flexible

> One detail of the datetime64 and timedelta64 objects is that they are built on a fundamental time unit. Because the datetime64 object is limited to 64-bit precision, the range of encodable times is  264  times this fundamental unit. In other words, datetime64 imposes a trade-off between time resolution and maximum time span.

This will create a day-based `datetime64`:

```python
p.datetime64('2015-07-04')
```

This will create a minute-based one:

```python
np.datetime64('2015-07-04 12:00')
```

Or we can specify a unit:

```python
np.datetime64('2015-07-04 12:59:59.50', 'ns')
```

## [High-Performance Pandas: `eval()` and `query()`](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.12-Performance-Eval-and-Query.ipynb#scrollTo=Tn3A-_meIpoU)

Motivation:

> As we've already seen in previous sections, the power of the PyData stack is built upon the ability of NumPy and Pandas to push basic operations into C via an intuitive syntax: examples are vectorized/broadcasted operations in NumPy, and grouping-type operations in Pandas. While these abstractions are efficient and effective for many common use cases, they often rely on the creation of temporary intermediate objects, which can cause undue overhead in computational time and memory use.
> 
> As of version 0.13 (released January 2014), Pandas includes some experimental tools that allow you to directly access C-speed operations without costly allocation of intermediate arrays. These are the eval() and query() functions, which rely on the Numexpr package.

This operation:

```
mask = (x > 0.5) & (y < 0.5)
```

Translates into these steps, creating intermediate objects:

```
tmp1 = (x > 0.5)
tmp2 = (y < 0.5)
mask = tmp1 & tmp2
```

There are two interfaces:

* Pandas: it's based on the Numexpr library, but does not implement all operations the library has.
* Numexpr: the library Pandas uses behind the scenes. It has more functions than what Pandas exposes through its `eval()` and `query()`.

### Pandas `eval()` vs. `DataFrame.eval()`

There a Pandas `eval()` and a `DataFrame.eval()`. Both can operate on columns, but the DataFrame version has a more succinct syntax.

```python
# Pandas eval()
pd.eval("(df.A + df.B) / (df.C - 1)")

# DataFrame eval()
df.eval('(A + B) / (C - 1)')
```

### Assigning/modifying columns

Column D will be created (or modified, if it already exists).

```python
df.eval('D = (A + B) / C', inplace=True)
```

### `DataFrame.query()`

The `query()` function is the DataFrame equivalent of the Pandas eval for filters.

```python
# Pandas
result = pd.eval('df[(df.A < 0.5) & (df.B < 0.5)]')

# DataFrame
result = df.query('A < 0.5 and B < 0.5')
```

### [Performance: When to Use These Functions](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.12-Performance-Eval-and-Query.ipynb#scrollTo=aVbik8rnIppf)

> On the performance side, eval() can be faster even when you are not maxing-out your system memory. The issue is how your temporary DataFrames compare to the size of the L1 or L2 CPU cache on your system (typically a few megabytes in 2016); if they are much bigger, then eval() can avoid some potentially slow movement of values between the different memory caches. In practice, I find that the difference in computation time between the traditional methods and the eval/query method is usually not significant–if anything, the traditional method is faster for smaller arrays! The benefit of eval/query is mainly in the saved memory, and the sometimes cleaner syntax they offer.

See more in the [Pandas documentation](http://pandas-docs.github.io/pandas-docs-travis/) (search for "performance" - the exact section may vary from one version to another).
