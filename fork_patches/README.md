This directory contains fork-specific files used to build and maintain
LoongArch64 support without directly modifying upstream repository files.

Current contents:

- `loongarch64-wrapper/codex-wrapper.js`
  Node.js launcher that checks the fork's compatible GitHub Releases once per
  day, verifies downloads, and atomically updates `~/opt/codex`.
- `loongarch64-wrapper/install.sh`
  Installs the launcher into `~/.local/bin`, makes it take precedence in PATH,
  and installs the latest LoongArch64 native bundle.
- `scripts/build_codex_cli_loongarch64.sh`
  Cross-builds the primary Codex release binaries for
  `loongarch64-unknown-linux-gnu` using the fork's current LLVM/sysroot flow.
- `scripts/loongarch64-clang-linker.sh`
  Wraps the LoongArch64 Clang C++ driver so final links use
  `compiler-rt`, `libunwind`, `libc++`, and `libc++abi` instead of `libgcc`.
- `scripts/package_codex_cli_loongarch64.sh`
  Stages the built `codex`, `codex-code-mode-host`,
  `codex-responses-api-proxy`, and bundled `codex-resources/bwrap` binaries
  with their LLVM runtime libraries, applies an `rpath` with `patchelf`,
  strips release binaries by default, and emits a `.tar.xz` bundle.
- `scripts/smoke_test_codex_cli_loongarch64_container.sh`
  Launches the packaged bundle inside `ghcr.io/zarraxx/debian:trixie` under
  LoongArch64 emulation and verifies that `codex`,
  `codex-code-mode-host`, `codex-responses-api-proxy`, and bundled `bwrap`
  start successfully after installing runtime packages.
- `scripts/prepare_debian13_loongarch64_sysroot.sh`
  Builds a Debian 13 LoongArch64 sysroot directly from the Loong13 APT
  repositories for use by the cross-build workflow.
- `workflows/0001-add-loongarch64-release-workflow.patch`
  Records the standalone LoongArch64 release workflow that builds, QEMU
  smoke-tests, and publishes tag-driven LoongArch64 archives.
- `workflows/0002-add-upstream-release-watcher-workflow.patch`
  Records the daily upstream release watcher workflow. It checks the latest
  upstream `openai/codex` release and dispatches the LoongArch64 release
  workflow with that upstream tag. It does not merge upstream release tags into
  this fork.

The build script assumes:

- a LoongArch64 LLVM toolchain is installed locally
- a Debian 13 `loong64` sysroot is available locally
- the LoongArch64 `rusty_v8` release assets are available via
  `RUSTY_V8_MIRROR`; the workflow downloads them and sets
  `RUSTY_V8_ARCHIVE` / `RUSTY_V8_SRC_BINDING_PATH` so the `v8` crate uses the
  fork assets instead of inferring upstream asset names

Override paths with environment variables when needed.

Cargo builds use two parallel jobs by default to keep peak memory usage within
GitHub-hosted runner limits. Override this with `CARGO_BUILD_JOBS` when more or
less parallelism is appropriate.

Default local paths:

- `LLVM_TOOLCHAIN_ROOT=$HOME/opt/clang-22.1.8-x86_64-unknown-linux-gnu`
- `SYSROOT=$HOME/opt/debian13-loong64-sysroot`

Examples:

- Debug build:
  `fork_patches/scripts/build_codex_cli_loongarch64.sh`
- Release build:
  `PROFILE=release fork_patches/scripts/build_codex_cli_loongarch64.sh`
- Package a release build:
  `PROFILE=release PATCHELF_BIN=/path/to/patchelf fork_patches/scripts/package_codex_cli_loongarch64.sh`
- Override stripping behavior when packaging:
  `STRIP_MODE=none|debug|unneeded fork_patches/scripts/package_codex_cli_loongarch64.sh`
- Smoke-test a packaged release bundle in the Debian 13 container:
  `ARCHIVE_PATH=/path/to/codex-loongarch64-unknown-linux-gnu-release.tar.xz fork_patches/scripts/smoke_test_codex_cli_loongarch64_container.sh`

Runtime expectation on Debian 13:

- The package bundles `libc++.so.1`, `libc++abi.so.1`, and `libunwind.so.1`
  from LLVM 22.1.8.
- OpenSSL and libcap are expected from the target system. On minimal Debian 13
  systems, install them with:
  `sudo apt update && sudo apt install -y ca-certificates libcap2 libssl3t64`

Workflow release lane:

- The standalone LoongArch64 GitHub Actions workflow publishes releases in the
  form `rust-loongarch64-vX.Y.Z`.
- Release versions are derived from upstream release tags such as
  `rust-v0.144.1`, not from `codex-rs/Cargo.toml`, which upstream currently
  keeps at `0.0.0`.
- The workflow checks out the requested upstream `openai/codex` release tag into
  an `upstream/` worktree, checks out this fork into `fork-tools/`, copies
  `fork_patches/` into `upstream/`, and builds there.
- If fork-specific upstream source patches are needed later, put them in
  `fork_patches/upstream/*.patch`; the release workflow applies those patches
  after checking out the upstream release tag.
- Before publishing, the workflow downloads the packaged archive and boots it
  under QEMU in `ghcr.io/zarraxx/debian:trixie`.
- The upstream release watcher runs once per day and can also be started
  manually from GitHub Actions.
- The watcher only dispatches the release workflow. It does not create merge
  commits, upstream-style tags, or LoongArch64 tags on `main`.
