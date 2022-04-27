[[PageOutline]]

== Suite Porting Guide

[Rose & Cylc Workflow Design Guidelines](https://cylc.github.io/cylc-doc/latest/html/workflow-design-guide/index.html)

To run on Gadi, suites should contain either a file `sites/nci-gadi.rc` or directory `sites/nci-gadi` that contain Cylc settings appropriate for Gadi. Settings in this file will overwrite those in the main `suite.rc` file, which will normally have at the end of the file `{% include "sites/"~SITE~".rc" %}` or similar to include the site information.

=== HPC Resources

This macro sets the memory and jobfs allocations for a job appropriate for the number of cpus and queue type, and also checks that the cpu request will fit on the queue

```
{# Processors per node per queue type #}
{% set ppn = {
    'normalbw': 28,
    'expressbw': 28,
    'normalsl': 32,
    'hugemembw': 28,
} %}
{# Memory per node per queue type #}
{% set mpn = {
    'normal': 190,
    'express': 190,
    'hugemem': 1470,
    'megamem': 2990,
    'normalbw': 256,
    'expressbw': 256,
    'normalsl': 192,
    'hugemembw': 1020,
    'megamembw': 3000,
} %}

{% macro queue_resources(ncpus, queue='normal') %}
    {% set node_size = ppn[queue] | default(48) %}
    [ assert(ncpus < node_size or ncpus % node_size == 0, 
       "Requested cpu count "~ncpus~" is not a multiple of node size "~node_size) ]

    {% set nodes = ncpus / (node_size | float) %}
    {% set mem = ((mpn[queue] | default(190)) * nodes) | round | int %}
    {% set jobfs = (350 * nodes) | round | int %}

    [[[ directives ]]]
        -q = [queue]
        -l ncpus = [ncpus]
        -l mem = [mem]gb
        -l jobfs = [jobfs]gb
{% endmacro %}
```

Use the macro like
```
[runtime]
    [[HOST_HPC]]
        [[[resources]]]
            [queue_resources(ncpus=16, queue='normal')]
```

=== Storage Flags

```
[runtime]
    [[HOST_HPC]]
        [[[directives]]]
            -l storage = [ (["gdata/access"] + [NCI_STORAGE]) | join("+") ]
```

=== Modules

Environment modules should be set in the task's `init-script`. For model builds consider using the [meta-modules](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/ngm#meta-modules) in `/g/data/access/ngm/modules`, these will load all the required modules to build that specific model and version.

It's good practice to do a `module purge` before loading any modules, to disable anything added by the user's `~/.bashrc`.

```
    [[HOST_HPC]]
        init-script = """
        module purge
        module use /g/data/access/ngm/modules
        module load build-nemo/4.0.4
        ulimit -s unlimited
        """
```

=== Python Environments

=== opt Files
