## Your first software install

If you already have `poof` available in your shell, try installing something.

For example:

```sh
poof install pirafrank/vault-conductor
```

## Usage

To know more, run:

```sh
poof help
```

which shows the full help below.

```txt
poof - magic manager of pre-built software

Usage: poof [OPTIONS] <COMMAND>

Commands:
  download  Only download binary for the platform in current directory. No install
  install   Download binary for the platform and install it
  list      List installed binaries and their versions
  use       Make an installed version the one to be used by default
  update    Update installed binaries to their latest versions
  enable    Persistently add poof's bin directory to your shell PATH
  check     Check if poof's bin directory is in the PATH
  clean     Empty cache directory
  info      Show install and environment information
  version   Show version information
  help      Print this message or the help of the given subcommand(s)

Options:
  -v, --verbose...  Increase logging verbosity
  -q, --quiet...    Decrease logging verbosity
  -h, --help        Print help
  -V, --version     Print version

For more information, visit: https://github.com/pirafrank/poof

If you encounter any issues, please report them at:
https://github.com/pirafrank/poof/issues
```
