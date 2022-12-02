# Setup howto

## Preparing Fedora/CentOS for installation of `Rustup`

sudo the following commands:

`dnf install @development-tools`

`dnf install cmake`

`dnf install g++ clang clang-devel llvm llvm-devel`

`dnf install blktrace`

## Installing `Rustup`

1. Install `Rustup` as described [here](https://rustup.rs/).
2. Restart your shell or source `$HOME/.cargo/env`.
3. Now you have `cargo` in path.

## Compiling project

1. Go to your project source directory root and execute `cargo build`.
2. This previous step shall download all dependencies and build the project libraries and executable binaries.