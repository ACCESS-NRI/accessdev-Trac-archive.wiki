== jedi-fv3

JEDI DA tools for fv3-based models

[Homepage](https://www.jcsda.org/jedi-fv3)

[User Documentation](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/)

[Repository](https://github.com/JCSDA/fv3-bundle)

[Install Scripts](https://git.nci.org.au/bom/ngm/install-jedi-fv3)

![https://accessdev.nci.org.au/jenkins/buildStatus/icon?job=BOM%2Fngm%2Finstall-jedi-fv3%2Fmaster, link=https://accessdev.nci.org.au/jenkins/job/BOM/job/ngm/job/install-jedi-fv3](https://accessdev.nci.org.au/jenkins/buildStatus/icon?job=BOM%2Fngm%2Finstall-jedi-fv3%2Fmaster, link=https://accessdev.nci.org.au/jenkins/job/BOM/job/ngm/job/install-jedi-fv3)

=== Usage notes

To compile your own version of jedi-fv3 load prerequisites using the [jedi-stack](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/jedi-stack#) module then follow the instructions in the documentation from ['Step 2: Build fv3-bundle'](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/learning/tutorials/level2/dev-container.html#step-2-build-fv3-bundle) (make sure that you set up 'git lfs').

When using OpenMPI you must add an additional flag to ecbuild indicating where to find Fortran modules:
```
ecbuild --build=Release -DMPI_Fortran_ADDITIONAL_INCLUDE_DIRS=$OPENMPI_ROOT/include/$NCI_COMPILER_TYPE ../fv3-bundle
```

Following the [tutorial](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/learning/tutorials/level1/run-jedi.html#step-3-run-a-jedi-application) requires building the bundle yourself, as that will download the required sample data. You will need to edit the paths in the tutorial files (under the 'tutorials' directory of fv3-bundle), changing `/opt/jedi/build` to the directory where you built fv3-bundle, e.g. with something like:
```
for file in $(find tutorials -type f); do
    # Replace $PWD/build with the path to your own build directory
    sed -i "s:/opt/jedi/build:$PWD/build:" $file
done
```
