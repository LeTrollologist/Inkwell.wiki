Inkwell is both a Markdown reader and an editor. Markdown is parsed and rendered locally by the Rust backend using `pulldown-cmark`.

## Supported Markdown features

The repository documents support for:

- GitHub-Flavored Markdown tables
- Task lists
- Footnotes
- Strikethrough
- Fenced code blocks
- KaTeX math using `$...$` and `$$...$$`

Code highlighting and KaTeX assets are bundled with the application for offline use.

## Editing and saving

- `Ctrl+U`: switch between rendered view and source editor.
- `Ctrl+S`: save the current document.
- `Ctrl+Shift+S`: save as a new file.
- Unsaved changes are tracked by the application.

AI editing does not silently overwrite the source file. Review the proposed document, apply it to the editor if desired, and save it yourself.

## Outline and navigation

Inkwell extracts headings and creates document anchors for the outline. Anchor IDs are generated and deduplicated so headings can be navigated reliably.

## Images

Relative image paths are resolved relative to the folder containing the opened document. The canonical image path must remain inside that document folder and use a recognized raster format.

Current limits are 8 MB per image and 24 MB total embedded image data per render. Images are embedded as data URLs rather than exposed as filesystem URLs. Remote images must use HTTPS.

Relative images may not resolve when a document is opened through a browser file-input fallback that does not provide a filesystem path.

## Printing and PDF

Use `Ctrl+P` to open the print flow. From the system print dialog, choose a PDF destination to save a PDF copy.

## Math

KaTeX is bundled and renders locally. Unsupported TeX syntax is shown as an error rather than executed.
