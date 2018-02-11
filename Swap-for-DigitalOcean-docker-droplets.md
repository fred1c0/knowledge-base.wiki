Docker droplets at DigitalOcean are coming without a swap file by default.

Adding a swap file:

```
$ fallocate -l 1G /swapfile
$ chmod 600 /swapfile
$ mkswap /swapfile
$ swapon /swapfile
$ sysctl vm.swappiness=10
$ echo vm.swappiness=10 >> /etc/sysctl.conf
$ sysctl vm.vfs_cache_pressure=50
$ echo vm.vfs_cache_pressure=50 >> /etc/sysctl.conf
```

Verify swap:

```
$ free -m
```