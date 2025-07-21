## How to contribute

A full guide about how to contribute to the project is available [here](https://github.com/pirafrank/poof/blob/main/CONTRIBUTING.md), where you can also read about code [styleguides](https://github.com/pirafrank/poof/blob/main/CONTRIBUTING.md#styleguides), and [issue and PR labels](https://github.com/pirafrank/poof/blob/main/CONTRIBUTING.md#issue-and-pull-request-labels).

Please use:

- git conventional commits with prefixes, as listed in [git cliff configuration](http://github.com/pirafrank/poof/blob/main/cliff.toml#L68) for the project;
- [no merge commits](https://github.com/facet-rs/facet/discussions/581).

## Target branch

`main` is the go to branch to target PRs.

You may enable git hooks with `just install-hooks` to automatically run checks before pushing code. Thank you.

## Project goals

- Fetch and put in `$PATH` pre-built binaries available on Internet
- Work without requiring buckets, repositories, or registries
- Work out-of-the-box with no setup or configuration needed
- Be designed to in user-space
- Be as cross-platform as possible
- Be easy to use, with sensible and ergonomic commands and options
- Have no external dependencies

## Non-goals

- Build software from source code
- Manage software that doesn't provide pre-built binaries
- Act as a general package manager
- Manage software installed by other tools or package managers
  - Replace or modify binaries installed by other package managers
  - Manage dependencies required by the software
  - Handle language-specific package managers (pip, npm, cargo, etc.)
  - Interface with system package managers (apt, yum, brew, etc.)