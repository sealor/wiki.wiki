# Links

- https://wiki.ubuntuusers.de/Logical_Volume_Manager
- https://wiki.archlinux.org/title/LVM

# Status Commands

- list Physical Volumes and free segements: `pvs -v --segments`
- list Physical Volumes: `pvs -v`, `pvdisplay`
- list Volume Groups: `vgs -v`, `vgdisplay`
- list Logical Volumes: `lvs -v`, `lvdisplay`

# Move Physical Extends

Move 3 Physical Extends from offset 0 to free space at offset 7680:
```
pvmove --alloc anywhere /dev/mapper/nvme0n1p8_crypt:0+3 /dev/mapper/nvme0n1p8_crypt:7680
```

# Extend Logical Volume and file system

Extend Logical Volume to free space and increase file system size:
```
lvextend --resizefs -l +100%FREE /dev/vgname/lvname
```