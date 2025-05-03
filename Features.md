## Overview

This document outlines both implemented and planned features for *poof*. This file also serves as roadmap. It is organized by feature categories, commands, supported platforms, and compatible archive types.

Items are listed in no particular order. The list is not final and may change over time.

Got a feature request? Open an [issue](https://github.com/pirafrank/poof/labels/feature%20request).

## Concepts

- **slug**: a `USER/REPO` string
- **binary**: a slug with a specific version
- **asset**: a slug with all of its relative versions

## Features

- [x] Install GitHub releases. Support for GitHub releases API (version 2022-11-28)
- [x] Automatic understanding of the correct binary for the platform *poof* is running on
- [x] Select `latest` version for download if no version is specified
- [x] Download and install of user-defined version of the binary
- [x] Download and extract it to cache dir, install to data dir, and symlink to bin directory
- [x] Use tag_name from serde parsed API output as subdir for all installs, including *latest*
- [x] Cleanup 'v' version prefix
- [x] Support archives that contain a directory with the same name as the archive inside
- [ ] Easier install via shell script
- [x] Ship pre-built binaries
- [x] Install via `cargo install poof`
- [x] Install via `cargo binstall poof`
- [ ] `crossterm`-based terminal output
- [x] Hidden `debug` command to show environment info
- [x] Shell integration (via `enable` command)
- [ ] Support providers other than github
  - [ ] GitLab.com
  - [ ] Codeberg
- [x] Multi-thread path traversal in `list` command
- [ ] Multi-thread updates with `update --all` command

## Commands

- [x] `help`, show help information about poof
- [x] `enable`, add poof's bin directory to `$PATH` in `~/.bashrc` or `~/.zshrc`
- [x] `download`, only download the binary for current platform to current directory
- [x] `install`, download the binary for current platform and install to poof's bin directory
- [x] `list`, list all installed binaries
- [x] `use`, make an installed version the one to be used by default
- [ ] `update USER/REPO`, update an installed binary to the latest version
- [ ] `update --all`, update all installed binaries to their latest versions
- [ ] `update --self`, use poof to update poof itself
- [ ] `remove USER/REPO`, remove symlink to a binary installed in poof's bin dir
- [ ] `purge USER/REPO`, remove **all** installed binaries for a given slug (username/reponame)
- [ ] `cleanup`, empty cache dir
- [x] `check`, check if poof's bin directory is in the `$PATH`
- [x] `version`, show version information about poof
- [x] `info`, show install and environment
- [ ] `run EXEC VERSION -- args...`, run a specific version of a command (useful when multiple versions are installed and you don't want to change the default one)
- [ ] `export`, export installed apps and their version in plain text (default), JSON (`--json`), or YAML (`--yaml`) format
- [ ] `import`, import installed apps and their version in plain text (default), JSON (`--json`), or YAML (`--yaml`) format
- [ ] `hold`, disable updates for an app
- [ ] `unhold`, re-enable updates for an app
- [x] Support for `--help` flag for all commands
- [x] Increasing logging verbosity to sysout via `-v...` flags
- [ ] Optional logs to file (with same level verbosity as above)
- [ ] Support shortened versions of commands (e.g. `poof i` for `poof install`)

## Development

- [ ] Tests, Tests, Tests!
- [x] CI pipeline
- [x] CI `cross` check pipeline
- [x] Release pipeline
- [x] Security audit pipeline
- [x] License check pipeline (checks deps license compatibility)

## Platform support

- [x] Linux x86_64
- [x] Linux aarch64
- [x] macOS x86_64
- [x] macOS aarch64
- [ ] FreeBSD x86_64
- [ ] Windows x86_64
- [ ] Windows aarch64
- [ ] Linux riscv64gc
- [ ] Linux i586
- [ ] Linux armv7 hard float

## Archive types

Supported archive types of pre-built software to download and install:

- [x] non compressed archives
- [x] support for `application/zip` archives
- [x] support for `application/gzip` archives
- [x] support for `application/x-gtar` archives
- [x] support for `application/x-xz` archives
- [x] support for `application/x-bzip2` archives
- [x] support for `application/x-tar` archives
- [x] support for `application/x-7z-compressed` archives
- [x] support for `application/x-tar` archives (experimental)
- [x] support for `application/x-7z-compressed` archives (experimental)
