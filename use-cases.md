# Use Cases Taxonomy & Operational Analysis

Across **66 sessions (90 JSON batches)**, the audit cataloged **342 use cases** spanning product engineering, growth marketing, video production, customer support, and financial operations.

---

## 1. Domain Taxonomy

### A. SEO, Backlinks & GEO (`#59`, `#58`, `#1`)
The single highest-volume operational domain, focused on **EliSpeak** (`elispeak.com`) and **Mrrlin** (`mrrlin.com` / `@mrrlin-dev/mcp`).
- **Directory Submissions & Badge Lifecycle:** Automated discovery (X/Twitter, Reddit, Exa API, GitHub) and submission via Chrome CDP (`homeassistant701@gmail.com`) across dozens of AI/SaaS directories (G2, Capterra, GetApp, Software Advice, Peerlist, AlternativeTo, Kiro Powers Registry, MCP.so, Plug and Ship, Findly.tools, BetaList, ShipGrowth, FirstLook, Dofollow.Tools, etc.).
- **Footer Badge Engineering & Quality Gates:** Adding reciprocal HTML badges to `Footer.astro` (`fnnzzz/aiuxslabs`) and `baseof.html` / `index-b.html` (`fnnzzz/lang-ai`), deploying via GitHub Actions, and auditing live `dofollow` status and Ahrefs `DR4 >= 15` (removing low-quality badges like ShipNLaunch, Ftify, TheAIToolsDir, Launchype).
- **OpenSEO & Technical SEO:** Migrating and integrating OpenSEO on Cloudflare Workers/D1/R2 with Zero Trust Service Tokens, configuring IndexNow verification keys, running `run_site_audit`, and seeding 30 GEO prompts in the AI Visibility Tracker.
- **Content & On-Page Optimization:** Weekly SEO growth digests (`seo_growth_agent.py`), Polish/English blog optimizations (PRs `#596`, `#599`, `#608`), and multi-provider reviews.
- **GEO Publishing Engines:** Automated Quora (`elispeak-quora-geo-publisher`) and Dev.to/Reddit (`geo-devto-reddit-engine`) pipelines with Answer Capsule formatting and auto-pivot/kill analyzers.

### B. Outreach, Outlab & CRM (`#1`, `#58`, `#290`)
End-to-end management of cold outreach, sales recruiting, and helpdesk operations.
- **Campaign Orchestration:** Creating, configuring, and activating Outlab campaigns (`cmp_robota_closer_ua`, `cmp_elispeak_tutors_partner_v1`, `cmp_b2b_startups_cpa30_v1`, `cmp_elispeak_cold_promoting`, `cmp_e32c4zamu4qj`).
- **Lead Sourcing & Enrichment (`lead-hunter-rotator`):** Building a multi-tier lead sourcing skill rotating Google SSO accounts (`HA`, `Ira`, `Lyuba`) across Treg.to, Exa, Apify, and Crustdata, with strict anti-RF/RB company filtering and ICP filtering.
- **Mailbox & Deliverability Ops:** Autonomous Zoho Mail Admin alias creation (`oliver@getmrrlin.com`, `dmarc@elispeak.com`), SMTP/IMAP verification, multi-account Gmail warmup via CDP, and `ukr.net` hard-bounce recovery (obfuscating links with spaces).
- **Helpdesk & Reply Triage:** Replacing brittle regex inbound filters with LLM classification, filtering out Stripe receipt spam and `trylaunch.ai` alert loops, handling sticker-based lead closures (`❌`), and sending Harvey Specter-style sales follow-ups.

### C. TikTok & Generative Video Production (`#331`, `#59`)
High-touch creative pipeline combining local FFmpeg/Whisper processing with browser-driven generative AI.
- **Batch Post-Production:** Pulling raw clips from Google Drive subfolders (`taxi_driver`, `16-nov-tt`, `new-video`), transcribing via Whisper, matching `episodes.json`, rendering branded `THEY SAID -> IT MEANS` / `Elispeak TikTok Outro v2` cards (1080x1920 @ 30fps), and generating English captions/hashtags (`tiktok-video` skill).
- **Generative Editing (Google Flow / Omni 1.1 Flash / Veo):** Fixing AI pronunciation errors (`"to"` vs `"TIO"`), removing unwanted iPhone frame mockups, swapping characters/faces, generating new scenes from TikTok/X viral references, syncing music (`"Voyage, Voyage"`), and rendering glassmorphism text overlays.
- **CRO & Funnel Audits:** Auditing `@elispeakcom` TikTok bio/link conversion with Sol 6.1 (reaching 93/100 consensus) and checking DynamoDB/Stripe attribution.

### D. Billing, Stripe, RevenueCat & Expenses (`#18`, `#290`, `#4043`, `#1`, `#58`)
- **Customer Billing & Refunds:** Triaging Stripe invoices, courtesy coupons, webhook delivery failures (`api.mrrlin.com`), and RevenueCat trial/subscription lookups; executing refunds and sending localized (German/English) support replies from `support@elispeak.com`.
- **Promotional Campaigns:** End-to-end Black Friday campaign (`$19/yr` live Stripe price, `/special?offer=black-friday` magic-token landing page, bilingual email template, Firestore segmentation, idempotent GitHub Actions dispatch to 7,103 users).
- **Expense Tracking & Payments:** Updating declined payment cards in Zoho Store via 1Password + CDP, logging SaaS expenses (OpenRouter, Resend, Supabase Pro, Zoho Mail) into Google Sheets (`Finance AIUXSolutions`), and building the `expenses` skill (`expenses.aiuxslabs.com`) to digitize banking screenshots.

### E. Infrastructure, DevOps, MCP & Autonomous Harnesses (`#1`, `#59`, `#18`)
- **MCP & Service Deployment:** Setting up `@mrrlin-dev/mcp` HTTP/SSE transport on port `8793` via PM2 (`mrrlin-task-routing`), deploying `eli-board-dashboard` behind Cloudflare Tunnel & Zero Trust Access (`digger.aiuxslabs.com`), and enabling Cloudflare Search for Agents across 6 domains.
- **Stateful Autonomous Harnesses:** Building and maintaining the 48-hour EliSpeak MRR Growth Consultant (`sprint.db`, `sprint.py`, 4 cron jobs) and managing the `elispeak-creator-partnerships` board (`BOARD.md`, `BRIEF.md`, `scripts/relay.py`, escalation triage).
- **Multi-Model Consensus & Code Review:** Running independent reviews via Antigravity Opus and OpenAI Codex (`Sol`) before merging PRs.

---

## 2. Outcome Distribution & Patterns

| Outcome | Characteristics & Root Causes |
| :--- | :--- |
| **`done`** | Single-turn or well-scoped tasks with clear CLI/API paths (Stripe lookups, PR merges, cron scheduling, Zoho alias creation, single video edits, Outlab reply queuing). |
| **`partial`** | Long-running browser automation (directory batches hitting daily quotas, CAPTCHAs, or CDP hangs), multi-step research interrupted by 180s timeouts or context compaction, and background tasks awaiting external verification. |
| **`failed`** | Vision API outages (`429`/`503`) blocking screenshot analysis, gateway/model crashes without retry, `Outlab` DB overwrite incident, and ignored messages during concurrent PR work. |
| **`abandoned`** | Tasks superseded by newer user requests after a gateway shutdown, ambiguous confirmations (`"робимо!"` with two open proposals), or context switches in fast-moving chats. |
