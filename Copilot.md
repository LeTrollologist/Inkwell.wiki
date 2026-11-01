Inkwell includes an optional AI copilot. It is bring-your-own-key: you select a provider and model, and provider requests are made by the Rust application directly to that service.

The copilot is optional. Reading, rendering, and editing Markdown do not require an AI account or API key.

## Capabilities

- Ask questions about the current document.
- Retrieve relevant passages from a long document with Fetch doc.
- Search the web through a separately configured search provider.
- Request a complete revised Markdown document in Edit doc mode.
- Use extended reasoning options with supported model/provider combinations.
- Stream responses as they arrive.
- Stop an in-progress response.

## Document context

The **Document** option attaches the open document to each message. If it is disabled, the full document is not automatically attached. You can also quote or select a passage and ask about it.

## Streaming and cancellation

Responses stream token by token. Reasoning-capable models may provide a separate collapsible reasoning channel. The Stop control cancels the in-flight request, including when a provider stalls.

## Provider setup

See [Provider Configuration](Providers). API keys are stored through the operating system's credential store. The WebView receives only a boolean indicating whether a key is available; it does not receive the key itself.

## Important distinction

Inkwell does not provide a hosted model or include model usage in an Inkwell subscription. Any charges, usage limits, and provider terms are determined by the provider or local model setup you choose.
