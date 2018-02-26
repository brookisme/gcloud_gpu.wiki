The setup up script, [instance-setup.sh](https://github.com/brookisme/gcloud_gpu/blob/master/instance-setup.sh), installs a number of python modules, in both py2 and py3 environments, as well as setting up some directories and aliases. 

The Python Environments are managed via Anaconda and include jupyter, numpy, pandas, scikit,... by default.

Note the installation of the various "geo-tools" as well as tensorflow can be skipped my passing the skip-tf/geo params.

1. [PY3 Install List](#py3)
2. [PY2 Install List](#py2)
3. [Aliases, DIRs, Etc...](#alias_env)


<a name='py3'>

---

## Python-3

- TensorFlow
- GDAL
- PyTorch
- TorchDivison
- cuda80
- Theano
- Keras
- unzip
- tree
- p7zip-full
- Kaggle-CLI
- libgcc
- bcolz
- gitnb

##### GEO-TOOLS (optional)

- shapely
- cartopy
- fiona
- rasterio
- geopandas


<a name='py2'>

---

## Python-2

- keras
- libgcc
- bcolz

<a name='alias_env'>

---

## Aliases, DIRs, Etc..

##### ALAISES/ENV

- `gpo` = `git push origin`
- `gs` = `git status`
- `gc` = `git commit`
- `vibash` = `vi ~/.bashrc`
- `sourcebash` = `. ~/.bashrc`
- `jnb` launches a python notebook
- the python-2 environment is called py2 (`source activate py2`)
- `source activate` is aliased by `sa`
- `source deactivate` is aliased by `sd`
- `kerastf`,`kerasth` switch the keras backend to tensorflow,theano respectively

```bash
# example: go to py2
$ sa py2
$ kerasth

# return to default py3
$ sd
$ kerastf
```

##### DATA/WEIGHTS

There are directories in the root directory DATA and WEIGHTS which in which I claim all data and weights should go.

- its not in a project directory because you might want to use the same set of data/weights in more than one project, or have different version of projects and you certainly don't want to be copying or moving data around
- its in root, instead of user root, in case other users are also using this instance and logging into a different user root but want access to the same data and weights
- its easy to access
    + I've set up bash alaises `cddata` and `cdweights` so its easy to get there from the command line
    + I've exported the environment vars `DATA` and `WEIGHTS` so that python scripts can access it `os.environ.get('DATA')`.

