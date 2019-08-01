## Problems encountered when Ops_ExtractAndProcess reads observational data from obstore files

Here's a list of things to keep in mind when running Ops_ExtractAndProcess to read obstore files:

   * It's safer to let OPS to determine various parameters - e.g. batch numbers, buffer sizes, etc. - rather than setting them in `extractcontrolnl` namelist. This means in OPS app config file remove entire `extractcontrolnl` namelist as well as the file that normally holds the namelist

   * In order to not to use `extractcontrolnl` namelist at all not only do you need to remove the namelist and the file that contains it from app config file but you will also need to delete the file "<obstype>.nl" from Rose working directory,

```
<top-level Cylc directory on remotehost>/work/<cycletime>/glu_ops_process_background_<obstype>/ops_extract_control
```

   * Estimate the amount of memory required to read observations and allocate space within OPS program. Then use PBS resource request just enough to finish processing. This is based on my hunch that the reason for the failure stems from the fact that there might be not enough observations in some PE's and so OPS is allocating memory to certain variables during CX creation, which may be empty (Again this is only my hunch).

### Resources

* Susan opened an [OPS ticket](https://code.metoffice.gov.uk/trac/ops/ticket/904) where a related issue is discussed
