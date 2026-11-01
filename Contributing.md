Contributions, bug reports, and focused improvements are welcome.

## Before opening a change

1. Check the [issue tracker](https://github.com/LeTrollologist/Inkwell/issues) for related work.
2. Keep changes focused and consistent with the existing architecture.
3. Avoid adding frontend build tooling unless there is a clear reason. The UI is currently plain HTML, CSS, and JavaScript embedded into the executable.
4. Preserve the boundary between the WebView and native Rust code. Credentials and provider network requests belong in the Rust process.

## Validate changes

Run the Rust test suite:

```powershell
scripts\test.ps1
```

Run the UI checks:

```powershell
node scripts\check-ui.js
```

If the change affects packaging, also validate the release pipeline as appropriate.

## Security-sensitive changes

Changes involving Markdown rendering, URL handling, local images, external content, credentials, IPC, or provider requests should include tests for both expected behavior and unsafe inputs.

Do not commit API keys, tokens, private documents, generated secrets, or local user settings.

## Pull requests

Describe:

- The problem being addressed.
- The behavior changed.
- Any user-visible impact.
- Tests and validation performed.
- Platform-specific limitations or follow-up work.

For security vulnerabilities, avoid publishing exploit details in a public issue. Use the repository's published security reporting channel if one is configured.

> ## Contribution Licensing
>
> By submitting a contribution, you agree that it may be distributed under the project's MIT License, consistent with the repository's licensing terms.
>
> You retain copyright ownership of your contributions unless you explicitly agree otherwise.
>
> If you are unwilling to contribute under these terms, please do not submit the contribution.

