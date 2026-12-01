<p align="center">
  <img src="assets/runlode-profile-banner-1280x400.png" alt="runlode — Mine credits. Run models." width="100%">
</p>

<p align="center">
  <a href="https://runlode.xyz">Website</a> ·
  <a href="https://runlode.xyz/app">Terminal</a> ·
  <a href="https://runlode.xyz/docs">Docs</a> ·
  <a href="https://runlode.xyz/docs/api/authentication">API</a> ·
  <a href="https://x.com/RunlodeAI">X</a>
</p>

---

**Runlode turns browser proof-of-work into AI balance.** Open the Terminal, mine on your CPU or GPU, and spend what you earn on language models in a chat Playground or through an OpenAI-compatible API.

> **Status: live beta.** Features and limits can change while the beta runs.

### How it works

| Step | What happens |
| --- | --- |
| **1. Connect a wallet** | Sign in on Elysium (chain ID 99901). Your wallet is asked to switch to it, or add it, when you connect. The wallet is your account. |
| **2. Mine** | `/mine` runs proof-of-work in the browser on WebGPU, with CPU as the fallback. Every share is verified on the server. Difficulty adapts per device, and each share pays in proportion to its work. |
| **3. Redeem** | 1 CR = US$0.01 of AI balance. The minimum redemption is 5 CR, and decimals are allowed above it. |
| **4. Run models** | Use `/play` for a streaming chat with per-reply token and cost counts, or call the API with a personal key from `/keys`. Both draw from the same balance. |

### Use the API

The endpoint is OpenAI-compatible. Requests are forwarded as sent, including streaming, tools and image parts, so the official OpenAI SDKs work after you change the base URL.

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.runlode.xyz/v1", api_key="YOUR_RUNLODE_KEY")

model = client.models.list().data[0].id  # or pick one from GET /v1/models
reply = client.chat.completions.create(
    model=model,
    messages=[{"role": "user", "content": "Explain proof-of-work in two sentences."}],
)
print(reply.choices[0].message.content)
```

More runnable snippets for curl, Python and JavaScript are in [**runlode-examples**](https://github.com/runlode/runlode-examples).

### Terminal commands

`/mine` · `/wallet` · `/play` · `/models` · `/keys` · `/usage` · `/leaderboard` · `/help`

### Good to know

- Mining stops when the tab is hidden, and it never runs until you press Start.
- Credits are offchain and internal to Runlode. Redemption into a project token is planned, not live.
- Keep API keys on your server. Never put them in browser code or a public repository.

<sub>runlode.xyz · @RunlodeAI on X</sub>
