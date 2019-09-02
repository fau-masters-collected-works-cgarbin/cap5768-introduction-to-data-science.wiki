Things I learned when reading [Python Data Science Handbook](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/Index.ipynb#scrollTo=Ncq4XiB_UDD0), one of the textbooks we used in the class.

While I had some experience with NumPy and Pandas, reading the book carefully taught me new concepts and features.

This wiki is not an intro to NumPy or Pandas. It lists what I learned beyond the basic usage of NumPy and Pandas. For example, why certain features work in a certain way.

# [The Basics Of NumPy](https://colab.research.google.com/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/02.01-Understanding-Data-Types.ipynb#scrollTo=DHEFxUpkAMyU)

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

```
big_array = np.random.rand(1000000)
%timeit sum(big_array)    # Python sum()
%timeit np.sum(big_array) # NumPy np.sum()

10 loops, best of 3: 104 ms per loop    # Python
1000 loops, best of 3: 442 µs per loop  # NumPy
```

> ⚠️ Therefore, **always** prefer the NumPy function over the Python function.

But this representation has a cost: all elements of a NumPy array must be of the same data type. Usually it's not a problem, just need to keep it mind.


