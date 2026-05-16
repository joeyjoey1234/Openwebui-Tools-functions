<p align="center">
  <img src="https://img.shields.io/badge/OpenWebUI-Tools%20%26%20Functions-blue?style=for-the-badge&logo=openwebui" alt="OpenWebUI Tools & Functions">
</p>

<h1 align="center">OpenWebUI Tools & Functions</h1>

<p align="center">
  A curated collection of <b>Functions</b> and <b>Tools</b> for <a href="https://github.com/open-webui/open-webui">OpenWebUI</a> — all powered by <a href="https://openrouter.ai">OpenRouter</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/total-4%20items-6c5ce7?style=flat-square" alt="4 items">
  <img src="https://img.shields.io/badge/functions-2-00b894?style=flat-square" alt="2 functions">
  <img src="https://img.shields.io/badge/tools-2-fdcb6e?style=flat-square" alt="2 tools">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT">
</p>

---

## Contents

| Type | Name | Description |
|------|------|-------------|
| Pipe | [**DeepSeek V4 via OpenRouter**](#deepseek-v4-via-openrouter) | Streaming pipe with reasoning_content fix, auto-continue, cost tracking |
| Action | [**Clarify & Retry**](#clarify--retry-openrouter) | Intelligent clarifying questions before chat generation |
| Tool | [**Expert Panel**](#expert-panel) | Query GPT, Claude & Gemini simultaneously |
| Tool | [**Fetch URL Alternative**](#fetch-url-alternative) | Bypass bot detection and fetch blocked pages |

---

## Functions

### DeepSeek V4 via OpenRouter

> **Type:** Pipe | **Version:** 4.0.0 | **File:** `Functions/deepseek_v4_via_openrouter.json`

Full-featured streaming pipe for **DeepSeek V4 Pro / Flash** via OpenRouter. Handles `reasoning_content` round-tripping so multi-turn tool calls actually work. Wraps each turn's thinking in blocks that survive OpenWebUI's chat history and get re-injected on the next API call.

**Features:**
- Real-time streaming with thinking tokens displayed as they generate
- Auto-continue on truncation — when DeepSeek hits output limit, continues automatically
- Cost estimation — shows estimated $ cost alongside token counts
- Code fence repair — auto-closes broken markdown code blocks in streaming
- Token usage display (prompt, completion, total, cache)
- OpenRouter provider pinning with fallback control
- Thinking display toggle (show/hide reasoning in chat)
- Debug logging for troubleshooting
- Optional native DeepSeek API mode (bypasses OpenRouter)

**Requires:** OpenRouter API key (`OPENROUTER_API_KEY`) in Valve settings.

---

### Clarify & Retry (OpenRouter)

> **Type:** Action | **Version:** 5.0.0 | **File:** `Functions/clarify_retry_openrouter.json`

Uses an LLM via OpenRouter to generate intelligent clarifying questions before your main chat model responds. Posts questions in chat, you answer naturally, then click **"Done Clarifying"** — the chat model continues with full context of your clarifications.

**How it works:**
1. You type a question or request
2. The action generates clarifying questions (configurable count, default 3)
3. You answer naturally in the chat
4. Click "Done Clarifying" — the model responds with full context

**Valves (configurable in OpenWebUI):**
- `openrouter_api_key` — Your OpenRouter API key
- `openrouter_model` — Model for generating questions (default: `openai/gpt-5-mini`)
- `num_questions` — Number of clarifying questions (default: 3)

**Requires:** `requests` (Python package) + OpenRouter API key.

---

## Tools

### Expert Panel

> **Version:** 2.0.0 | **File:** `Tools/expert_panel-export.json`

Query **multiple frontier LLMs simultaneously** via OpenRouter. A single API key gives you access to GPT, Claude, Gemini, and more — getting multiple expert perspectives in one go. Great alternative to web search for complex reasoning tasks.

**Default Expert Models:**

| Provider | Default Model | Pricing (per 1M tokens) |
|----------|--------------|--------------------------|
| OpenAI | `openai/gpt-5-mini` | $0.25 / $2.00 |
| Anthropic | `anthropic/claude-3-5-haiku` | $0.25 / $1.25 |
| Google | `google/gemini-2.0-flash-001` | FREE / $0.15-$0.60 |

**Example queries:**
- *"What are the latest treatments for type 2 diabetes?"*
- *"Review this code for potential bugs: [paste code]"*
- *"Ask Claude and GPT about the economic outlook"* (with `providers="anthropic,openai"`)

**Requires:** `openai` (Python package) + OpenRouter API key.

---

### Fetch URL Alternative

> **Version:** 1.1.1 | **File:** `Tools/tool-fetch_url_alternative.json`

Advanced URL fetching tool that **bypasses bot detection** using TLS fingerprint impersonation, HTTP/2, and smart content extraction. Use this when the native Fetch URL tool fails.

**When to use:**
- Native Fetch URL returns "Access Denied" or "Blocked"
- Native Fetch URL returns Cloudflare challenges
- Native Fetch URL returns empty content from JavaScript-heavy sites

**Multiple strategies (auto-fallback):**
1. `curl_cffi` — TLS fingerprint impersonation (Chrome 120)
2. `httpx` — HTTP/2 with browser-mimicking headers
3. `urllib` — Standard library fallback

**Content extraction layers:**
- `trafilatura` — Best for articles and news content (preferred)
- `readability-lxml` — Best for general web pages
- `html.parser` — Standard library fallback

**Usage:** `fetch_url_bypass("https://example.com")` or `fetch_multiple_bypass("https://site1.com, https://site2.com")`

**Requires:** `curl_cffi`, `trafilatura`, `httpx[http2]`, `readability-lxml` (all Python packages).

---

## Installation

1. Open **OpenWebUI** -> **Workspace** -> **Functions**
2. Click **+ New Function** (for Functions) or import under **Tools**
3. Paste the contents of the `.json` file and click **Save**
4. Configure the **Valve** settings (OpenRouter API key required for most)
5. Enable the function/tool and start using it

### Python Dependencies

```bash
# Fetch URL Alternative
pip install curl_cffi trafilatura "httpx[http2]" readability-lxml

# Expert Panel
pip install openai

# Clarify & Retry
pip install requests
```

---

## API Keys

All functions and tools use **OpenRouter** — a single API key gives access to all models. Get yours at [openrouter.ai/keys](https://openrouter.ai/keys).

Set the key in each function's **Valve** settings in OpenWebUI.

---

## License

MIT — see individual files for details.
