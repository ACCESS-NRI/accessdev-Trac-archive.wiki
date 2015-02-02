# Trac Backup
[[TracGuideToc]]

Since Trac uses a database backend, some extra care is required to safely create a backup of a [project environment](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracEnvironment#). Luckily, [trac-admin](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracAdmin#) has a command to make backups easier: `hotcopy`.

  *Note: Trac uses the `hotcopy` nomenclature to match that of [Subversion](http://subversion.tigris.org/), to make it easier to remember when managing both Trac and Subversion servers.*

## Creating a Backup

To create a backup of a live [TracEnvironment](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracEnvironment), simply run:
```
  $ trac-admin /path/to/projenv hotcopy /path/to/backupdir
```

[trac-admin](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracAdmin#) will lock the database while copying.''

The resulting backup directory is safe to handle using standard file-based backup tools like `tar` or `dump`/`restore`.

### Restoring a Backup

Backups are simply a copied snapshot of the entire [project environment](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracEnvironment#) directory, including the SQLite database. 

To restore an environment from a backup, simply stop the process running Trac (i.e. the Web server or [tracd](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracStandalone#)), restore the directory structure from the backup and restart the service.

  *Note: Automatic backup of environments that don't use SQLite as database backend is not supported at this time. As a workaround, we recommend that you stop the server, copy the environment directory, and make a backup of the database using whatever mechanism is provided by the database system.*

----
See also: [TracAdmin](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracAdmin), [TracEnvironment](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracEnvironment), [TracGuide](https://github.com/ACCESS-NRI/accessdev-Trac-archive/wiki/TracGuide)
