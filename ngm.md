[[PageOutline]]

== Next Generation Modelling Infrastructure

=== NGM Modules

Software environment maintained by BoM NGM team

On Gadi, NGM modules are available on /g/data/access, and can be enabled with

```
module use /g/data/access/ngm/modules
```

The NGM modules will load an appropriate version based on the currently loaded compiler and mpi modules

==== Installed Modules

 * [lmod](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/lmod#): A lua-based version of environment modules
 * [jedi-stack](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/jedi-stack#): Build environment for JEDI Data Assimilation bundles
 * [jedi-fv3](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/jedi-fv3#): JEDI DA tools for fv3-based models
 * [fcm](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/fcm#): UM Build tool
 * [oasis3-mct](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/oasis3-mct#) Coupling library
 * [cylc](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/cylc#) Workflow Scheduler
 * [xios](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/xios#) IO Server
 * [ants](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/ants#) Unified Model Ancillary Tools
 * [nemo-utils](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/modules/nemo-utils#) NEMO Utilities


=== Meta-Modules

Meta-modules load the full environment needed to build a model. Load the module version matching the version of the model you're trying to build, e.g. for UM 12.2
```
module use /g/data/access/ngm/modules
module purge
module load build-um/12.2
```

==== Installed Modules

 * build-nemo
 * build-um

=== NGM Suites

Met Office Rose suites made available at NCI by the BoM NGM team.

==== Experiment Types

 * [GC - Global Coupled](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/GC#) 
 * [GA - Global Atmosphere](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/GA#) 
 * [GO - Global Ocean](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/GO#)
 * [RMED - Regional Models](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/RMED#)
 * [NWP - Numerical Weather Prediction](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/NWP#)
 * [Evaluation Suites](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/Evaluation#)


[Suite Porting Guide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm/suites/PortingGuide#)
