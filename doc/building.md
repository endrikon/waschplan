# Building for macOS

Run these commands from the repository root on a Mac with Nix installed and
the `nix-command` and `flakes` experimental features enabled.

## Apple Silicon (M1 or newer)

```sh
nix build .#waschplan -L
open result/Applications/Waschplangenerator.app
```

The explicit package output is `.#packages.aarch64-darwin.waschplan`.
The nixpkgs Tauri hook builds an `.app` bundle and installs it under
`result/Applications`; it does not produce a DMG.

## Intel

The updated unstable nixpkgs input no longer supports `x86_64-darwin`.
Use the last supported branch as a temporary override:

```sh
nix build .#packages.x86_64-darwin.waschplan -L \
  --override-input nixpkgs github:NixOS/nixpkgs/nixpkgs-26.05-darwin \
  --no-write-lock-file
open result/Applications/Waschplangenerator.app
```

This override leaves `flake.lock` unchanged, but follows the branch at build time.
For reproducible Intel builds, pin a specific revision instead. The 26.05 branch
receives security fixes only until the end of 2026.

## Building from Linux with a Mac builder

Selecting a Darwin output does not enable cross-compilation on Linux. Use a Mac
with Nix installed and SSH access configured for the local Nix daemon. For an
Apple Silicon builder, replace `user@mac` below with its SSH address:

```sh
nix build .#packages.aarch64-darwin.waschplan -L \
  --builders 'ssh://user@mac aarch64-darwin' \
  --option builders-use-substitutes true
```

The output is copied back to the Linux machine. Open it on a Mac; it cannot run
on Linux. See the [Nix remote builds manual](https://nix.dev/manual/nix/2.31/advanced-topics/distributed-builds.html)
for SSH and daemon configuration.

## Development and validation

On a supported host, `nix develop` provides the development tools. Linux GTK and
WebKit dependencies and their environment variables are enabled only on Linux.

`nix flake check --no-build` checks the current system's outputs without compiling
the application. Checking all systems with the default input fails for Intel
macOS because upstream removed that platform. Evaluation alone does not verify
dependency hashes, compilation, or runtime behavior on macOS.
