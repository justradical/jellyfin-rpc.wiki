## AUR

Packages are maintained by [@Maxr1998](https://github.com/Maxr1998) and [@0xGingi](https://github.com/0xGingi)

### Stable

[![stable](https://img.shields.io/aur/version/jellyfin-rpc)](https://aur.archlinux.org/packages/jellyfin-rpc)

### Stable compiled

[![stable-bin](https://img.shields.io/aur/version/jellyfin-rpc-bin)](https://aur.archlinux.org/packages/jellyfin-rpc-bin)

### git

[![git](https://img.shields.io/aur/version/jellyfin-rpc-git)](https://aur.archlinux.org/packages/jellyfin-rpc-git)

## Installer

Using the <a href="https://raw.githubusercontent.com/Radiicall/jellyfin-rpc/main/scripts/installer.py" download>cross-platform installer</a>.

The installer goes through all of the config options and installs the binary, it works on Windows, macOS and Linux. The only dependency of the installer is Python.

## From source

### Prerequisites
- [Rust](https://rustup.rs/)

### Instructions

#### Clone the repo and enter the new directory:

`$ git clone https://github.com/Radiicall/jellyfin-rpc && cd jellyfin-rpc`

#### Build the project:

`$ cargo build --release`
###### Note: `--release` can be omitted if you don't want an optimized binary

#### Install:

`$ cargo install --path .`


