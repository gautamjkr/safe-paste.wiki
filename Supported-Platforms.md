# Supported Platforms

SafePaste targets the DOM structures of specific AI providers to ensure seamless text injection.

### Officially Supported
* **ChatGPT** (`chatgpt.com`)
* **Google Gemini** (`gemini.google.com`)

### Under Development
* **Claude.ai**: Due to unique ProseMirror implementations.
* **Perplexity**: In testing.
* **Local LLMs**: Support for Ollama Web UIs and LocalAI interfaces is on the roadmap.

### Why only specific sites?
To provide the "Ghost Overlay" and "Auto-Paste" functionality, the extension must know exactly where the input box is located in the DOM. Supporting a new site requires a new `site-adapter` mapping.