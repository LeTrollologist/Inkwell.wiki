## Open a Markdown file

- Press `Ctrl+O` and choose a file.
- Drag a `.md` file onto the Inkwell window.
- Use **Paste** to render Markdown from the clipboard.
- Start Inkwell with a file path, for example `inkwell.exe notes.md`.

`.txt` files can also be opened in the viewer.

## Switch between reading and editing

Use `Ctrl+U` to switch between the rendered document and the Markdown source editor. Make your changes and press `Ctrl+S` to save. Use `Ctrl+Shift+S` to save a copy to another path.

Inkwell tracks unsaved changes. AI-proposed edits are not written automatically; review and apply them in the editor, then save explicitly.

## Navigate a document

Use the document outline to jump to headings. The outline follows the current document position while you read. Reading progress is also shown.

## Configure the copilot (optional)

1. Press `Ctrl+,`.
2. Choose a provider.
3. Enter an API key if the provider requires one. Local endpoints generally do not.
4. Use **Fetch list** to retrieve available model names, or enter a model name manually.
5. Save the settings.

The assistant's readiness indicator shows whether the selected provider is configured.

## Ask about the open document

Open the assistant with `Ctrl+J`. Choose **Ask** to ask a question. Enable the **Document** context option to attach the open document to each message. You can also select a passage and ask about that selection.

For focused retrieval across a long document, try **Fetch doc**. For current information, configure a web-search provider and use **Web search**.
