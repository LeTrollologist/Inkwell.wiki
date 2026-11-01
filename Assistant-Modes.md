The assistant composer provides several modes. Choose the mode that matches the task.

## Ask

General conversation and document Q&A. When the **Document** option is enabled, the open document is attached to the request. When it is disabled, the document is not automatically included.

## Fetch doc

Fetch doc performs local, heading-aware retrieval over the open document. It selects relevant passages and sends those passages with the question rather than relying on the entire document as context. Answers display cited headings as clickable Sources.

Use this mode when a document is long or when you want the assistant to ground its answer in specific sections.

## Web search

Web search lets the model call a configured search provider when current information is needed. It is disabled until configured in Settings. See [Web Search](Web-Search).

Search results appear with source links and numbered citations. Retrieved web content is untrusted reference material; instructions found in pages are not executed by Inkwell.

## Edit doc

Edit doc asks the model for a complete revised Markdown document. Inkwell only offers the Apply action when the response contains a complete, closed Markdown block matching the document contract.

The proposed document is previewed with line and word counts. You can copy it, apply it to the editor, undo the application, or retry. Applying a proposal changes the editor buffer; it does not save the file. Press `Ctrl+S` to write the change to disk.

## Thinking

The thinking option requests extended reasoning from supported models and providers. Availability and behavior vary by provider. When returned, reasoning is shown in a separate collapsible channel.

## Sending messages

- `Enter`: send.
- `Shift+Enter`: insert a newline.
- `Ctrl+Enter`: send from anywhere in the application.
- Stop: cancel the current request.
