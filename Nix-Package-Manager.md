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

# Debug Package Build

source:
- <https://jade.fyi/blog/debugging-nix-package-building/>
- <https://sldr.se/posts/2024/12/overriding-for-fun-and-profit/>

1. Create package override
```
$ cat jujutsu.nix
{pkgs}:
with pkgs; (jujutsu.overrideAttrs (finalAttrs: prevAttrs: {
  version = "0.30.0";

  src = pkgs.fetchFromGitHub {
    owner = "jj-vcs";
    repo = "jj";
    rev = "v0.30.0";
    sha256 = "sha256-OW8kSDBBSZr0G3U27AAkZ3cH3TJmSARbg9Pc4qZ6tA0=";
  };

  cargoHash = "sha256-/zC2z0evYs8VKta0uClTtl4l3tbDRcsVedGF2jtfQGA=";
  cargoDeps = rustPlatform.fetchCargoVendor {
    inherit (finalAttrs) pname src version;
    hash = finalAttrs.cargoHash;
  };
}))
```

2. Try to build package and keep files
```
$ nix build -L --keep-failed --impure --expr 'with import <nixpkgs> {}; (callPackage ./jujutsu.nix {})'
jujutsu> Using versionCheckHook
jujutsu> Running phase: unpackPhase
jujutsu> unpacking source archive /nix/store/fv9s5531i2xm41dp2rspcsz0sbd4g00s-source
jujutsu> source root is source
jujutsu> Executing cargoSetupPostUnpackHook
jujutsu> Finished cargoSetupPostUnpackHook
jujutsu> Running phase: patchPhase
jujutsu> Executing cargoSetupPostPatchHook
jujutsu> Validating consistency between /tmp/nix-build-jujutsu-0.30.0.drv-0/source/Cargo.lock and /tmp/nix-build-jujutsu-0.30.0.drv-0/jujutsu-0.30.0-vendor/Cargo.lock
jujutsu> Finished cargoSetupPostPatchHook
...
jujutsu> Running phase: checkPhase
jujutsu> Executing cargoNextestHook
jujutsu> cargoNextestHook flags: --target x86_64-unknown-linux-gnu --offline -j 12 --cargo-profile release -p jj-lib -p jj-cli --
...
jujutsu> ------------[0m [ 00:00:22]   763/2171: 0 running, 762 passed, 1 failed, 1 skipped                                                                                 
jujutsu>      Summary [  22.182s] 763/2171 tests run: 762 passed, 1 failed, 1 skipped
jujutsu>         FAIL [   0.033s] jj-cli::runner test_global_opts::test_default_config
jujutsu> warning: 1408/2171 tests were not run due to test failure (run with --no-fail-fast to run all tests, or run with --max-fail)
jujutsu> error: test run failed/2171: 0 running, 762 passed, 1 failed, 1 skipped                                                                                 
note: keeping build directory '/tmp/nix-build-jujutsu-0.30.0.drv-0'
error: builder for '/nix/store/i1xy6qsf98g9kl2gcv4m61h57xi83kmv-jujutsu-0.30.0.drv' failed with exit code 100
```

3. Debug with development shell
```
$ nix develop --impure --expr 'with import <nixpkgs> {}; (callPackage ./jujutsu.nix {})'
$ cd /tmp/nix-build-jujutsu-0.30.0.drv-0/source/
$ cargoNextestHook
```

# Check availability of package in binary cache

```
$ nix path-info --closure-size --eval-store auto --store https://cache.nixos.org 'github:nixos/nixpkgs/76eec3925eb9bbe193934987d3285473dbcfad50#rustup'
don't know how to build these paths:
  /nix/store/dnij1lxz3fq0qnlygxfqk8gzjs8md1zr-rustup-1.28.2.drv
/nix/store/w3hyqp287l6j790wn81x8chj5bcb69wb-rustup-1.28.2	   79720712
```