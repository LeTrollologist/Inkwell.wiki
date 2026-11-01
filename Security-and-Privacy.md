Inkwell is designed to keep document rendering local and to avoid exposing provider credentials to the WebView.

## Local Markdown rendering

Markdown is parsed in Rust. Raw HTML in documents is escaped rather than injected as active page content.

Link destinations are restricted to HTTP, HTTPS, mailto, and relative paths. Image sources are restricted to HTTPS, safe raster data URLs, and validated local images. Unsafe schemes such as `javascript:` and `file:` are not accepted as active document links or images.

## WebView restrictions

The WebView uses a strict Content Security Policy. Scripts and styles are embedded with the application, and browser-side network access is blocked with `connect-src 'none'`. Provider and search traffic is performed by the Rust process.

All document content is served from memory through the application's private `inkwell.localhost` protocol.

## Credential storage

API keys are stored in the operating system's credential store:

| Platform | Credential backend |
|---|---|
| Windows | Windows Credential Manager |
| macOS | Keychain |
| Linux | Secret Service (GNOME Keyring or KWallet) |

The settings file stores non-secret configuration. The WebView receives only a `hasKey` status flag, not the credential value. Rust retrieves the credential immediately before making a request.

If a credential store is unavailable, Inkwell keeps the key in memory for that session and displays a warning. It does not fall back to writing the key to disk.

Older versions stored keys in `settings.json`. On first launch, the application migrates legacy keys into the OS credential store and rewrites the settings file without them.

## Document sharing with providers

The open document is sent to the selected model provider only when Document context is enabled. Fetch doc sends retrieved passages for the request. Edit doc sends the content needed to produce a complete revised document.

When web search is enabled, queries and retrieved excerpts are sent to the configured search provider and selected model provider.

## Images and local files

Relative images are resolved only within the opened document's folder. Image bytes are embedded as data URLs, not exposed as filesystem URLs. Current limits are 8 MB per image and 24 MB total per render.

## External links

External links are handed to the operating system browser. Only HTTP, HTTPS, and mailto destinations are accepted.

## No telemetry or proxy

The repository describes no Inkwell telemetry or proxy service. Requests go from the Rust application to the provider or search service you configured.

## Responsible use

Provider privacy policies and retention practices are separate from Inkwell. Review those terms before sending sensitive documents to a hosted model or search provider.
