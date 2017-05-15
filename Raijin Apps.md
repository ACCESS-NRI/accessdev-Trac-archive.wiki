= ACCESS apps
[[PageOutline]]

ACCESS supports a number of climate-science related programs and libraries on Raijin that we make available to the community.

To make use of these modules you'll first need to run
```
module use ~access/modules
```
If you make regular use of the modules you can also add this to your `~/.bashrc` or `~/.cshrc` file.

For help with using these libraries at NCI, or to request a library be added, email access_help@nf.nci.org.au

== Anaconda

Anaconda is available on Raijin, Accessdev and the Virtual Desktops using

```
module use /g/data3/hh5/public/modules
module load conda/analysis3
```

The `analysis3` and `analysis27` environments have a wide selection of climate-science related libraries, more can be requested by emailing the helpdesk.

[[User Guides/conda|ACCESS Conda User Guide]]

== Pythonlib Modules

The base Python module at NCI comes with Numpy and Scipy. We also have the following libraries available, which can be loaded using
```
module use ~access/modules
module load pythonlib/<packagename>
```
(replace `<packagename>` with the name of the package you wish to load from the list below)

Loading multiple libraries at once using modules can cause dependency issues, we recommend using the Anaconda environments.

=== Plotting

* [basemap](https://pypi.python.org/pypi/basemap) -- Plot data on map projections with matplotlib
* [cartopy](http://scitools.org.uk/cartopy/index.html) -- A library providing cartographic tools for python
* [cdat-lite](https://pypi.python.org/pypi/cdat-lite) -- Core components of the Climate Data Analysis tools
* [iris](http://scitools.org.uk/iris/index.html) -- A Python library for Meteorology and Climatology
* [PIL](https://pypi.python.org/pypi/PIL) -- Python Imaging Library
* [Shapely](https://pypi.python.org/pypi/Shapely) -- Geometric objects, predicates, and operations
* [pyshp](https://pypi.python.org/pypi/pyshp) -- Pure Python read/write support for ESRI Shapefile format

=== Scientific coding

* [Biggus](https://pypi.python.org/pypi/Biggus) -- Virtual large arrays and lazy evaluation
* [ScientificPython](https://pypi.python.org/pypi/ScientificPython) -- Various Python modules for scientific computing
* [netCDF4](https://pypi.python.org/pypi/netCDF4) -- python/numpy interface to netCDF library
* [numpy](https://pypi.python.org/pypi/numpy) -- NumPy: array processing for numbers, strings, records, and objects.
* [pandas](https://pypi.python.org/pypi/pandas) -- Powerful data structures for data analysis, time series,and statistics
* [umfile_utils](https://trac.nci.org.au/trac/access_tools)
* [bufr-metadb](https://github.com/mraspaud/python-bufr) [bufr-transform](https://github.com/mraspaud/python-bufr) -- 
Generic BUFR file reader written in python. File support is similar to the ECMWF BUFR library.
* [cmor](http://www2-pcmdi.llnl.gov/cmor) -- Climate Model Output Rewriter
* [drslib](https://pypi.python.org/pypi/drslib) -- A library for processing the CMIP5 Data Reference Syntax
* [f90nml](https://pypi.python.org/pypi/f90nml) -- Fortran 90 namelist parser
* [nmlcompare](http://climate-cms.unsw.wikispaces.net/nmlcompare) -- Fortran 90 namelist comparison tool
* [python-bufr](https://pypi.python.org/pypi/python-bufr) -- Generic Python BUFR file reader based on the ECMWF BUFR library
* [payu](https://pypi.python.org/pypi/payu) -- A climate model workflow manager for supercomputing environments.
* [h5py](https://pypi.python.org/pypi/h5py) -- Read and write HDF5 files from Python
* [pygrib](https://github.com/jswhit/pygrib) -- Read and write GRIB files (edition 1 and 2)

=== Other coding

* [Cython](https://pypi.python.org/pypi/Cython)
* [ipython](https://pypi.python.org/pypi/ipython)
* [mock](https://pypi.python.org/pypi/mock)
* [nose](https://pypi.python.org/pypi/nose)
* [pep8](https://pypi.python.org/pypi/pep8)
* [pip](https://pypi.python.org/pypi/pip)
* [pytest](https://pypi.python.org/pypi/pytest)
* [six](https://pypi.python.org/pypi/six)
* [MySQL-python](https://pypi.python.org/pypi/MySQL-python)
* [PyYAML](https://pypi.python.org/pypi/PyYAML)
* [pp](https://pypi.python.org/pypi/pp)
* [pyke](https://pypi.python.org/pypi/pyke)
* [pyzmq](https://pypi.python.org/pypi/pyzmq)
* [sh](https://pypi.python.org/pypi/sh)
* [rpy2](https://pypi.python.org/pypi/rpy2)

== Other Packages

```
module use ~access/modules
module load <packagename>
```
(replace `<packagename>` with the name of the package you wish to load from the list below)

* bufrdc
* cap
* cawcr-utils
* cylc
* drhook
* dummygrib
* emos340emailling
* fcm
* gapi199
* gcom
* geos
* grib-api
* jasper
* libmo_unpack
* libpng
* magics++
* magics2
* mars
* [mdssdiff](https://github.com/coecms/mdssdiff) -- compare directory on MDSS and local filesystem
* metview
* mysql
* mysql5.1
* ncas-utils
* [nccompress](http://climate-cms.unsw.wikispaces.net/NetCDF+Compression+Tools) -- netCDF compression tools
* nmoc-utils
* oasis3
* oasis3-mct
* odb
* openjpeg
* [PFunit](http://pfunit.sourceforge.net) Parallel Unit Testing for Fortran
* pspline
* py_utils
* pythonlib
* rose
* sidl
* sms
* verify
* xxdiff
* zlib
