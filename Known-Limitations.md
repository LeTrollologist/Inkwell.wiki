This page records documented limitations. It should be updated when platform validation or application behavior changes.

## Platform validation

- Windows 10/11 is the validated runtime platform.
- The shell and credential layer may compile on macOS and Linux, but those runtime builds are not yet validated.
- Native file-open dialog and drag/drop paths are Windows-only at present. Other platforms use a browser file-input fallback.
- On Linux, persistent credential storage requires a Secret Service provider such as GNOME Keyring or KWallet. Without one, keys are session-only and the Settings UI explains this.

## Relative images

Relative image paths need a document opened with a filesystem path, such as through the native picker, drag/drop, or command line. Files opened through a browser file-input fallback may not have a usable path, so relative images can remain unresolved.

## Image limits

- 8 MB maximum per embedded image.
- 24 MB maximum total embedded image data per render.
- Local images must be recognized raster formats and remain within the document folder.
- Remote images must use HTTPS.

## Model feature differences

Provider presets do not imply identical feature support. Model discovery, reasoning options, and tool-calling behavior vary by provider and model.

## Unsigned release builds

Windows may show a SmartScreen warning because release builds are currently unsigned. SHA-256 checksums are published for verification.

## Provider and search dependencies

AI features require a configured provider. Web search requires a separate search-provider configuration and is disabled by default. Provider availability, costs, usage limits, and privacy practices are controlled by the selected service.

## No live editing

You are unable to conduct manual edits, the only editing function is via the AI Co-Pilot.