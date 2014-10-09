## Rose/Cylc environment

ACCESS-G is a Global NWP model that runs under the Rose/Cylc framework on NCI machines accessdev and Raijin. Users

must have an account with NCI and belong to the access group to be able use Rose for running ACCESS or the UM on Accessdev. 

If you are a new user of Rose and Cylc the following wiki pages have information about setting up ssh keys and and how to use Rose.

[ssh Guide for accessdev](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/sshUserGuide#)

[Guide to Rose on AccessDev](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/access/RunningRoseAcessdev#)


## Running ACCESS-G

Specifally to run ACCESS-G, on accessdev type;

  `rosie checkout au-aa087`

This will checkout the suite on accessdev into your local directory $HOME/roses/au-aa087. Modify the file ~/roses/au-aa087/rose-suite.conf to set email address and NCI project.

To run the suite, type

  `rose suite-run -C ~/roses/au-aa087` 

or within $HOME/roses/au-aa087

 `rose suite-run `

## Specify Running Dates

The `initial cycle time` and `final cycle time` are specified in `accessdev::$HOME/roses/au-aa087/rose-suite.conf`.

The default value of `initial cycle time` is set to 2014030500 and the `final cylce time` is set to 2014030600 

because the test case only has data for 201403 and 201405 under /projects/access/AccessModelExperimentLibrary/access_g_vn8.2_25km/data/. 

Please update those two variables for different test cases. `initial cycle time` and `final cycle time` do not need to be same but 

`final cycle time` should not be earlier than `initial cycle time`.


# Attachments

- [aa087_graph.png](https://accessdev.nci.org.au/trac/attachment/access/access_g_vn8.2_25km_run/aa087_graph.png)
