== Miniconda

Accessdev provides Python libraries to users using [Miniconda](http://conda.pydata.org/miniconda.html). Conda has the advantage that it provides a sophisticated dependency resolution mechanism for libraries, avoiding the need to create modules and track dependencies for individual libraries.

The environments used by ACCESS are available on the [Anaconda cloud](https://anaconda.org/accessdev). 

On Accessdev these environments are available as modules, under the `conda` name:

```
module load conda/python27
```

There are also modules `python/2.7-access` and `python3/3.5-access` which provide aliases to `conda/python27` and `conda/python35` respectively. This means that `module load python` will still work on Accessdev.

Anyone is also able to download a copy of the ACCESS environments to their own workstation using `conda`:

```
conda env create -n my-python27 accessdev/python27
source activate my-python27
```

```div style="background: #ffd; border: 3px ridge"
**Warning**: Conda environments can be large (several hundred megabytes), avoid installing them into your home directory at NCI

```

=== ACCESS environments

The current list of environments can be found at https://anaconda.org/accessdev

==== python27

A basic environment with Python 2.7

==== python35

A basic environment with Python 3.5

=== Requesting libraries

Libraries can be requested to be added to the ACCESS environment by emailing access_help@nci.org.au. Data analysis libraries will not be installed on Accessdev, we expect analysis to be performed on Raijin or the [Virtual Desktops](https://training.nci.org.au/course/index.php?categoryid=5)

=== Managing Environments

The environments are defined by [environment files](http://conda.pydata.org/docs/using/envs.html#create-environment-file-by-hand), which are a list of packages to install in YAML format.

The current environment file can be accessed by running e.g.:

```
anaconda download accessdev/python27
```

which will save the environment in the file `environment.yml`.

After adding any desired libraries, the new file can be uploaded with

```
anaconda login
anaconda upload -u accessdev environment.yml
```

Note you will need an account at https://anaconda.org and be a member of the `accessdev` group (contact Scott)

The environment can then be updated manually with

```
sudo -u conda /opt/miniconda/bin/conda env update -n python27 accessdev/python27
```

or by waiting overnight for the update cron job.
