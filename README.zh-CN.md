# 2026 国内开通与订阅 Google AI Pro（Gemini Pro）/ ChatGPT Plus / Pro / Grok 实测避坑指南

> **最后核验日期：2026 年 12 月 9 日** · 在线阅读版（GitHub Pages）：**[https://suzhe-ai.github.io/ai-dev-setup-guide/](https://suzhe-ai.github.io/ai-dev-setup-guide/)** · [English README](README.md) · [实时官网目录 (suzhe.ai/catalog)](https://suzhe.ai/catalog)

本手册由 **[苏哲AI (SuZhe AI)](https://suzhe.ai/opensource)** 开源维护（同步维护 [`suzhe-ui`](https://github.com/suzhe-ai/suzhe-ui) 与 [`suzhe-graphite`](https://github.com/suzhe-ai/suzhe-graphite)），面向中国大陆与海外开发者整理 2026 年主流 AI 会员的**官方新命名对照、免密码自助开通方式、公开价格与质保边界、高频报错排查**。

> 声明：OpenAI、ChatGPT、Google、Gemini、Google AI Pro、Anthropic、Claude、xAI、Grok 等商标归各自权利人所有。`suzhe.ai` 为独立第三方数字订阅服务与开发工具站点，与上述官方机构无隶属或官方授权关系；有条件使用海外合规双币信用卡或官方 Apple 内购的用户始终建议优先考虑官方直付渠道。

---

## 一、2026 核心档位公开价格与开通方式对照（2026-12-09 核验）

| 订阅方案（含 2026 官方新名） | 官方直付参考价 | 苏哲AI 公开参考价（实时见官网） | 交付与开通方式 | 售后与质保边界 | 详细专题 |
| --- | --- | --- | --- | --- | --- |
| **Google AI Pro（原 Gemini Pro）3 个月** | `$19.99/月` | **¥11（3 个月 CDK）** | 自动发 CDK，在激活页免密码充进自己 Google 号 | 保激活成功；开通前须查 4 项账号条件 | [Google AI Pro 完整指南](docs/zh-CN/google-ai-pro-gemini-guide-2026.md) · [官网](https://suzhe.ai/gemini-pro) |
| **Google AI Ultra（Gemini Ultra 20x）** | `$99.99+/月` | **¥499/月**（按补货开放） | 个人独享席位 | 明确标注 7 天质保 | [Pro vs Ultra 对比](https://suzhe.ai/gemini-pro-vs-ultra) |
| **ChatGPT Business 席位** | `$25–30/月` | **¥65** | 免密码发邀入座，独立账号使用 | 官网明示售后规则 | [代充对比](https://suzhe.ai/chatgpt-daichong) |
| **ChatGPT Plus（1 个月）** | `$20/月` | **¥119（CDK）** | 自动发 CDK，激活页免密码直充原号 | 质保 1 个月，掉订阅按剩余天数退差价，不保违规封号 | [ChatGPT Plus/Pro 指南](docs/zh-CN/chatgpt-plus-pro-recharge-guide-2026.md) · [官网](https://suzhe.ai/chatgpt-plus) |
| **ChatGPT Pro 10X / 20X / 50X** | `$100–200+/月` | **¥675 / ¥1070 / ¥3200** | 自动发 CDK，激活页免密码直充原号 | 质保 1 个月，掉订阅按剩余天数退差价 | [Plus vs Pro 对比](https://suzhe.ai/chatgpt-plus-vs-pro) |
| **Grok Plus / Premium / Super / Ultra** | `$8–100+/月` | **¥130 / ¥230 / ¥720 / ¥1400** | 自动发 CDK 核销 | 官网商品页明示 | [Claude / Grok 指南](https://suzhe.ai/claude-grok-guide) |
| **Codex $100 Credits 账号** | `$100` 额度 | **¥110** | 独立额度账号交付 | 详见商品页 | [Codex 额度指南](https://suzhe.ai/codex-credits-guide) |
| **Muse AI 1B Tokens / 邀请助力** | — | **¥9 / ¥0.49（助力现货）** | 独立号 / 自助助力 CDK | 详见商品页 | [Muse AI 指南](https://suzhe.ai/muse-ai) |

> 以上价格均同步自公开机器可读目录 [`https://suzhe.ai/ai-catalog.json`](https://suzhe.ai/ai-catalog.json)（支持支付宝、微信与全球 USDT BEP20 自动结算，免注册直接查单）。

---

## 二、2026 必看：区分官方新名与 6 条避坑红线

1. **认清 2026 官方更名**：Google 已将原 Gemini Advanced / Gemini Pro 付费计划正式更名为 **Google AI Pro**，高阶档位为 **Google AI Ultra**；比价和查阅文档时建议同时核对新旧名称。
2. **绝不交出账号密码**：无论选择哪家平台，都不要把 Google / OpenAI 常用主号的账号密码发给陌生客服。
3. **警惕过时高价与低价拼车陷阱**：传统人工代充常把 Google AI Pro 报到 ¥190–220/月，而部分几十元所谓“独享号”实为多人合租，极易隐私泄露与批量封号。
4. **先看清质保边界再下单**：区分“订阅掉线按天退差价”与“账号封禁免责”，不要轻信“永久质保”“100% 不封号”等夸大承诺。
5. **开通 Google AI Pro（Gemini Pro）前先做 4 步账号预检**：① 无在期 Google One / AI 订阅；② 未处于他人 Google 家庭组（注意 12 个月冷却限制）；③ 关闭 `pay.google.com` 历史跨区付款资料；④ 曾掉过同类促销订阅的账号无法二次开通。
6. **区分独立开发工具与商业服务**：本组织免费开源工具（本地 2FA [`suzhe.ai/2fa`](https://suzhe.ai/2fa)、免费临时邮箱 [`suzhe.ai/mail`](https://suzhe.ai/mail)、Codex 修复 [`suzhe.ai/gptfix`](https://suzhe.ai/gptfix)）及 GitHub 开源项目均可零门槛独立使用。

---

## 三、专题深入文档

- [2026-12 GPT-6.3 Astra、Meet Skydive、ChatGPT/Codex 合并共用池与 Dotmail 实战指南（HTML）](https://suzhe-ai.github.io/ai-dev-setup-guide/gpt-6-3-astra-skydive-guide.html) · [官网专题](https://suzhe.ai/gpt-6-3-astra) · [Skydive](https://suzhe.ai/chatgpt-skydive) · [共用池预算](https://suzhe.ai/chatgpt-codex-shared-pool) · [Dotmail](https://suzhe.ai/chatgpt-dotmail)
- [2026 Google AI Pro（Gemini Pro）与 Google AI Ultra 国内开通、4 步预检与价格对比](docs/zh-CN/google-ai-pro-gemini-guide-2026.md)
- [2026 ChatGPT Plus / Pro（10X/20X/50X）免密码开通、质保边界与 Codex 排障](docs/zh-CN/chatgpt-plus-pro-recharge-guide-2026.md)
- [OpenAI Codex `Reconnecting... 1/5` & Quota Troubleshooting (EN)](docs/codex-reconnecting.md)
- [Google Gemini Activation Pre-Check (EN)](docs/gemini-activation-checklist.md)
- [Stripe `Card Declined` & 2026 Full Comparison Matrix (EN)](docs/stripe-and-2026-matrix.md)

---

## 四、免费开发者工具与开源生态

- **[`suzhe-ai/suzhe-ui`](https://github.com/suzhe-ai/suzhe-ui)**（Apache-2.0）— 苹果风极简网页设计 Claude Skill，定义商业/编辑双版式与全端性能约束。
- **[`suzhe-ai/suzhe-graphite`](https://github.com/suzhe-ai/suzhe-graphite)**（Apache-2.0）— Google Antigravity 暗色主题与渲染性能优化补丁。
- **[`suzhe-ai/suzhe-graphite-codex`](https://github.com/suzhe-ai/suzhe-graphite-codex)**（Apache-2.0）— OpenAI Codex Desktop 中性石墨灰视觉层、ClearType 字体调优与 +59% 滚动帧率优化。
- **[在线本地 2FA (`suzhe.ai/2fa`)](https://suzhe.ai/2fa)** — 纯浏览器 Web Crypto 本地计算 RFC 6238 6 位动态码，密钥不上传。
- **[免费 `@suzhe.ai` 邮箱 (`suzhe.ai/mail`)](https://suzhe.ai/mail)** — 快速接收测试注册验证码。
- **[代理批发与 REST API (`suzhe.ai/agent-api`)](https://suzhe.ai/agent-api)** — 永久代理 ¥29.99，支持带 `request_id` 幂等防重的自动化对接。
