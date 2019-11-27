# nwp_pytools

## Initial thoughts

We propose "nwp_pytools" as the package name. There is a possibility that we could eventually end up with a total of 4 versions. There is a requirement to support both python2 and python3. Also, as a release strategy, it would be easier to manage if there is an unstable version for each of the above packages. The module could be potentially named as:

```
conda/nwp_pytools27
conda/nwp_pytools27_unstable or conda/nwp_pytools27_dev
conda/nwp_pytools3
conda/nwp_pytools3_unstable or conda/nwp_pytools3_dev
```

Note 1. It would be worth having a tag for a particular nwp_pytools version, indicating the Met Office "scitools" version it corresponds to. For example, the initial version of "nwp_pytools" seems to be working for suites which use "scitools/production-os-41-1" at the Met Office. Hence, a suggested name would be nwp_pytools27_production-os41-1 or nwp_pytools27_os41-1 (if collective preference is for a shorter name).

Note 2. The naming convention 'unstable' is used by CoE but we may use `dev` instead since each `dev` release would be reasonably stable and would become the basis for the next 'os' release (?) 

## Documentation on the installation of each individual environment

### Raijin

It was decided that the python2.7 based conda environment on Raijin will be called `nwp_pytools27`. This will be the sole BoM managed conda environment available on Raijin. The environment was developed with the following requirements in mind:
 * Can be used in various NWP related suites used here (e.g.: RES, GES, global PS)
 * Contains most of the packages used here in BoM. A package is only omitted if it gives conflict with another essential package which is necessary for suite runs.
 
The development and installation of nwp_pytools27 is described in the following links.

[nwp_pytools27 development](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/BomAccessDocumentation/bom-conda/nwp-pytools/nwp-pytools27/development#)

[nwp_pytools27 installation](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/BomAccessDocumentation/bom-conda/nwp-pytools/nwp-pytools27/installation#)

### Gadi

After discussions between Milton, Jin and Vinod, it has been agreed that the naming scheme could be of the format nwp_pytools2/YYYY.MM and nwp_pytools3/YYYY.MM. That is, two different "package names" for python 2 and 3 variants, with each environment identified by installation date (similar to Intel compilers). Users will get the latest environment by loading the package without specifying a version (e.g. module load nwp_pytools2).

It was found that for the same yml file, two versions of miniconda produce two different environments. This highlights the risk of depending on third party miniconda installations. Hence it is agreed that Bureau manages its own miniconda versions on Gadi. Wenming has already done this for the `conda/nwp_pytools27` environment on Raijin, where it used conda 4.4.11 (see section `Base installation`).

The environment related locations proposed by Wenming is:
```
conda software: ~access/bom/conda/software
conda channel: ~access/bom/conda/channel
conda envs: ~access/bom/conda/env
conda installations: ~access/apps/miniconda, 
modules files: ~access/modules/bom_conda_env
```

Later on the decision was taken to name the environment as [nwptools_py2].
  
#### nwptools_py2

The development and installation of nwp_pytools2 is described in the following links.

[nwptools_py2 development](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/BomAccessDocumentation/bom-conda/nwp-pytools/nwp-pytools2/development#)

[nwptools_py2 installation](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/BomAccessDocumentation/bom-conda/nwp-pytools/nwp-pytools2/installation#)


## Problems and fixes

* On Raijin, if you have already loaded `conda/python27` then to load `conda/nwp_pytools27` you have to unload `conda/python27`. However unloading `conda/python27` seems to leave behind some settings which produce weird side-effect: e.g. gvim behaves in a strange way. The best solution is not to use `conda/python27` at all.
