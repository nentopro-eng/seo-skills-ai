---
name: seo-robots-ai
description: "AI bot crawler budget and permissions manager. Configures robots.txt to grant access to citation-capable AI search crawlers (GPTBot, ClaudeBot, Google-Extended) while blocking aggressive scrapers."
license: MIT
metadata:
  author: SEO Skills AI
  version: "1.2.0"
---

# AI Bot Crawler Permissions & Budget Manager

Configures `robots.txt` and HTTP response headers to optimize AI engine citations while protecting proprietary infrastructure from scraping attacks.

---

## 🤖 AI Crawler Policy Matrix

| Crawler Name | Operating Entity | Policy | Rationale |
| :--- | :--- | :--- | :--- |
| **`GPTBot`** | OpenAI (ChatGPT Search) | ✅ **Allow** | [OpenAI GPTBot Docs](https://platform.openai.com/docs/gptbot) - Powers live ChatGPT web citations and search grounding. |
| **`ClaudeBot` / `Anthropic-ai`** | Anthropic (Claude) | ✅ **Allow** | [Anthropic Crawlers Docs](https://support.anthropic.com/en/articles/8896518-about-claudebot-and-anthropic-ai) - Powers Claude search grounding and web browsing. |
| **`Google-Extended`** | Google (Gemini / Overviews) | ✅ **Allow** | [Google-Extended Docs](https://support.google.com/websearch/answer/10621163) - Enables inclusion in Google AI Overviews and Gemini citations. |
| **`Applebot-Extended`** | Apple (Apple Intelligence) | ✅ **Allow** | [Applebot-Extended Docs](https://support.apple.com/en-us/119881) - Enables citations in Siri and Apple Search features. |
| **`PerplexityBot`** | Perplexity AI | ✅ **Allow** | [PerplexityBot Docs](https://docs.perplexity.ai/guides/perplexitybot) - Powers real-time search citations and AI Overviews. |
| **`OAI-SearchBot`** | OpenAI (Search Features) | ✅ **Allow** | [OpenAI OAI-SearchBot Docs](https://platform.openai.com/docs/plugins/bot) - Powers dedicated OpenAI search indexing. |
| **`Bytespider`** | ByteDance (TikTok) | ❌ **Disallow** | Aggressive, high-frequency crawl patterns that exhaust server resources. |
| **`CCBot`** | Common Crawl | ❌ **Disallow / Rate-Limit** | Bulk unlicensed scraping without search citation benefits. |
| **`PetalBot`** | Huawei | ❌ **Disallow** | High crawl frequency with minimal search referral volume. |

---

## 📋 Recommended `robots.txt` Snippet

```
User-agent: *
Allow: /

# Sitemaps
Sitemap: https://example.com/sitemap-index.xml

# AI Citations Permitted
User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Applebot-Extended
Allow: /

User-agent: OAI-SearchBot
Allow: /

# Scrapers Blocked
User-agent: Bytespider
Disallow: /

User-agent: CCBot
Disallow: /
```
