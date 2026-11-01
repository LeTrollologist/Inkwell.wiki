Welcome to the documentation for Inkwell, a desktop Markdown editor and reader with an optional bring-your-own-key AI copilot.

Inkwell renders Markdown locally in Rust, presents it in a desktop WebView, and sends AI requests directly from the application to the provider you configure. It does not require an Inkwell account, proxy service, or telemetry.

## Start here

- **[Installation](Installation)**: install the Windows build or use the portable package.
- **[Quick Start](Quick-Start)**: open a document and configure the copilot if you want it.
- **[Interface Overview](Interface-Overview)**: understand the editor, outline, sidebar, and assistant.
- **[Markdown Editor](Markdown-Editor)**: editing, saving, rendering, images, and printing.
- **[Copilot Overview](Copilot)**: learn what the assistant can do.
- **[Provider Configuration](Providers)**: connect a hosted or local model.
- **[Assistant Modes](Assistant-Modes)**: Ask, Fetch doc, Web search, and Edit doc.
- **[Security and Privacy](Security-and-Privacy)**: understand credential storage and data flow.

## For developers

- [Architecture](Architecture)
- [Building from Source](Building-from-Source)
- [Testing and Releases](Testing-and-Releases)
- [Contributing](Contributing)

## Platform status

Windows 10/11 is the validated runtime platform. The application shell and credential layer may compile on macOS and Linux, but those builds are not yet validated. See [Known Limitations](Known-Limitations) before relying on a non-Windows build.

## Project links

- [Source repository](https://github.com/LeTrollologist/Inkwell)
- [Latest releases](https://github.com/LeTrollologist/Inkwell/releases)
- [Issue tracker](https://github.com/LeTrollologist/Inkwell/issues)

> This wiki describes the implementation documented by the repository. Exact provider model names, operating-system behavior, and release requirements can change. Check the repository and release notes when in doubt.