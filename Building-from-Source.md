This page describes the repository's current Windows-oriented development setup. See [Known Limitations](Known-Limitations) for platform status.

## Requirements

- Windows 10 or Windows 11.
- Rust stable 1.88 or newer.
- Microsoft WebView2.
- A Windows linker/toolchain:
  - MSVC: Visual Studio Build Tools and Windows SDK, or
  - GNU: MinGW-w64 with `x86_64-w64-mingw32-gcc` available on `PATH`.
- Python 3.10+ and Inno Setup 6.3+ only when building the installer/release package.

No npm or frontend bundler is required.

## Clone and run

```powershell
git clone https://github.com/LeTrollologist/Inkwell.git
cd Inkwell
cargo run
```

The repository also provides a development script:

```powershell
scripts\dev.ps1
```

UI files are embedded at compile time. After editing files under `ui/`, rebuild or rerun the application.

## Build a release executable

```powershell
cargo build --release
```

The executable is produced at:

```text
target/release/inkwell.exe
```

The UI and window icon are embedded in the executable.

## GNU linker note

The repository's `.cargo/config.toml` pins the GNU target to GCC because the LLVM linker bundled with some GNU toolchains has been observed to miscompile large Windows binaries, causing an access violation at startup.

The development script can add `tools\w64devkit\bin` to `PATH` when that directory exists. If using MSVC, the GNU linker pin does not apply.

## Build scripts

Useful scripts include:

- `scripts\dev.ps1`: development launch.
- `scripts\build.ps1`: build workflow.
- `scripts\test.ps1`: Rust test suite.
- `node scripts\check-ui.js`: UI structural checks.
- `python scripts\pipeline.py <version> --no-publish`: local packaging pipeline.

The release pipeline additionally requires Python 3.10+ and Inno Setup 6.3+. See [Testing and Releases](Testing-and-Releases) and the repository's `RELEASE_PROCESS.md`.
