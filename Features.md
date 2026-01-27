## Main Features

- **🚀 Easy to use**: Sensible commands that are easy to remember and type. Just run `poof help` to know more
- **👤 User-space**: Designed to work in user-space and be portable. No root access needed to manage your tools
- **🧠 Smart asset selection**: Automatically detects your OS, architecture, and libc (glibc vs musl) to download the right binary for your configuration. Supports multi-tool releases, multi-binary assets, mono-repos, and repositories not following Semantic Versioning
- **📦 Archive format support**: Handles 10+ formats including ZIP, TAR, 7z, and all their compressed variants with magic number validation
- **🔄 Version management**: Install multiple versions of the same tool side-by-side and switch between them instantly with `poof use`
- **🧹 Clean management**: XDG-compliant directory structure with separate cache, data, and bin directories
- **🔍 Helpful error handling**: Fuzzy matching for repository names catches typos, conflict detection warns about existing binaries, and error messages always provide context

## Platform Support

- **🌍 Cross-platform**: Works on Linux and macOS (FreeBSD support is planned)
- **🏗️ Wide architecture support**: 8 architectures on Linux, and both Intel and Apple Silicon on macOS
- **🐚 Shell integration**: Native support for 7 shells (bash, zsh, fish, elvish, nushell, powershell, xonsh) with auto-completions and one-command PATH setup

## Core Philosophy

- **🛠️ Zero-config**: Use it straight away, no yaml, no TOML or other boring configuration
- **📦 Zero-install**: One self-contained binary you just put in `PATH` and `rm` to uninstall
- **🔗 Zero-dependencies**: It runs standalone, no additional software needed

## Smart Asset Selection

Smart score-based selector allows you to get the right binary for your platform. It features:

- **🏷️ SemVer Agnostic:** poof gracefully handles repositories that skip strict Semantic Versioning (e.g., `gokcehan/lf`).
- **📦 Smart Extraction:** Download archives containing multiple binaries? No problem. poof detects and handles complex assets with multiple executables inside (e.g., `sxyazi/yazi`)
- **💎 Multi-Tool Releases:** One release, multiple separate tools? poof correctly navigates repositories that distribute distinct CLI binaries as individual assets side-by-side (e.g., distinguishing `kubectx` from `kubens` in `ahmetb/kubectx`).
- **🎯 Release Stream Targeting:** Filter the noise. Use tag pattern matching to isolate specific release streams in mono-repos or repositories with mixed release types (e.g., `bitwarden/sdk-sm -t bws-v1.0.0`).
- **🧬 Musl/Static Fallback:** No standard glibc build? poof automatically adapts, identifying and accepting `musl` binaries when they are the only option available (e.g., `Byron/dua-cli`).
