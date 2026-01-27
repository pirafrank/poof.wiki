Smart score-based selector allows you to get the right binary for your platform. It features:

- **🏷️ SemVer Agnostic:** poof gracefully handles repositories that skip strict Semantic Versioning (e.g., `gokcehan/lf`).
- **📦 Smart Extraction:** Download archives containing multiple binaries? No problem. poof detects and handles complex assets with multiple executables inside (e.g., `sxyazi/yazi`)
- **💎 Multi-Tool Releases:** One release, multiple separate tools? poof correctly navigates repositories that distribute distinct CLI binaries as individual assets side-by-side (e.g., distinguishing `kubectx` from `kubens` in `ahmetb/kubectx`).
- **🎯 Release Stream Targeting:** Filter the noise. Use tag pattern matching to isolate specific release streams in mono-repos or repositories with mixed release types (e.g., `bitwarden/sdk-sm -t bws-v1.0.0`).
- **🧬 Musl/Static Fallback:** No standard glibc build? poof automatically adapts, identifying and accepting `musl` binaries when they are the only option available (e.g., `Byron/dua-cli`).