# Blood on Intel Mac

Intel macOS (`x86_64-apple-darwin`, short name `macos-x64`) has no prebuilt Blood
toolchain. The official installer supports macOS arm64, Linux x86-64 and Linux
arm64. `macos-x64` is still a compile target; see [`targets.md`](targets.md).

The compiler can run natively on an Intel Mac after a cold bootstrap, the same
shape as the [Windows guide](windows-bootstrap.md): a machine that already runs
Blood writes LLVM IR, and the Intel Mac builds that IR with Clang.

This path is experimental. There is no Intel Mac release archive and no CI host
for it.

## What you need

- **macOS 15 or newer** on Intel x86-64, with Xcode Command Line Tools (`clang`).
- **A host that already runs Blood**, such as Linux x86-64 or macOS arm64. That
  host writes the IR. `--emit ir` does not need a Mac SDK.
- **About 8 GiB of free RAM** to rebuild the compiler on the Intel Mac. A 16 GiB
  machine is enough.

## Build it from source

The first compiler comes from a machine that already runs Blood.

1. On that host, write the compiler's LLVM IR from a checkout. No Clang is needed
   there; `bootstrap.sh` runs it on the Intel Mac:

   ```sh
   blood load --stage-only .
   blood build blood.drive.main --emit ir --target x86_64-apple-darwin -o ir-macos-x64
   ```

2. Copy `ir-macos-x64` to the Intel Mac. In that directory, build the first
   compiler with the local Clang:

   ```sh
   cd ir-macos-x64
   CC=clang sh bootstrap.sh
   ./blood0 --version
   ```

3. In an Intel Mac checkout, build the real compiler and its standard library:

   ```sh
   ./ir-macos-x64/blood0 load --stage-only .
   ./ir-macos-x64/blood0 build blood.drive.main -o ./blood
   ./blood build --std-store ./std-store
   export PATH="$PWD:$PATH"
   export BLOOD_STD_STORE="$PWD/std-store"
   blood --version
   ```

`blood` now works in this window from any directory.

## Write a program

```sh
blood new hello
cd hello
blood test
blood run
```

## What was checked

On an Intel Mac running macOS 15.7.7 with Apple Clang 16, a checkout at
`506c206d2` cold-bootstrapped this way. The rebuilt compiler then ran
`blood check`, `blood test`, `blood build` and `blood run` on a new `hello`
project. Rebuilding the compiler took about 7 minutes and peaked near 8 GiB.

Not checked here: `ui` apps, the full test suite, other Intel Macs, and a
release archive.
