```
#!div style="max-width: 1000px; margin: 0 auto;"

[[PageOutline]]

= GA6 N96 UM10.2

== Configuration Information

[[TicketQuery(id=252, format=table)]]

 Rose Job::  
    u-aa809
 Changelog:: 
    roses-u:log:a/a/8/0/9/trunk

 Description::

    The Met Office's official GA6 release for atmosphere-only N96 resolution at UM10.2, modified to run on 
    Raijin by ARCCSS CMS. 

    Based on the Met Office internal job GA:wiki:GAJobs/mi-ag338, modifications include:
      * Cylc suite modified for Raijin's PBS queue
      * Build settings changed to `nci-x86-ifort`
      * Met Office internal paths changed to point to TIDS mirror
      * Postprocessing task disabled (uses Met Office specific archive system)

    More information about GA6 may be found on the Met Office trac: GA:wiki:GADocumentation/GA6.0


 Run Instructions::

    On Accessdev:
    [{
    rosie checkout u-aa809
    cd ~/roses/u-aa908
    rose suite-run
    ```

    Model will run for 20.5 model years, resubmitting every 1 model month

 Reviews::
  * [./ReleaseReview](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/./ReleaseReview#)

== Models

 Atmosphere::
```
UM 10.2 with Met Office branches
N96 Global Resolution, 85 Levels
```

  Ocean::
```
N/A
```

  Sea Ice::
```
N/A
```

   Coupler::
```
N/A
```

== Input Data

Ancillary and initial condition data are sourced from TIDS, no local files are used

== Output Data

```

```

== Performance

|# NCPUs|# E-W|# N-S|# Walltime per Model Month|# SU per Model Month|# Memory|# Notes|
| --- | --- | --- | --- | --- | --- | --- |
| 128     | 16    | 8     | 1:00:00                    | 128                  |          | Default configuration |

]}
