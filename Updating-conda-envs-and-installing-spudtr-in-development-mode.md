Notes on how to set up an new/updated conda environment for developing spudtr

All of these commands are run at a shell command prompt, not in python.

1. create a fresh conda environment with the latest development version of spudtr like so:

```
conda create -n ENV_NAME spudtr -c kutaslab/label/pre-release -c defaults -c conda-forge
conda activate ENV_NAME

```

This is useful because it installs a minimal environment with the latest compatible versions of the spudtr dependencies ... numpy, scipy, pandas, mne, etc. This is essentially what TravisCI does when it builds `spudtr` for pytesting.

2. Navigate to the working directory of your local spudtr git repo with the file `setup.py` and run

```
pip uninstall spudtr
pip install -e .
```
Pip is able to uninstall the spudtr package that conda installed if it can find it. If it doesn't work, try deactivating and reactivating the environment, and doing it again. 

Yes, this is a bit strange ... it asks pip to uninstall the conda version of spudtr you just installed and then install the local spudtr package in development mode. Doing this means that python `import spudtr` in this environment loads the package from your local repo so the changes you make show up in the pytests, notebooks, etc.. in this environment.

3.  Verify that spudtr is installed in development mode like so:

```
python -c "import spudtr; print(spudtr.__file__)"
```

The result should be the `__init__.py` file in your **local git repo** like `~/my_projects/spudtr/spudtr/__init__.py` **NOT** in the environment site-packages, like `~/.conda/envs/ENV_NAME/lib/python3.7/site-packages/spudtr/spudtr/__init__.py`

And `conda list` should show spudtr as on the channel `<develop>` something like this:
```
conda list spudtr
# packages in environment at /home/turbach/miniconda3/envs/spudtrD:
#
# Name                    Version                   Build  Channel
spudtr                    0.0.10.dev1               dev_0    <develop>
```

4. Once you have `spudtr` installed in development mode, you can conda install the other packages you need into the new environment for software development, and or docs, at least these maybe others too:

```
conda install black codecov pytest-cov jupyter -c defaults -c conda-forge
conda install nbsphinx sphinx_rtd_theme -c conda-forge
```

5. Now you can work on spudtr code, see the wiki page [Versions and releases](https://github.com/kutaslab/spudtr/wiki/Versions-and-releases).