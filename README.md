# SOPscribe 📘

**Screenshots in → a publishable SOP out.**

SOPscribe is a tiny open-source AI app that turns an ordered set of screenshots into a written standard operating procedure: title, overview, prerequisites, numbered steps (with screenshot references), FAQ and troubleshooting. Copy it as Markdown, download `.md`, or publish it to your help center / Confluence / Notion.

- **Hosted app (use it now):** https://aiapi-pro.com/apps/sopscribe/
- **All NovAI apps:** https://aiapi-pro.com/apps/
- **License:** MIT · **BYOK** (bring your own API key) · **single HTML file**, no build step, no SOPscribe server.

![SOPscribe turning screenshots into a step-by-step SOP](docs/screenshot-sop.png)

## Why

Every team has processes that live in someone's head: onboarding a teammate, inviting a client, configuring a workspace, publishing a page. Writing them down properly takes an hour, so nobody does it — and the next person asks in Slack. SOPscribe takes the screenshots you already have (or grab with `Win+Shift+S` / `Cmd+Shift+4`) and produces a structured first draft in the audience's language, with the steps mapped to the screenshots you supplied.

## Features

- **Ordered screenshots**: paste (`Ctrl+V`), drag & drop, or pick up to **8** images; reorder with ↑/↓ and remove with ×.
- **Audience presets**: new team members (onboarding), customers (help center), internal ops/support, general public (how-to).
- **Structured output**: title, 1–2 sentence overview, prerequisites, numbered steps (title + instruction + optional tip + screenshot reference), FAQ, troubleshooting, notes, confidence.
- **Click a screenshot reference** in the result to preview the matching screenshot inline.
- **Exports**: Copy Markdown · Download `.md` · Copy JSON.
- **Model choice**: `glm-5.4` (default, vision + strong reasoning), `qwen4-max` (strongest vision), `deepseek-v4-flash-vision` (cheapest), or any OpenAI-compatible vision model.
- **Privacy**: key and screenshots stay in your browser; requests go directly to the API base URL you configure — no SOPscribe backend.

## Quick start

1. Open the hosted app: **https://aiapi-pro.com/apps/sopscribe/**
2. First time: open **API settings** and paste your API key — free NovAI key with $2 credit at https://aiapi-pro.com/register (no card); any OpenAI-compatible key works.
3. Paste / drop the screenshots **in the order of the process** (reorder with ↑↓).
4. Optionally add a process name, audience and one-line context; click **Write the SOP →**.
5. Copy Markdown or download `.md`; replace or attach the real screenshots where the steps reference them.

A 4–6 screenshot SOP on GLM-5.4 typically costs a few cents; on DeepSeek V4 Flash Vision less than a cent.

### Model notes

| Model | Input / 1M | Output / 1M | Best for |
|---|---|---|---|
| `glm-5.4` (default) | $1.25 | $4.00 | Vision + strong reasoning, good default |
| `qwen4-max` | $1.425 | $4.275 | Most accurate visual reading (dense UI) |
| `deepseek-v4-flash-vision` | $0.308 | $1.231 | Cheapest, simple UIs |

Prices are NovAI list prices (0% platform markup) — see https://aiapi-pro.com/pricing.

## What it will not do

- It writes the **text**; your original screenshots are not embedded automatically — the Markdown references `Screenshot N`, and the app lets you preview which image that is. Add/attach the images in your help center manually.
- It will not invent menu names or settings it cannot see; unclear details are marked `(verify)`.
- It is a **draft**. A human should read the steps once against the real product before publishing.
- It does not connect to Confluence/Notion/Intercom APIs (Pro roadmap: export presets).

## Self-host

Single static file:

```bash
git clone https://github.com/vvvvking/sopscribe.git
cd sopscribe
python -m http.server 8080
# open http://localhost:8080
```

Or drop `index.html` on any static host / internal wiki. The browser calls the API directly, so the API must allow cross-origin requests (NovAI's `/v1` does).

## Pricing

| Plan | Price | What you get |
|---|---|---|
| **Open source** | **$0** forever | Full app, up to 8 screenshots, BYOK, self-host; pay only your API provider |
| **Pro** | **$12 / month** | Up to 30 screenshots per SOP, managed mode (no key setup), brand header/footer + export presets (Intercom, Confluence, Notion), priority email support (24h) |
| **Self-host** | $0 + your infra | Clone, fork, embed under MIT |

To subscribe to Pro or ask a question: **support@aiapi-pro.com** (online subscription checkout is being finalized).

## Roadmap

- Export presets (Intercom article, Confluence page, Notion blocks)
- Team style guide / terminology glossary
- Embed screenshots directly into the exported `.md`
- Video/GIF input (frame sampling)

## Contributing

Issues and PRs welcome. Keep it a single HTML file unless there is a strong reason not to.

## License

MIT — see [LICENSE](LICENSE). Built by [NovAI](https://aiapi-pro.com).
