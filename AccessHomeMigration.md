= ACCESS home (~access) migration

The ACCESS home directory ~access was migrated from Gadi's non-persistent /scratch filesystem to the persistent /g/data filesystem on 2020-12-14.

The new location of ~access is /g/data/access/projects/access. Any references to ~access will work normally, references to the old location /projects/access will need to be updated.

== Generic fixes

You can check what needs to be changed in a configuration directory with the command
```
grep 'projects/access' . -r --exclude-dir .svn
```

In some versions the length of variables within the model are too small for the full path. A workaround is to use a symbolic link to the working directory
```
ln -s ~access/umdir umdir
export UMDIR=umdir
```

If you get an error
```
error while loading shared libraries: libgrib_api_f90.so.0: cannot open shared object file: No such file or directory
```
make sure your model run loads the module grib-api/1.13.1

== Changes to specific models

See below for changes needed to specific models

=== Rose/Cylc UM 10+

TODO

=== Rose/Cylc ACCESS-CM 2

TODO

=== Payu ACCESS-ESM 1.5

TODO

=== Shell Script ACCESS-CM 1.x

TODO

=== UMUI UM 7.3

Add the hand edit '~access/gadi/handedits/accesshomemigration' to the bottom of the hand edit list in the UMUI (under Input/Output Control and Resources -> User hand edit files)

 


== Modules in ~access/apps
|# Module| Version | OWNER | Status |
| --- | --- | --- | --- |
| ants | 0.10.0 | Wenming | |
| ants | 0.13.0 | Wenming | |
| ants | 0.14.0 | Wenming | |
 




















