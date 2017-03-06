# Shared suite control

Note that this description only applies to cylc 7 and later versions. Nothing here has been tested with earlier versions.

The cylc documentation describes how the server authenticates connections in 
http://cylc.github.io/cylc/html/multi/cug-htmlse13.html#13.6

The suite itself can define several levels of access,

  *  identity - only suite and owner names revealed
  *  description - identity plus suite title and description
  *  state-totals - identity, description, and task state totals
  *  full-read - full read-only access for monitor and GUI
  *  shutdown - full read access plus shutdown, but no other control.

with the default being state-totals. This means that anyone can run cylc scan and see information about your suite like

```
% cylc scan -o mrd599 -f

u-aj458-gregorian mrd599@localhost:43076
   Title:
      (no title)
   Description:
      (no description)
   Task state totals:
      held:5 succeeded:2
      19880901T0000Z held:4 succeeded:2
      19881001T0000Z held:1
```

This facility doesn't give any means to distinguish between users.

Every suite has a passphrase in `$HOME/cylc-run/SUITE/.service`, normally only readable by the suite owner. Possession of this passphrase gives **full** read and control access to the suite. However file access control lists can be used to allow this for only selected users.

E.g., if I want the user accesstester to have full control over my suite au-aa398, I start the suite (or just install in with ```rose suite-run -i]), then give read access to the passphrase with
[{
% setfacl -m u:accesstester:r ~/cylc-run/au-aa398/.service/passphrase 
```

Then accesstester creates a directory and copies the passphrase
```
% mkdir -p /home/548/accesstester/.cylc/auth/mrd599\@accessdev.nci.org.au/au-aa398
% cp ~mrd599/cylc-run/au-aa398/.service/passphrase /home/548/accesstester/.cylc/auth/mrd599\@accessdev.nci.org.au/au-aa398
```

Interacting with the suite also requires knowing the port number which can be obtained from the cylc scan command,  e.g.
```
% cylc scan -o mrd599 -n au-aa398
au-aa398 mrd599@localhost:43051
```

Then accesstester can run all the usual cylc commands on this suite by specifying user and port, e.g.
```
cylc monitor --user=mrd599 --port=43051 au-aa398
gcylc --user=mrd599 --port=43051 au-aa398
cylc stop --user=mrd599 --port=43051 au-aa398
```

This just gives control access to the cylc server. Jobs are still submitted to raijin by the original owner, log files still go to the original directory etc.

If the suite is stopped, the port is closed and only the original owner can restart it.

Note that the passphrase changes when the suite is reprocessed by rose (or reregistered by cylc). Stopping and restarting the suite doesn't change it.

# Even more control
For some long running suites it may be necessary to allow several users to be able to stop the suite, modify the configuration and restart.

This is possible by changing the cylc root-dir to be a shared directory. E.g. in suite au-aa585, rose.conf specifies
```
root-dir=localhost=/home/599/mrd599/cylc-run-share
            =raijin*=/home/599/mrd599/cylc-run-share
```

Before running anything, create these directories on accessdev and raijin and set the FACLs
```
setfacl -d -m u:accesstester:rwx ~/cylc-run-share
setfacl -m u:accesstester:rwx ~/cylc-run-share
```

For the owner the suite runs as normal, except that the suite directory in cylc-run is a link to the shared one
```
% ls -ld ~/cylc-run/au-aa585
lrwxrwxrwx 1 mrd599 p66 49 Mar  3 15:35 /home/599/mrd599/cylc-run/au-aa585 -> /home/599/mrd599/cylc-run-share/cylc-run/au-aa585
```

accesstester creates a similar link
```
$ cd ~/cylc-run/
$ ln -s /home/599/mrd599/cylc-run-share/cylc-run/au-aa585 .
```

However since the passphrase is created with only read permission for the owner, this overrides the FACLs.
Therefore the owner still has to do 
```
% setfacl -m u:accesstester:rwx ~/cylc-run/au-aa585/.service/*
```
Note now **rwx**, not just **r** and for all files (only actually need rw but using this messes up higher level directory permissions). This needs to be done after the suite starts so that the db is created.

If the suite needs to be modified, accesstester can copy the passphrase and stop the suite as in the first section.
Then check out the suite and change it.


