![storage.png](/Admin Guides/Accessdev Mountpoints/storage.png)


## Local Drives
### Root:
```
/dev/vda on / type ext3 (rw)
```

### Temporary VM storage:
```
/dev/vdb on /scratch type ext3 (rw)
```

## NFS Mounts
### Home directories (includes /home/trac, /home/access-svn)
```
os-home.nci.org.au:/data/exports/accessdev.nci.org.au/home on /home type nfs (rw)
```

### Projects mount (includes /projects/access [should be on /scratch?])
```
nfs.nci.org.au:/cxfs/projects/access.dev on /projects/access.dev type nfs (rw,addr=192.43.239.225)
```
Nothing here is critical as far as I know

### ???
```
os-home.nci.org.au:/data/exports/accessdev.nci.org.au/cron on /var/spool/cron type nfs (rw)
```
Why is this a NFS mount?

```
none on /proc/sys/fs/binfmt_misc type binfmt_misc (rw)
sunrpc on /var/lib/nfs/rpc_pipefs type rpc_pipefs (rw)
```# Attachments

- [storage.png](https://accessdev.nci.org.au/trac/attachment/Admin Guides/Accessdev Mountpoints/storage.png)
