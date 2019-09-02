How to set up a minimalist [JupyterLab](https://github.com/jupyterlab/jupyterlab), with a handful of useful extensions.

JupyterLab is almost a drop-in replacement for Jupyter Notebook.

Instead of:

    pip install jupyter
    jupyter notebook

We use:

    pip install jupyterlab
    jupyter lab

And that's all we need to get started. The rest of this document describes how to get an environment in place that makes better use of JupyterLab's capabilities.

The instructions that follow may look complicated at a first glance, but there is really not much to it. Most of the text is to explain what is going on in details. If you want to see what is really needed, skip to the last section in the document for the list of commands to run (not even ten lines).

## Why JupyterLab instead of Jupyter Notebook

First, why JupyterLab instead of Jupyter Notebook: JupyterLab is the [evolution of Jupyter Notebook](https://blog.jupyter.org/jupyterlab-is-ready-for-users-5a6f039b8906) and will eventually replace it. Its main selling point is a powerful and [extensible environment](https://jupyterlab.readthedocs.io/en/stable/user/extensions.html).

In [July of 2019 version 1.0 was launched](https://github.com/jupyterlab/jupyterlab/milestone/2), officially taking it out of beta.

The official documentation is available [here](https://jupyterlab.readthedocs.io/en/stable/user/notebook.html). A good overview is available [here](https://towardsdatascience.com/jupyter-lab-evolution-of-the-jupyter-notebook-5297cacde6b).

## Creating a JupyterLab environment

Since this is an environment for data science, we need

* JupyterLab itself
* NumPy, Pandas, and Matplotlib. Seaborn is not needed, but nice to have.
* A few extensions to help with coding and debugging.

Putting it together, this is the `requirements.txt` file (don't bother with the comments for now - we will cover them later):

### The basics pieces

```
jupyterlab
pandas
matplotlib
seaborn

# For Jupyter code formatting - https://github.com/ryantam626/jupyterlab_code_formatter
autopep8
jupyterlab_code_formatter
```

Save the text above into a `requirements.txt` file, then install all dependencies (strongly recommended to [create a separate environment first](https://docs.python.org/3/tutorial/venv.html)):

    pip install -r requirements.txt

### The extensions

Now we need to add the extensions. We will install two extensions (remember, it's a minimalist environment):

* [A code formatter](https://github.com/ryantam626/jupyterlab_code_formatter), to help us write good code, that conforms to what other Python users expect (the official style guide for Python is known as [PEP-8](https://www.python.org/dev/peps/pep-0008/)).
* [A variable inspector](https://github.com/lckr/jupyterlab-variableInspector), so we don't have to litter our notebook with `print(...)` to understand what is going on. This is a great time saver.

JupyterLab extensions are written in JavaScript and run on Node.js. If you don't have Node.js yet, [download and install it](https://nodejs.org/en/download/).

With Node.js in place, install the extensions.

#### Code formatter

The official site for the code formatter is [here](https://github.com/ryantam626/jupyterlab_code_formatter).

The code formatter has two pieces, the extension itself and a Python package. We already installed the package above, as part of the `requirements.txt` installation. It's listed here again for completeness.

```
jupyter labextension install @ryantam626/jupyterlab_code_formatter
pip install jupyterlab_code_formatter
jupyter serverextension enable --py jupyterlab_code_formatter
```

The formatting option is now under `Edit` menu or the command palette.

#### Variable inspector

The official site for the variable inspector is [here](https://github.com/lckr/jupyterlab-variableInspector).

```
jupyter labextension install @lckr/jupyterlab_variableinspector
jupyter serverextension enable --py jupyterlab_variableinspector
```

The variable inspector is available in the context menu: right-click anywhere in the notebook and choose `Open Variable Inspector`. See a [nice animation on the official site](https://github.com/lckr/jupyterlab-variableInspector).

### Start JupyterLab

And now we can run JupyterLab:

    jupyter lab

## All-in-one

Assuming the `requirements.txt` file described above is saved in a folder and Node.js is already installed, this is a summary of the commands to get the environment in place, including the [Python virtual environment](https://docs.python.org/3/tutorial/venv.html):

```
python3 -m venv env # create a virtual environment
source env/bin/activate
pip install -r requirements.txt
jupyter labextension install @ryantam626/jupyterlab_code_formatter
jupyter serverextension enable --py jupyterlab_code_formatter
jupyter labextension install @lckr/jupyterlab_variableinspector
jupyter serverextension enable --py jupyterlab_variableinspector
jupyter lab
```
