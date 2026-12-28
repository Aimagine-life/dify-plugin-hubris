# Hubris - Dify model provider

[Hubris](https://hubris.pro) is an OpenAI-compatible LLM gateway billed in Russian rubles: one API key and one balance for 500+ models from OpenAI, Anthropic, Google, DeepSeek, Qwen, Z.ai, Moonshot, xAI, MiniMax and others.

This plugin adds Hubris as a **Model Provider** in Dify:

- **LLM** - 33 predefined chat models (Claude 4.6-5 / Fable, GPT-5.4-5.6 / 4.1, Gemini 2.5-3.8, DeepSeek V4, Qwen 3.6-3.8, GLM 5.3, Kimi K3, Grok 4.6, MiniMax M3, Mistral Large, Llama 3.3) with tool calling, vision, documents, structured output and reasoning controls where the model supports them, plus **custom models** - any other id from the [catalog](https://hubris.pro/models).
- **Text embedding** - `openai/text-embedding-3-small` and `openai/text-embedding-3-large`.

## Setup

1. Register at [hubris.pro](https://hubris.pro) and create an API key at [hubris.pro/keys](https://hubris.pro/keys) (keys look like `sk-gw-...`).
2. In Dify open **Settings -> Model Provider -> Hubris** and paste the key. The **API Base URL** can stay empty (defaults to `https://api.hubris.pro/v1`).
3. Pick a predefined model, or add a custom one by its full catalog id (`vendor/model`, for example `anthropic/claude-sonnet-5`).

## Notes

- Model ids always use the full `vendor/model` form; short names without the vendor are not accepted by the gateway.
- Prices shown in Dify are in **RUB per token** (`currency: RUB`), taken from the public catalog at packaging time; the live price list is at [hubris.pro/models](https://hubris.pro/models).
- Reasoning controls (`reasoning_effort`, hide thought process) are sent as the OpenAI-compatible `reasoning` object and apply to reasoning-capable models only.
- Connection requirements: outbound HTTPS to `api.hubris.pro`.

## Source and contact

- Source: https://github.com/Aimagine-life/dify-plugin-hubris
- Issues: https://github.com/Aimagine-life/dify-plugin-hubris/issues
- Contact: support@hubris.pro
- Docs: https://hubris.pro/docs/integrations/dify
