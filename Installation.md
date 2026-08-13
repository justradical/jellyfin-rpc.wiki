## Installer

#### Prerequisites
- [Python](https://www.python.org/downloads/)
- [VCRedist](https://aka.ms/vs/17/release/vc_redist.x64.exe) (Windows only)

Download the <a href="https://raw.githubusercontent.com/Radiicall/jellyfin-rpc/main/scripts/installer.py" download>cross-platform installer</a> (ctrl+s on the page that opens).

You might have to open a PowerShell window and execute it manually with python like this

`$ python3 installer.py`

The installer goes through all of the config options and installs the binary, it works on Windows, macOS and Linux.

## Crates.io

#### Prerequisites
- [rustup](https://rustup.rs)

Run this command from a terminal:

`$ cargo install jellyfin-rpc-cli`

## Arch User Repository

Packages are maintained by [@Maxr1998](https://github.com/Maxr1998) and [@0xGingi](https://github.com/0xGingi)

### Stable

[![stable](https://img.shields.io/aur/version/jellyfin-rpc)](https://aur.archlinux.org/packages/jellyfin-rpc)

### Stable compiled

[![stable-bin](https://img.shields.io/aur/version/jellyfin-rpc-bin)](https://aur.archlinux.org/packages/jellyfin-rpc-bin)

### git

[![git](https://img.shields.io/aur/version/jellyfin-rpc-git)](https://aur.archlinux.org/packages/jellyfin-rpc-git)

## Fedora

Terra maintains a version of jellyfin-rpc, follow the instructions at https://terrapkg.com/ and then run the command below to install it!

```
sudo dnf install jellyfin-rpc-cli
```
## From source

### Prerequisites
- [Rust](https://rustup.rs/)

### Instructions

#### Clone the repo and enter the new directory:

`$ git clone https://github.com/Radiicall/jellyfin-rpc && cd jellyfin-rpc`

#### Build the project:

`$ cargo build --release`
###### Note: `--release` can be omitted if you don't want an optimized binary

#### Install

`$ cargo install --path .`


