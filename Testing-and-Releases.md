## Run tests

From the repository root:

```powershell
scripts\test.ps1
```

Or run the Rust tests directly:

```powershell
cargo test
```

Run the UI structural checks:

```powershell
node scripts\check-ui.js
```

The UI check looks for issues such as duplicate functions, missing element IDs, and unbalanced markup.

## Test coverage

The repository README documents tests for areas including:

- Markdown anchors and duplicate heading IDs
- Front-matter extraction
- Raw HTML and injection-payload escaping
- URL-scheme sanitization
- Malformed Markdown and GFM features
- Math wrappers
- Relative-image containment and embedding
- Local document retrieval and citations
- Web-search request construction and provider response parsing
- External-content sanitization
- SSE parsing for supported provider transports
- Reasoning and tool-call request construction
- Cancellation, interrupted streams, rate limits, and server errors
- Document saving
- Credential lookup, migration, and key masking

The README's stated test count can change as the suite evolves. Run the current tests rather than relying on a fixed count in documentation.

## Release packaging

The repository includes a Python release pipeline and an Inno Setup installer definition. Packaging produces a portable Windows ZIP, a per-user Windows installer, and a SHA-256 checksum file.

A local packaging example is:

```powershell
python scripts\pipeline.py <version> --no-publish
```

The release pipeline runs checks before packaging and aborts if required checks fail.

## Release verification

Release builds are currently unsigned. Verify the SHA-256 checksum published with the release before running a downloaded installer or portable archive.

For exact publishing steps and required tools, consult `RELEASE_PROCESS.md` in the repository.
