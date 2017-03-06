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

E.g., if I want the user accesstester to have full control over my suite au-aa398, I start the suite (or just install in with `rose suite-run -i`), then give read access to the passphrase with
```div style="color:darkblue;"
```
% setfacl -m u:accesstester:r ~/cylc-run/au-aa398/.service/passphrase 

```
```

Then accesstester creates a directory and copies the passphrase
```div style="color:darkred;"
```
% mkdir -p /home/548/accesstester/.cylc/auth/mrd599\@accessdev.nci.org.au/au-aa398
% cp ~mrd599/cylc-run/au-aa398/.service/passphrase /home/548/accesstester/.cylc/auth/mrd599\@accessdev.nci.org.au/au-aa398

```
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

This is possible by making the suite's work and share directories shared. E.g. in suite au-aa585, rose.conf sets these as fixed directories rather than the default `/short/$USER/$PROJECT`
```
root-dir{share}=raijin*=/short/p66/mrd599
root-dir{share/cycle}=raijin*=/short/p66/mrd599
root-dir{work}=raijin*=/short/p66/mrd599
```

Before running anything, create these directories raijin and set the FACLs
```
mkdir -p /short/p66/mrd599/cylc-run/au-aa585
chmod g+s /short/p66/mrd599/cylc-run/au-aa585
setfacl -m u:accesstester:rwx -m d:accesstester:rwx /short/p66/mrd599/cylc-run/au-aa585
setfacl -m u:mrd599:rwx -m d:mrd599:rwx /short/p66/mrd599/cylc-run/au-aa585
```
Note that it's also necessary to set permissions for the owner in order for them to be able to run again after the alternate user.


For the owner the suite runs as normal. After the suite has started to run
```
accessdev% setfacl -m u:accesstester:r ~/cylc-run/au-aa398/.service/*
```

Note that this is different to the command in the first section because the alternate user now needs access to both the passphrase and db (which is only created at runtime).

If the suite needs to be modified, accesstester can copy the passphrase and stop the suite as in the first section.
Then check out the suite and change it as required. After installing the suite and before running, copy the private db file so that the new run knows the current state.

```
rose suite-run -i
cp ~mrd599/cylc-run/au-aa585/.service/db ~/cylc-run/au-aa585/.service
cylc restart au-aa585 (or other command)
```

If you simply try rose suite-run --restart ???

After the suite starts again, 
```
accessdev% setfacl -m u:accesstester:r ~/cylc-run/au-aa398/.service/*
```
so that the original owner can also take control back.

Copying the DB is only necessary if one wants to be able to do a exact restart from within the middle of a cycle. Can do a warm start from a specific date without this.

It seems that this would be sufficient but the interaction between the ACLs and umask is complicated. Any directories created by the alternate user seem to get different permissions and are not readable by the original user. Even more strangely this is different depending on whether the directories are created from a batch job or the command line.




