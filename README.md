# LLM API Proxy — Claude, Gemini, GPT, Grok — One Endpoint, All Models

[![Unified API](https://img.shields.io/badge/API-Unified%20Endpoint-blue?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIyNCIgaGVpZ2h0PSIyNCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PHBhdGggZD0iTTEyIDJ2MjBNMiAxMmgyMCIvPjwvc3ZnPg==)](https://apimodels.app)
[![Models](https://img.shields.io/badge/Models-40%2B-green?style=for-the-badge)](https://apimodels.app/models)
[![Docs](https://img.shields.io/badge/Docs-API%20Reference-orange?style=for-the-badge)](https://apimodels.app/docs/llm)

**Single endpoint. All major LLM providers. Pay-per-token.**

Send requests to `https://apimodels.app/api/v1/messages` — the proxy routes to **Claude**, **Gemini**, **GPT**, **Grok**, or **MiniMax** based on the model name prefix. No subscription, no monthly fees. You only pay for the tokens you use.

---

## ✨ Features

- 🔗 **One Endpoint** — `/api/v1/messages` handles Claude, Gemini, GPT, Grok, and MiniMax
- 🧠 **Thinking Modes** — Extended thinking / chain-of-thought for Claude, Gemini, and OpenAI models
- 🌊 **Streaming** — Real-time token streaming for all providers
- 💰 **Pay-Per-Token** — No subscription, no monthly fees — only pay for what you use
- 🔑 **Single API Key** — One key works across all providers
- 📡 **Native Formats** — Use Claude format, Gemini format, or OpenAI format — we handle the rest
- ⚡ **Low Latency** — Direct upstream routing with minimal overhead
- 🛡️ **Production Ready** — Rate limiting, error handling, and automatic retries

---

## 📊 Supported Models & Pricing

Pricing is in **USD per 1M tokens** (input / output).

### Anthropic Claude

| Model | API Name | Input | Output |
|-------|----------|------:|-------:|
| Claude Opus 4.6 | `claude-opus-4-6` | $1.77 | $8.82 |
| Claude Opus 4.6 (Thinking) | `claude-opus-4-6-thinking` | $1.77 | $8.82 |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | $1.06 | $5.30 |
| Claude Sonnet 4.6 (Thinking) | `claude-sonnet-4-6-thinking` | $1.06 | $5.30 |
| Claude Opus 4.5 | `claude-opus-4-5-20251101` | $1.80 | $9.01 |
| Claude Opus 4.5 (Thinking) | `claude-opus-4-5-20251101-thinking` | $1.80 | $9.01 |
| Claude Sonnet 4.5 | `claude-sonnet-4-5-20250929` | $1.08 | $5.41 |
| Claude Sonnet 4.5 (Thinking) | `claude-sonnet-4-5-20250929-thinking` | $1.08 | $5.41 |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | $0.35 | $1.77 |
| Claude Haiku 4.5 (Thinking) | `claude-haiku-4-5-20251001-thinking` | $0.35 | $1.77 |
| Claude Opus 4 | `claude-opus-4-20250514` | $5.41 | $27.02 |
| Claude Opus 4 (Thinking) | `claude-opus-4-20250514-thinking` | $5.41 | $27.02 |
| Claude Sonnet 4 | `claude-sonnet-4-20250514` | $1.08 | $5.41 |
| Claude Sonnet 4 (Thinking) | `claude-sonnet-4-20250514-thinking` | $1.08 | $5.41 |

### Google Gemini

| Model | API Name | Input | Output |
|-------|----------|------:|-------:|
| Gemini 3.1 Pro | `gemini-3.1-pro-preview` | $0.44 | $2.65 |
| Gemini 3.1 Flash Lite | `gemini-3.1-flash-lite-preview` | $0.06 | $0.33 |
| Gemini 3 Flash | `gemini-3-flash-preview` | $0.11 | $0.66 |
| Gemini 3 Pro | `gemini-3-pro-preview` | $0.44 | $2.65 |
| Gemini 3 Pro (Thinking) | `gemini-3-pro-preview-thinking` | $0.44 | $2.65 |
| Gemini 2.5 Pro | `gemini-2.5-pro` | $0.18 | $1.47 |
| Gemini 2.5 Pro (Thinking) | `gemini-2.5-pro-thinking` | $0.18 | $1.47 |
| Gemini 2.5 Flash | `gemini-2.5-flash` | $0.05 | $0.37 |
| Gemini 2.5 Flash (Thinking) | `gemini-2.5-flash-thinking` | $0.05 | $0.37 |
| Gemini Flash Lite | `gemini-flash-lite-latest` | $0.02 | $0.06 |

### OpenAI GPT

| Model | API Name | Input | Output |
|-------|----------|------:|-------:|
| GPT-5.4 Pro | `gpt-5.4-pro` | $6.62 | $52.94 |
| GPT-5.4 | `gpt-5.4` | $0.55 | $4.41 |
| GPT-5.2 | `gpt-5.2` | $0.38 | $3.09 |
| GPT-5.2 Chat | `gpt-5.2-chat` | $0.38 | $3.09 |
| GPT-5.1 | `gpt-5.1` | $0.27 | $2.21 |
| GPT-5 | `gpt-5` | $0.27 | $2.21 |
| o3 | `o3` | $0.88 | $3.53 |
| o3-mini | `o3-mini` | $0.49 | $1.94 |

### xAI Grok

| Model | API Name | Input | Output |
|-------|----------|------:|-------:|
| Grok-4.2 | `grok-4.2` | $0.62 | $3.09 |

### MiniMax

| Model | API Name | Input | Output |
|-------|----------|------:|-------:|
| MiniMax M2.5 | `MiniMax-M2.5` | $0.44 | $1.77 |

---

## 🚀 Quick Start

### 1. Get Your API Key

Sign up at [apimodels.app](https://apimodels.app) and create an API key in your dashboard.

### 2. Make a Request

All requests go to the same endpoint:

```
POST https://apimodels.app/api/v1/messages
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

---

## 📝 Request Examples

### Claude Format

Use the Anthropic Messages API format. The proxy routes any model starting with `claude-` to Claude.

```bash
curl -X POST https://apimodels.app/api/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "Explain quantum computing in simple terms."}
    ]
  }'
```

**Python:**

```python
import requests

response = requests.post(
    "https://apimodels.app/api/v1/messages",
    headers={
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json",
    },
    json={
        "model": "claude-sonnet-4-6",
        "max_tokens": 1024,
        "messages": [
            {"role": "user", "content": "Explain quantum computing in simple terms."}
        ],
    },
)

print(response.json())
```

**Node.js:**

```javascript
const response = await fetch("https://apimodels.app/api/v1/messages", {
  method: "POST",
  headers: {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    messages: [
      { role: "user", content: "Explain quantum computing in simple terms." }
    ],
  }),
});

const data = await response.json();
console.log(data);
```

---

### Gemini Format

Use the Google Gemini API format. The proxy routes any model starting with `gemini-` to Gemini.

```bash
curl -X POST https://apimodels.app/api/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-3.1-pro-preview",
    "contents": [
      {"role": "user", "parts": [{"text": "Explain quantum computing in simple terms."}]}
    ]
  }'
```

**Python:**

```python
import requests

response = requests.post(
    "https://apimodels.app/api/v1/messages",
    headers={
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json",
    },
    json={
        "model": "gemini-3.1-pro-preview",
        "contents": [
            {"role": "user", "parts": [{"text": "Explain quantum computing in simple terms."}]}
        ],
    },
)

print(response.json())
```

**Node.js:**

```javascript
const response = await fetch("https://apimodels.app/api/v1/messages", {
  method: "POST",
  headers: {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "gemini-3.1-pro-preview",
    contents: [
      { role: "user", parts: [{ text: "Explain quantum computing in simple terms." }] }
    ],
  }),
});

const data = await response.json();
console.log(data);
```

---

### OpenAI / GPT / Grok Format

Use the OpenAI Chat Completions format. The proxy routes models starting with `gpt-`, `o3`, or `grok-` through the OpenAI-compatible API.

```bash
curl -X POST https://apimodels.app/api/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-5.4",
    "messages": [
      {"role": "user", "content": "Explain quantum computing in simple terms."}
    ],
    "max_tokens": 1024
  }'
```

**Python:**

```python
import requests

response = requests.post(
    "https://apimodels.app/api/v1/messages",
    headers={
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json",
    },
    json={
        "model": "gpt-5.4",
        "messages": [
            {"role": "user", "content": "Explain quantum computing in simple terms."}
        ],
        "max_tokens": 1024,
    },
)

print(response.json())
```

**Node.js:**

```javascript
const response = await fetch("https://apimodels.app/api/v1/messages", {
  method: "POST",
  headers: {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "gpt-5.4",
    messages: [
      { role: "user", content: "Explain quantum computing in simple terms." }
    ],
    max_tokens: 1024,
  }),
});

const data = await response.json();
console.log(data);
```

---

## 🌊 Streaming

All providers support real-time streaming. Add `"stream": true` to your request.

```bash
curl -X POST https://apimodels.app/api/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "stream": true,
    "messages": [
      {"role": "user", "content": "Write a short story about a robot learning to paint."}
    ]
  }'
```

**Python (streaming):**

```python
import requests

response = requests.post(
    "https://apimodels.app/api/v1/messages",
    headers={
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json",
    },
    json={
        "model": "claude-sonnet-4-6",
        "max_tokens": 1024,
        "stream": True,
        "messages": [
            {"role": "user", "content": "Write a short story about a robot learning to paint."}
        ],
    },
    stream=True,
)

for line in response.iter_lines():
    if line:
        print(line.decode("utf-8"))
```

**Node.js (streaming):**

```javascript
const response = await fetch("https://apimodels.app/api/v1/messages", {
  method: "POST",
  headers: {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    stream: true,
    messages: [
      { role: "user", content: "Write a short story about a robot learning to paint." }
    ],
  }),
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  process.stdout.write(decoder.decode(value));
}
```

---

## 🧠 Thinking Mode

Use thinking-enabled model variants for complex reasoning tasks. Append `-thinking` to the model name.

```bash
curl -X POST https://apimodels.app/api/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6-thinking",
    "max_tokens": 16000,
    "messages": [
      {"role": "user", "content": "Prove that the square root of 2 is irrational."}
    ]
  }'
```

**Available thinking models:**
- `claude-opus-4-6-thinking`, `claude-sonnet-4-6-thinking`, `claude-opus-4-5-20251101-thinking`, `claude-sonnet-4-5-20250929-thinking`, `claude-haiku-4-5-20251001-thinking`, `claude-opus-4-20250514-thinking`, `claude-sonnet-4-20250514-thinking`
- `gemini-3-pro-preview-thinking`, `gemini-2.5-pro-thinking`, `gemini-2.5-flash-thinking`

---

## 🔀 Model Routing

The proxy automatically routes your request based on the model name prefix:

| Prefix | Provider | Format |
|--------|----------|--------|
| `claude-` | Anthropic Claude | Messages API |
| `gemini-` | Google Gemini | Gemini API |
| `gpt-` / `o3` | OpenAI | Chat Completions |
| `grok-` | xAI Grok | Chat Completions |
| `MiniMax-` | MiniMax | Chat Completions |

---

## 🔒 Authentication

All requests require a Bearer token in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

Get your API key at [apimodels.app](https://apimodels.app) — new accounts receive **$1 free credit** to get started.

---

## 📚 Links

- 🌐 **Platform**: [https://apimodels.app](https://apimodels.app)
- 📖 **API Docs**: [https://apimodels.app/docs/llm](https://apimodels.app/docs/llm)
- 🔑 **Get API Key**: [https://apimodels.app/console](https://apimodels.app/console)

---

## 📄 License

This project documentation is provided under the [MIT License](LICENSE).
