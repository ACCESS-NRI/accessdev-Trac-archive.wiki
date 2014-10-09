For those people interested in trying out Cylc, I've updated the installation on Vayu to track Hillary Oliver's git repository. To use it run on Vayu
```
$ module use ~access/rose/modules
$ module load cylc/git
```

This is a development version so may be subject to changes in functionality without notice, the recommended stable version is cylc/4.2.2. I'd suggest subscribing to the Cylc mailing list if you want to keep track of changes, you can find it at https://groups.google.com/group/cylc-dev/about?pli=1 . For the moment I'll be manually updating the repository every now and then, if anyone needs to do this themselves all you need to do is log on as the access user to vayu and run
```
$ cd ~access/rose/cylc/git
$ git pull
```

Cheers, Scott
