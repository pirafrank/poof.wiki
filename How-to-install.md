## Stable

Multiple ways supported. Choose the one you prefer.

### Quick one-liner

Automatically downloads the right pre-built binary for your OS and architecture.

```sh
curl -fsSL https://raw.githubusercontent.com/pirafrank/poof/main/install.sh | sh
```

It will install `poof` in `${HOME}/.local/bin`.

### Pre-built binary

Download the binary from [latest release](https://github.com/pirafrank/poof/releases), and move it to some directory in your `$PATH`.

> [!NOTE]
> poof is a single binary with no additional dependencies. You can download and run it straight away.

### cargo binstall

If you have [binstall](https://github.com/cargo-bins/cargo-binstall), you can get the binary using `cargo` and skip compilation:

```sh
cargo binstall poof
```

### cargo

Build and install latest release on crates.io using `cargo`:

```sh
cargo install --locked poof
```

### From source

Build and install from tags in source code on GitHub:

```sh
cargo install --locked --git https://github.com/pirafrank/poof --tag VERSION
```

> [!IMPORTANT]
> Replace `VERSION` with the desired version to install. Not specifying a tag will install from `main` branch. Read section below for more info. 

## Edge

Build and install from source code on `main` branch on GitHub.

The `main` branch should be considered stable. Yet it may contain unreleased software with bugs or breaking changes not yet documented in [CHANGELOG.md](https://github.com/pirafrank/poof/blob/main/CHANGELOG.md). It should considered release-candidate quality software.

```sh
cargo install --locked --git https://github.com/pirafrank/poof
```

## Before first run

After installing poof, it's necessary to add its `bin` directory to `$PATH`.

### Automatically

via poof itself by running:

```sh
poof enable
```

It will append a line to your `~/.bashrc` or `~/.zshrc`.

You can safely re-run `poof enable`. It will detect the existing line and do nothing if it’s already present.

Then reload your shell.

### Or Manually

By pasting the following to your `~/.bashrc` or `~/.zshrc`:

on Linux:

```sh
export PATH="${HOME}/.local/share/poof/bin:${PATH}"
```

on macOS:

```sh
export PATH="${HOME}/Library/Application Support/poof/bin:${PATH}"
```

Then reload your shell.

> [!IMPORTANT]
> Be sure it is at the beginning of your `$PATH` so that it takes precedence over any other version of the same binary you may have installed other ways.

Done!

## Usage

Now try to install something, for example:

```sh
poof install pirafrank/vault-conductor
```

To know more, run:

```sh
poof help
```
