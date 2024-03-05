# Guides

- [Garbage Collector and GC roots](https://nixos.org/guides/nix-pills/garbage-collector.html)
- [NixOS & Nix Flakes - A Guide for Beginners](https://thiscute.world/en/posts/nixos-and-flake-basics)

# Rebuild

with other channel:

`nixos-rebuild build -I nixpkgs=channel:nixos-unstable`

# Build Debugging

`nix derivation show /nix/store/hvyl9q9k1p00amynj4xnw941yzanap3i-linux-6.1.63-stable_20231123.drv`

# Build minimal NixOS system configuration on non-NixOS system

`nix-build "<nixpkgs/nixos>" -A config.system.build.toplevel -I nixos-config=$PWD/configuration.nix`

**configuration.nix**
```nix
{ config, lib, pkgs, options, ... }:

{
  boot.loader.grub.enable = false;

  fileSystems."/" = {
    device = "/dev/disk/by-label/mock";
    fsType = "ext4";
  };

  system.stateVersion = "23.11";
}
```