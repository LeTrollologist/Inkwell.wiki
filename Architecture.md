Inkwell is a Rust desktop application with an embedded WebView UI. Markdown rendering, provider communication, search, and credential access are handled by the native Rust process.

## Technology

- **Rust**: native application and core functionality.
- **tao**: native event loop and window management.
- **wry**: embedded WebView.
- **pulldown-cmark**: Markdown parsing and rendering.
- **reqwest**: provider and search HTTP requests.
- **Plain HTML, CSS, and JavaScript**: embedded frontend; no npm or frontend bundler is required.

## High-level flow

1. The native shell creates the window and WebView.
2. The UI sends commands to Rust over `window.ipc.postMessage`.
3. Rust validates and dispatches each command.
4. Native operations, file access, Markdown rendering, and network requests run in Rust.
5. Results and streaming events are delivered to the UI through the bridge.

The UI assets are embedded into the executable at build time. The application serves its content from memory through the private `inkwell.localhost` protocol, so runtime behavior does not depend on the current working directory.

## Repository layout

```text
src/
  main.rs        Native event loop, window, WebView, file drop
  app.rs         IPC dispatch, file picker, async bridge, asset protocol
  llm.rs         Provider transports and streaming completions
  markdown.rs    Markdown renderer, anchors, sanitization, math
  fetch.rs       Local document retrieval
  search.rs      Optional web-search providers
  credentials.rs OS credential storage and session fallback
  settings.rs    Non-secret settings and legacy-key migration
  assets.rs      Embedded UI asset map
ui/
  index.html     Application shell
  styles.css    UI design system and print styles
  app.js        UI state, document UX, assistant streaming
  bridge.js     Native IPC bridge
  vendor/       Bundled highlight.js, KaTeX, and fonts
assets/         Source icons and runtime assets
installer/      Inno Setup installer definition
scripts/        Development, build, tests, release, and validation tools
docs/           Demo document and screenshot
```

## IPC

Frontend-to-Rust commands are JSON messages sent through `window.ipc.postMessage`.

| Command | Purpose |
|---|---|
| `render_markdown` | Render Markdown and return outline and word count |
| `get_settings` / `save_settings` | Read masked settings and persist configuration |
| `list_models` | Discover model names from a configured provider |
| `chat` | Start a streaming completion |
| `fetch_document` | Retrieve relevant document passages |
| `cancel_chat` | Cancel an active stream or search |
| `open_external` | Open a safe external link in the system browser |
| `initial_document` | Open a document supplied on the command line |
| `app_info` | Return application version and settings path |
| `win_*` | Native minimize, maximize, close, drag, and resize operations |

Streaming events include `llm:delta`, `llm:done`, and `llm:error`. Web-search activity also emits `search:*` events. Events are associated with generated request IDs so concurrent streams do not mix.

## Trust boundaries

The WebView is not given provider credentials. It cannot make arbitrary network requests under the configured Content Security Policy. Rust owns provider requests, credential retrieval, and document filesystem operations.
