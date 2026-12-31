# Codex Dual-Reset Economics, >272K 2x API Cliff & 36-Char Account ID /agent Guide (2026)

**Answer-First Summary**: Following the late-December **Codex** quota resets and **GPT-6.3 Astra** rollout, engineering teams face two non-linear cost cliffs: Plus shares a tight `5`-hour rolling window, while metered API requests above `272,000` input tokens double (`2.0x`, `$8/$40` -> `$16/$80` per 1M tokens) across the **entire request**. Backed by **1 year of continuous operation**, passwordless `36-character Account ID` activation at https://suzhe.ai/gpt (`Plus ¥119` / `Pro 10X ¥675` / `Pro 20X ¥1,070` / `Pro 50X ¥3,200`) preserves OpenAI Article 9106926 memory in 1–3 minutes, supports BSC BEP20 (`+1.0 USDT` fee buffer after `T+1`), and pairs with the `¥29.99` permanent zero-branding reseller portal & REST API at https://suzhe.ai/agent .

- Original-Account Plus & Pro Activation (1-year stable operation): https://suzhe.ai/gpt
- White-Label Reseller Portal & Idempotent REST API (`¥29.99` permanent): https://suzhe.ai/agent
- H30 Shorts Audit (`oEmbed=200` — Codex Reset, 23x Leverage & >272K Cliff): https://youtube.com/shorts/Qfv7hIyyI48
- H29 Breakdown (`oEmbed=200` — Pro Monthly Official API Credits 3 Checks): https://youtu.be/h3kNhrez-tg

---

## 1. Why >272K Input Tokens Triggers a 2.0x Full-Request Multiplier (and How Pro Credits Offset It)

1. **`>272,000` Input Token 2.0x Cliff**: Crossing `272K` input tokens doubles the rate for the **entire call** (uncached input, cached input reads, and output tokens).
2. **Ephemeral Cache Breakeven (`h* = 21.74%`)**: With `1.25x` cache write and `0.10x` cache read multipliers, hit rate must exceed `0.25 / 1.15 ≈ 21.74%` just to break even.
3. **Pro 10X / 20X / 50X Official API Credits (3 Pre-Checks — https://youtu.be/h3kNhrez-tg )**:
   - **Pro 10X (`¥675`, partner `¥650`)**: Includes `$100/mo` official Pro API Credits.
   - **Pro 20X (`¥1,070`, partner `¥1,050`)**: Includes `$200/mo` official Pro API Credits + `24h` Codex Persistent Mode.
   - **Pro 50X (`¥3,200`, partner `¥3,150`)**: Includes `$500/mo` official Pro API Credits.
   - Requires `7`-day account tenure, matching owner email, and manual organization linkage in billing settings.

| Path / Tier | Friction vs. Benchmark | Original Account (/gpt) | Partner Wholesale (/agent) | Technical & Billing Edge |
| --- | --- | --- | --- | --- |
| **ChatGPT Plus (1 mo)** | US Apple IAP `+8%–15%` tax & no Pro; VCC `15%–30%` loss | `¥119` (`36-char ID`, 1–3 min) | `¥115` (zero-branding portal) | `Log out all devices` + Art. 9106926 memory intact |
| **ChatGPT Pro 10X** | Shared `5h` pool exhaustion during Codex loops | `¥675` (`$100/mo` API Credits) | `¥650` (REST API fulfillment) | Clears `5h` window + 1-month pro-rata drop warranty |
| **ChatGPT Pro 20X** | Blocked on iOS Apple IAP; prepaid BIN declines | `¥1,070` (`$200/mo` API Credits) | `¥1,050` (below FX markup) | `24h` Codex Persistent Mode |
| **ChatGPT Pro 50X** | Metered API `>272K` `2.0x` cliff (`$16/$80`) | `¥3,200` (`$500/mo` API Credits) | `¥3,150` (studio batch tier) | Multi-repo autonomous engineering |
| **Reseller Portal (/agent)** | `$67–$497/mo` SaaS or manual marketplace markups | — | `¥29.99` permanent one-time | Zero SuZhe AI logos + idempotent REST API |

---

## 2. 4 Verifiable Original-Account Safeguards & Cross-Border BEP20 (`+1.0 USDT`) Rule

- **36-Character UUID Account ID Isolation**: Works across Windows, macOS, Linux, and mobile browsers with zero password or 2FA exposure.
- **Instant Session Revocation (`Log out all devices`)**: Clear all active sessions in `Settings -> Security` immediately after activation, and verify the active plan directly in `Billing`.
- **OpenAI Article 9106926 Continuity**: Chat History, Memory, Projects, and Custom GPTs cannot be merged across accounts; keeping the original account retains full workspace state plus a 1-month pro-rata drop refund warranty (account bans excluded).
- **BSC BEP20 (`+1.0 USDT`) Settlement Buffer**: When withdrawing from exchanges such as Nobitex (`~0.7 USDT` fee) or Wallex (`~0.8 USDT` fee) after clearing the `T+1` P2P lock, send on `BSC (BEP20)` and add `+1.0 USDT` above the invoice amount so net arrival never falls short.

---

## 3. White-Label Reseller API (`/agent`) for Studios, GGSel / FunPay & Telegram Bots

Local operators in APAC, Russia/CIS, and Iran can keep front-end settlement in their own channels (e.g., СБП / Мир / local Rial or studio invoicing) while automating fulfillment via https://suzhe.ai/agent (`¥29.99` permanent one-time license, zero SuZhe AI branding on the activation page, wholesale tiers `¥115 / ¥650 / ¥1,050 / ¥3,150`).

```bash
# Quick context hygiene to stay below the 272K 2.0x API cliff
printf "node_modules/\ndist/\nbuild/\n.next/\ncoverage/\n*.lock\n" >> .codexignore

# Clear stale env overrides causing false HTTP 429 insufficient_quota in Codex CLI
unset OPENAI_API_KEY OPENAI_BASE_URL
codex logout && codex login
```

- Direct Personal Activation: https://suzhe.ai/gpt
- White-Label Partner Portal & API: https://suzhe.ai/agent
