# AI Engines (test links)

The app generates "test this prompt" links that prefill the prompt where supported.

| Engine | Prefill URL pattern | Notes |
|---|---|---|
| ChatGPT | `https://chatgpt.com/?q={prompt}` | Opens ChatGPT with prompt prefilled |
| Claude | `https://claude.ai/new?q={prompt}` | Opens a new Claude chat with prompt prefilled |
| Gemini | `https://gemini.google.com/app?text={prompt}` | Opens Gemini with prompt text |
| Microsoft Copilot | `https://copilot.microsoft.com/?q={prompt}` | Opens Copilot with prompt prefilled |
| Perplexity | `https://www.perplexity.ai/?q={prompt}` | Opens Perplexity with prompt as query |

## Notes
- URL prefill behavior can change by provider; the UI also provides copy-to-clipboard as a fallback.
- Prompts are URL-encoded (`quote_plus`).
- A second set of links appends the sample input so users can test quickly.
