## v0.2.0 – 2026-12-04

### Features

- Added C++ for macOS targets built on Linux or Windows, linked against macOS's own libc++ as Xcode links it (#21)
- Added the Apple frameworks common crates link for macOS targets (CoreFoundation, Foundation, Security, SystemConfiguration, IOKit, OpenDirectory, CoreServices) and libobjc, so chrono, native-tls, reqwest, sysinfo and notify link from Linux or Windows (#22)
- Added CoreFoundation's, SystemConfiguration's and Security's headers from Apple's open source for macOS targets, so curl-sys, rdkafka-sys and git2 with HTTPS build from Linux or Windows (#23)

### Improvements

- `cargo solo fetch --target …` now also fetches the target's C++ library and works outside a project, so a Dockerfile can fetch cargo-solo's files in a layer of its own before copying the sources (#20)
- `x86_64-apple-darwin` now defaults to macOS 10.13, so C++ with aligned `new`, such as rocksdb and duckdb, builds (#23)
- A download cut short now resumes where it stopped, from a server that allows it (#23)

### Fixes

- Fixed `x86_64-pc-windows-gnu` links missing winpthreads, advapi32 or shell32, which boring-sys and lmdb-master-sys need (#19)

**Full Changelog**: https://github.com/vladkens/cargo-solo/compare/v0.1.0...v0.2.0

---

## v0.1.0 – 2026-11-18

### Features

- `cargo solo <command> --target …` runs any cargo command with each target's C compiler, linker and libc set up; without `--target`, those of cargo's `build.target`
- Linux x86_64 and aarch64 with glibc 2.28 or musl 1.2.5, and Windows x86_64 (mingw-w64), from macOS, Linux or Windows
- macOS arm64 and x86_64 from Linux or Windows, with Rust and C but no C++ or Apple frameworks
- C and C++ dependencies through `cc` and cmake, with bindgen and pkg-config set up per target
- Each target's libc and headers fetched on first use from Debian's packages (macOS's from Zig's source), pinned by SHA-256 and cached
- `RUSTFLAGS` and `CFLAGS` stay yours: cargo-solo's flags go through its own compiler and linker wrapper

**Full Changelog**: https://github.com/vladkens/cargo-solo/commits/v0.1.0
