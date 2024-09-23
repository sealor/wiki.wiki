# Run Firefox from flake

`flake.nix`:
```nix
{
  description = "A very basic flake for Firefox";

  outputs = { self, nixpkgs }: {
    packages.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.firefox;
  };
}
```
Optional: Pin version in Nix Registry  
`nix registry add nixpkgs github:NixOS/nixpkgs/f71664839f0c4519e8b868a0009e91b73ba4bedf`

`nix run ./`