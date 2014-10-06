# UM Shared Repository

 * Shared Repository Brief

https://code-test.metoffice.gov.uk/trac/um_ext

## Accessing the repository

 * Read vs write restrictions
 * FCM alias

## Setting up your account

 * Password restrictions
 * Access from Raijin

## Editing code

 * Check out repository
```
fcm checkout fcm:shared/UM/trunk UM
cd UM
```

 * Create and switch to branch
```
svn cp     ^/UM/trunk ^/UM/branches/dev/$USER/mybranch
svn switch ^/UM/branches/dev/$USER/mybranch
```

## Admin notes

 * Puppet repository & admin
