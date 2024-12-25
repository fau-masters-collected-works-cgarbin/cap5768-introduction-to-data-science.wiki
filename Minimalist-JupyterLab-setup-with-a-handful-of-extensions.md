***
**NOTE**: [Visual Studio Code support for notebooks](https://code.visualstudio.com/docs/datascience/jupyter-notebooks) has reached the point where I now find it more efficient to work entirely within Visual Studio Code. It offers better support for code styling, [linting (static code checkers)](https://code.visualstudio.com/docs/python/linting), and [debugging](https://code.visualstudio.com/docs/datascience/jupyter-notebooks#_debug-a-jupyter-notebook). 
***

How to set up a minimalist [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) for data science with a few useful tools and extensions.

Getting started:

    pip install jupyterlab
    jupyter lab

And that's all we need to get started. The remainder of this document describes how to improve the environment.

## Creating a JupyterLab environment

Since this is an environment for data science, we need:

* JupyterLab itself
* NumPy, Pandas, and Matplotlib. Seaborn is not needed, but nice to have.
* A few tools and extensions to help with coding and debugging.

## The Python pieces

This is the `requirements.txt` file for the Python pieces we need.

```
jupyterlab
pandas
matplotlib
seaborn

# For the JupyterLab code formatter
# See more information below
jupyterlab_code_formatter

# The default formatters
# See https://jupyterlab-code-formatter.readthedocs.io/configuration.html to customize
black
isort

# For the JupyterLab variable inspector extension
# See more information below
lckr-jupyterlab-variableinspector
```

Save the text above into a `requirements.txt` file, then install all dependencies (it is strongly recommended to [create a separate environment first](https://docs.python.org/3/tutorial/venv.html)):

    pip install -r requirements.txt

## Tools and extensions

Now, we need to add some JupyterLab tools and extensions. We will install these tools and extensions (remember, it's a minimalist environment):

* [The code formatter](https://jupyterlab-code-formatter.readthedocs.io/), to help us write good code, that conforms to what other Python users expect (the official style guide for Python is known as [PEP-8](https://www.python.org/dev/peps/pep-0008/)). The pre-requisites (`jupyterlab_code_formatter`and the default formatters `black` and `isort`) have already been installed as part of the `requirements.txt` we created above. See the [customization instructions](https://jupyterlab-code-formatter.readthedocs.io/en/latest/how-to-use.html) to change the formatter.
* [A variable inspector](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/varInspector/README.html), so we don't have to litter our notebook with `print(...)` to understand what is going on. This is a great time saver. The extension has already been installed as part of the `requirements.txt` we created above. To open the inspector, right-click on a cell and choose `Open Variable Inspector`). You may want to move the inspector tab to the side to see the code and the variables at the same time.
* [The Jupyter debugger](https://jupyterlab.readthedocs.io/en/stable/user/debugger.html) to let us debug code.

## JupyterLab extensions

In addition to the extension lists above, JupyterLab has a [list of community-supported extensions](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/index.html).
