# OpenAI Codex `Reconnecting... 1/5` & Quota Reset Troubleshooting (2026)

> Bilingual engineering reference by [SuZhe AI](https://suzhe.ai/en/opensource) · Full live guide: [中文 (/gptfix)](https://suzhe.ai/gptfix) · [English (/en/gptfix)](https://suzhe.ai/en/gptfix) · [Русский (/ru/gptfix)](https://suzhe.ai/ru/gptfix)

## 1. Why Codex Loops on `Reconnecting... 1/5`

When `chatgpt.com` opens normally in the browser but Codex CLI / IDE freezes during multi-file diffs:

1. **Split Proxy Routing**: Authentication (`auth.openai.com`) and streaming API endpoints (`api.openai.com` / `chatgpt.com`) exit through different IPs, breaking SSE session validation.
2. **Packet Loss / Idle Timeouts**: Load-balanced or high-jitter proxy groups drop persistent SSE streams mid-generation.
3. **Stale Local Session Cache**: Expired local Codex CLI/IDE auth tokens retry indefinitely until cleared.
4. **5-Hour Rolling Quota Caps**: Repeated retries during a rolling cooldown can mimic connection drops.

## 2. Verified 3-Step Fix

1. Pin `api.openai.com`, `chatgpt.com`, and `auth.openai.com` to **one consistent low-loss route** (US-West / Japan / Singapore), with random load-balancing disabled.
2. Sign out of Codex CLI/IDE, clear stale local auth cache, and re-authenticate cleanly.
3. Check your rolling 5-hour and weekly quota window rules: [Codex Quota Guide (/en/codex-quota)](https://suzhe.ai/en/codex-quota) · [中文 (/codex-quota)](https://suzhe.ai/codex-quota).

## 3. Scaling Codex Quota Without Overpaying

| Tier / Option | Best For | Live Pricing & Details |
| --- | --- | --- |
| **Codex $100 Credits Account** | Concentrated refactors & low-cost heavy Codex sprints | [Codex Credits Guide (/en/codex-credits-guide)](https://suzhe.ai/en/codex-credits-guide) |
| **ChatGPT Plus (1-Month CDK)** | Daily chat, memory & light Codex on own account | [ChatGPT Plus Guide (/en/chatgpt-plus)](https://suzhe.ai/en/chatgpt-plus) |
| **ChatGPT Pro 10X / 20X (1-Month CDK)** | Full-time engineering & continuous Codex CLI | [Plus vs Pro Comparison (/en/chatgpt-plus-vs-pro)](https://suzhe.ai/en/chatgpt-plus-vs-pro) |
