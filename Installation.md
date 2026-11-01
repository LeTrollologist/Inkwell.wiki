# Installation

## Windows installer

1. Open the [Inkwell releases page](https://github.com/LeTrollologist/Inkwell/releases).
2. Download the latest `Inkwell-Setup-<version>.exe`.
3. Run the installer. It installs per-user under `%LOCALAPPDATA%\Programs\Inkwell`; administrator privileges are not normally required.
4. During setup, choose whether `.md`, `.markdown`, and `.mdx` files should open with Inkwell. The desktop shortcut is optional.
5. Launch Inkwell and open a document.

The release executable is currently unsigned. Windows SmartScreen may display a warning. Releases publish SHA-256 checksums and verification instructions; verify the downloaded artifact against the checksum supplied with that release.

## Portable build

1. Download `inkwell-v<version>-windows-x86_64.zip` from the releases page.
2. Extract the archive to a folder you control.
3. Run `inkwell.exe`.

The portable build does not require running the installer.

## First launch

The copilot is optional. Inkwell can be used as a Markdown reader and editor without configuring an AI provider. To enable AI features, open Settings with `Ctrl+,` and configure a provider. See [Provider Configuration](Providers).

## Updating and uninstalling

Use the installer package from the release you want to install. The installer supports per-user installation, upgrade, and uninstall. Consult the repository's `INSTALL.md` and the release notes for version-specific behavior.

## Requirements

- Windows 10 or Windows 11 for the validated runtime.
- WebView2, which is preinstalled on current Windows versions.
- No Node.js or npm installation is needed to run the packaged application.

For compiling from source, see [Building from Source](Building-from-Source).
