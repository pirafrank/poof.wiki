After installing poof, it's necessary to add its `bin` directory to `$PATH`.

### Automatically

Via poof itself by running:

```sh
poof enable
```

Then reload your shell.

> [!NOTE]
> You can safely re-run `poof enable`. It will detect the existing line and do nothing if it’s already present.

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

