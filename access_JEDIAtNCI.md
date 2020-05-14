= JEDI at NCI

By early 2020 it was becoming clear that UKMO was going to move to JEDI for their Next-Generation DA project.

????

== Software stack for running JEDI applications

JEDI applications depend on a large number of software packages. The group of packages needed to run various JEDI applications is referred to as jedi-stack. The scripts used to build the packages are host in one of the JCSDA github repositories, 

Jin LEE and Wenming LU did the initial build and installation of jedi-stack on Gadi. Building of the sotware packages is documented in a site-spefic document (????). The installation step is documented in jedi-stack github issue [#93](https://github.com/JCSDA/jedi-stack/issues/93). Some of the the decisions made at the time of the initial build/installation were provisional and there is an ample room for improvement. We list below some of these decisions which are not documented in the github issue.

* The tcl modulefiles do not have tag names. This is ????
* 

== Running JEDI subsystems

First obtain a github account. However, this will not allow you to access all the private repositories.

JEDI Academy temporary account.

Set up  your environment by starting jedi-stack,

```
unset PYTHONPATH
OPT
module use
module loads
```

You might like to put the commands above in your start-up script. Note that jedi-stack has its own set of Python packages (exclusively Python3).

Try building and running `ufo-bundle` (In JEDI a group of packages is referred to as a bundle)
