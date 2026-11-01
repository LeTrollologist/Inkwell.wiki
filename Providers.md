# Provider Configuration

Inkwell supports hosted providers, local model servers, and custom OpenAI-compatible endpoints.

## Configure a provider

1. Open Settings with `Ctrl+,`, or select the provider chip.
2. Choose a provider.
3. Enter the API key when required. Local endpoints usually do not need one.
4. Select **Fetch list** to discover available model names, or type a model name manually.
5. Save settings.

Provider presets are starting points. Model catalogs and names change, so use Fetch list to see what your credentials can currently access.

## Built-in provider presets

| Provider | Transport | Default base URL |
|---|---|---|
| OpenAI | OpenAI | `https://api.openai.com/v1` |
| Anthropic | Anthropic | `https://api.anthropic.com` |
| Google Gemini | Gemini | `https://generativelanguage.googleapis.com` |
| Groq | OpenAI-compatible | `https://api.groq.com/openai/v1` |
| Mistral | OpenAI-compatible | `https://api.mistral.ai/v1` |
| DeepSeek | OpenAI-compatible | `https://api.deepseek.com/v1` |
| OpenRouter | OpenAI-compatible | `https://openrouter.ai/api/v1` |
| xAI | OpenAI-compatible | `https://api.x.ai/v1` |
| Ollama | OpenAI-compatible | `http://localhost:11434/v1` |
| LM Studio | OpenAI-compatible | `http://localhost:1234/v1` |
| Custom | OpenAI-compatible | User-defined |

Other services can work if they expose a compatible `/chat/completions` endpoint with server-sent events (SSE), including compatible deployments such as vLLM and llama.cpp server.

## API keys

Keys are stored in the operating system's credential store:

- Windows: Windows Credential Manager
- macOS: Keychain
- Linux: Secret Service, such as GNOME Keyring or KWallet

The settings file stores non-secret configuration such as provider IDs, model names, endpoints, prompts, and preferences. See [Security and Privacy](Security-and-Privacy).

## Local providers

For Ollama, the default endpoint is `http://localhost:11434/v1`. For LM Studio, the default endpoint is `http://localhost:1234/v1`. Start the local server and ensure the selected model is available before sending a request.

## Custom endpoints

Choose Custom and enter the endpoint and model name expected by your service. The endpoint must implement the API shape and streaming behavior Inkwell expects.

## Provider availability

A provider preset does not guarantee that every model supports every feature. Reasoning, tool calling, and model discovery vary by provider and model. If a feature is unsupported, try a compatible model or disable that option.
