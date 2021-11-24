## Modify existing lvm storage

This step removes the 'local-lvm' partition originally created by the ProxMox install and expands the 'local' partition to fill the free space.

At the command line.

__Disable the data lvm__
```
lvchange -an /dev/pve/data
```
This step may fail as the last step in the previous section may disable the data lvm for you. If so skip to the next step.

__Remove the data lvm__
```
lvremove /dev/pve/data
```
__Extend the root lvm__
```
lvextend -l +100%FREE /dev/pve/root
```
__Resize the root file system__
```
resize2fs /dev/pve/root
```

