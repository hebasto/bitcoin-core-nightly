# Nightly Bitcoin Core Tests

This repository performs nightly tests of [Bitcoin Core](https://github.com/bitcoin/bitcoin) across various operating systems and compilers.

For another repository with nightly builds of Bitcoin Core, see [maflcko/b-c-nightly](https://github.com/maflcko/b-c-nightly).

## Modern BSD Derivatives

| Operating System | Releases | Status | Build with System Libs | Build with Depends |
|------------------|:--------:|--------|------------------------|--------------------|
| [FreeBSD](https://www.freebsd.org/) | 14.5 (UFS), 15.1 (UFS), 15.1 (ZFS) | [![FreeBSD](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/freebsd.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/freebsd.yml?query=event%3Aworkflow_run) | USDT - N/A | Release |
| [OpenBSD](https://www.openbsd.org/) | 7.9, 8.0 | [![OpenBSD](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/openbsd.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/openbsd.yml?query=event%3Aworkflow_run) | USDT - N/A | Release |
| [NetBSD](https://netbsd.org/) | 10.2, 11.1 | [![NetBSD](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/netbsd.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/netbsd.yml?query=event%3Aworkflow_run) | Qt - not installed <br> USDT - N/A | Release |

## [illumos](https://illumos.org/)-Based Systems

| Operating System | Releases |Status | Notes |
|------------------|:--------:|-------|-------|
| [OmniOS](https://omnios.org/) | r151058, r151060 | [![OmniOS](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/omnios.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/omnios.yml?query=event%3Aworkflow_run) | No GUI <br> USDT - N/A |
| [OpenIndiana](https://www.openindiana.org/) | Snapshot 2026.10 | [![OpenIndiana](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/openindiana.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/openindiana.yml?query=event%3Aworkflow_run) | No GUI <br> USDT - N/A |

## [Clang-SNAPSHOT](https://apt.llvm.org/)

| Operating System | Status | Notes |
|------------------|--------|-------|
| Ubuntu 26.04 | [![Clang-SNAPSHOT](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/clang.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/clang.yml?query=event%3Aworkflow_run) | Using libstdc++ and libc++ |

## [GCC-SNAPSHOT](https://gcc.gnu.org/pub/gcc/snapshots/)

The newest GCC development snapshot is built by the [GCC snapshot](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/gcc-snapshot.yml) workflow whenever a new one is published, and made available as a multi-arch image at `ghcr.io/hebasto/gcc-snapshot` (tags: `gcc-<major>-<YYYYMMDD>`, `<major>`, `latest`).

| Operating System | Status | Notes |
|------------------|--------|-------|
| Debian stable, x86_64 and arm64 | [![GCC-SNAPSHOT](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/gcc.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/gcc.yml?query=event%3Aworkflow_run) | No GUI |

## 32-bit ARM, cross-build

| Host OS | Toolchain | Status | Notes |
|---------|-----------|--------|-------|
| Ubuntu 26.04, x86_64 | GCC, [`g++-arm-linux-gnueabihf`](https://packages.ubuntu.com/g++-arm-linux-gnueabihf) | [![ARM32](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/arm32.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/arm32.yml?query=event%3Aworkflow_run) | No GUI<br>Tests run under [QEMU](https://www.qemu.org/) user-mode emulation |

## [musl](https://musl.libc.org/)-Based Systems

| Operating System | Status |
|------------------|--------|
| [Alpine Linux](https://alpinelinux.org) | [![Alpine](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/alpine.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/alpine.yml?query=event%3Aworkflow_run) |
| [Chimera Linux](https://chimera-linux.org/) | [![Chimera](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/chimera.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/chimera.yml?query=event%3Aworkflow_run) |

## [Windows](https://www.microsoft.com/windows/windows-11), native builds

| Toolchain | Status | Notes |
|-----------|--------|-------|
| [clang-cl](https://clang.llvm.org/docs/UsersManual.html#clang-cl), ARM64 | [![Windows, clang-cl, arm64](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-clang-cl-arm64.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-clang-cl-arm64.yml?query=event%3Aworkflow_run) | "Release" configuration |
| [clang-cl](https://clang.llvm.org/docs/UsersManual.html#clang-cl), x86_64 | [![Windows, clang-cl, x86_64](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-clang-cl-x86_64.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-clang-cl-x86_64.yml?query=event%3Aworkflow_run) | "Debug" configuration<br>No functional tests |
| [cl.exe](https://learn.microsoft.com/en-us/cpp/build/reference/compiler-options) (MSVC), x86_64 | [![Windows, cl.exe, x86_64](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-cl-x86_64.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-cl-x86_64.yml?query=event%3Aworkflow_run) | No GUI<br>Patched source tree<br>"Release" configuration<br>No functional tests |

## Windows, cross-builds

| Host OS | Toolchain | Status | Notes |
|---------|-----------|--------|-------|
| Ubuntu | [LLVM MinGW](https://github.com/mstorsjo/llvm-mingw), x86_64 and ARM64 | [![Windows, X-LLVM, Ubuntu](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-llvm-ubuntu.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-llvm-ubuntu.yml?query=event%3Aworkflow_run) | [LLVM 23.1.7](https://github.com/mstorsjo/llvm-mingw/releases/tag/20261202) |
| Fedora | GCC, [Mingw-w64](https://www.mingw-w64.org) | [![Windows, X-GCC, Fedora](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-fedora.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-fedora.yml?query=event%3Aworkflow_run) | Using [`ucrt64-gcc-c++`](https://packages.fedoraproject.org/pkgs/mingw-gcc/ucrt64-gcc-c++/) package |
| Debian 13 | GCC, [Mingw-w64](https://www.mingw-w64.org) | [![Windows, X-GCC, Debian](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-debian.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-debian.yml?query=event%3Aworkflow_run) | Using [`g++-mingw-w64-ucrt64`](https://packages.debian.org/trixie/g++-mingw-w64-ucrt64) package |
| Ubuntu 26.10 | GCC, [Mingw-w64](https://www.mingw-w64.org) | [![Windows, X-GCC, Ubuntu](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-ubuntu.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-ubuntu.yml?query=event%3Aworkflow_run) | Using [`g++-mingw-w64-ucrt64`](https://packages.ubuntu.com/stonking/g++-mingw-w64-ucrt64) package |
| Fedora | GCC, [Mingw-w64](https://www.mingw-w64.org) | [![Windows, X-GCC, Fedora, Debug](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-fedora-debug.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-fedora-debug.yml?query=event%3Aworkflow_run) | Using [`ucrt64-gcc-c++`](https://packages.fedoraproject.org/pkgs/mingw-gcc/ucrt64-gcc-c++/) package<br>"Debug" configuration<br>No functional tests |
| macOS | GCC, [Mingw-w64](https://www.mingw-w64.org) | [![Windows, X-GCC, macOS](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-macos.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/windows-x-gcc-macos.yml?query=event%3Aworkflow_run) | Using [`mingw-w64`](https://formulae.brew.sh/formula/mingw-w64) Homebrew package |

## [macOS](https://www.apple.com/os/macos/) with the latest [Homebrew](https://brew.sh/)

| Operating System | Status | Notes |
|------------------|--------|-------|
| macOS ARM64, Xcode 27 | [![macOS, arm64](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/macos.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/macos.yml?query=event%3Aworkflow_run) | No depends |

## macOS, cross-build

Runs Bitcoin Core's own [`00_setup_env_mac_cross.sh`](https://github.com/bitcoin/bitcoin/blob/master/ci/test/00_setup_env_mac_cross.sh) CI configuration, patched to use a [CMake nightly build](https://cmake.org/files/dev/) and to treat linker warnings as errors.

| Host OS | Toolchain | Status | Notes |
|---------|-----------|--------|-------|
| Debian | Clang, LLD, ARM64 | [![macOS, cross-build](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/macos-cross.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/macos-cross.yml?query=event%3Aworkflow_run) | USDT - N/A<br>No tests |

## [openSUSE](https://www.opensuse.org/)

Releases: [Leap 16.1](https://get.opensuse.org/leap/) and [Tumbleweed](https://get.opensuse.org/tumbleweed/),

| Status | Notes |
|--------|-------|
| [![openSUSE](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/opensuse.yml/badge.svg?event=workflow_run)](https://github.com/hebasto/bitcoin-core-nightly/actions/workflows/opensuse.yml?query=event%3Aworkflow_run) | No depends |
