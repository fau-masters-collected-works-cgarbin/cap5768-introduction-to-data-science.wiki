## Formatting Pandas DataFrame numeric fields

```python
import pandas as pd
import seaborn as sns

iris = sns.load_dataset("iris")

with pd.option_context('display.float_format', '{:0.2f} cm'.format):
    display(iris.pivot_table(
        'petal_length', index='species', aggfunc=['mean', 'std']))
```

List of Pandas [display options](https://pandas.pydata.org/pandas-docs/stable/user_guide/options.html).

Pandas [styling documentation](https://pandas.pydata.org/pandas-docs/stable/user_guide/style.html).

## Adding a gradient to a DataFrame output

```
top_ten_disagreements.style.format('{:.3f}') \
    .background_gradient(subset=[1,2,3,4,5], cmap='binary',
                         axis='columns', low=0, high=1)
```

Choose the colormap carefully. See guidelines and examples in [this Pandas tutorial](https://matplotlib.org/3.1.1/tutorials/colors/colormaps.html).
