# BTRFS

- https://btrfs.readthedocs.io/en/latest/Compression.html
- https://btrfs.readthedocs.io/en/latest/Swapfile.html
- https://btrfs.readthedocs.io/en/latest/Subvolumes.html

Current issues:
- Grub does not support writing to BTRFS (grubenv file)
- Ubuntu 24.04 grub config does not support hidden menu
  - https://bugs.launchpad.net/ubuntu/+source/grub2/+bug/1968149
- mount options per subvol currently not supported
  - https://btrfs.readthedocs.io/en/latest/ch-mount-options.html#btrfs-specific-mount-options