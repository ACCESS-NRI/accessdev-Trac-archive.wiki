## Rose and cylc version upodates
The default versions of rose and cylc on accessdev and raijin will be updated as new versions are released. The current and previous default versions will be kept but older versions may be removed if there's been no recent use (rose on raijin logs which version is used).

Running suites will not be affected by an upgrade because the environment variables ROSE_VERSION and CYLC_VERSION record which versions they started with.

If for some reason you need to run a suite at the particular version you can specify this with, e.g.
```
ROSE_VERSION=2016.02.0 CYLC_VERSION=6.9.1 rose suite-run
```

Note that matching versions of rose and cylc should be used (see following table for compatible versions). 

If you are restarting a stopped suite

There may also be problems using a newer version of gcylc to control an old suite. To use a particular version
```
CYLC_VERSION=6.7.2 gcylc suite
```

## Version history

| Rose | Cylc | Became Default | Removed | Related tickets |
| --- | --- | --- | --- | --- |
| 2014-05   | 5.4.14 | 2014  |  | |
| 2015.02.0 | 6.3.0  |  - | | #148 |
| 2015.04.1 | 6.4.1  | 2015-06-03 | | #190 |
| 2015.11.0 | 6.7.2  | 2015-11-10 | | #199 |
| 2016.03.0 | 6.9.1  | 2016-03-17 | | #262 |
| 2016.05.0 | 6.10.0 | | | #274 |  |
