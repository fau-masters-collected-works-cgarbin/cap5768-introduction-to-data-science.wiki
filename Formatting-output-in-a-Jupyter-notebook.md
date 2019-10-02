## Formatting Pandas DataFrame precision

```python
import pandas as pd
import seaborn as sns

iris = sns.load_dataset("iris")

with pd.option_context('display.float_format', '{:0.2f} cm'.format):
    display(iris.pivot_table(
        'petal_length', index='species', aggfunc=['mean', 'std']))
```

List of Pandas [display options](https://pandas.pydata.org/pandas-docs/stable/user_guide/options.html).
