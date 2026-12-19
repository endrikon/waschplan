# Building for macOS

## Download a native build from GitHub Actions

The [Build macOS app workflow](../.github/workflows/build-macos.yml) builds a native
Tauri DMG for Apple Silicon Macs (M1 or newer, including the M3 MacBook Air) on a
GitHub-hosted Mac. You do not need Nix, Node.js, or Rust installed on your Mac to
use this build. The workflow runs one Apple Silicon build per run.

After the workflow is pushed to `master`:

1. Open the repository's **Actions** tab and select **Build macOS app**.
2. Click **Run workflow**, choose a branch, and start the run.
3. Open the completed run and download `waschplan-macos-apple-silicon`.
4. Unzip the artifact, open the `.dmg`, and drag Waschplangenerator to Applications.

The workflow also runs when app or workflow files change on `master`. Downloadable
artifacts are retained for 14 days. It uses the committed npm and Cargo lock files
and caches dependencies between runs.

The app is ad-hoc signed, without an Apple Developer certificate or notarization.
If macOS blocks it, try opening it once, then open **System Settings → Privacy &
Security** and select **Open Anyway** for this app. For distribution with a verified
developer identity, configure [Developer ID signing and notarization](https://v2.tauri.app/distribute/sign/macos/).

The workflow configuration can be validated locally, but compilation and DMG
packaging must be verified by a successful run on GitHub's macOS runners.

## Build locally with Nix

Run the following commands from the repository root on a Mac with Nix installed and
the `nix-command` and `flakes` experimental features enabled.

### Apple Silicon (M1 or newer)

```sh
nix build .#waschplan -L
open result/Applications/Waschplangenerator.app
```

The explicit package output is `.#packages.aarch64-darwin.waschplan`.
The nixpkgs Tauri hook builds an `.app` bundle and installs it under
`result/Applications`; it does not produce a DMG.

### Intel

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

### Building from Linux with a Mac builder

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
