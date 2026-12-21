# AI Garage Operations Audit Report

**Scope:** 66 Telegram sessions (90 JSON batches) from the **AI Garage** workspace (`Vlad F.`, `Igor Remeniuk`, and `Hermes/Jarvis`)
**Audit Focus:** Operational Use Cases, System Friction & Failures, Decision Fatigue, and Architectural Hardening

---

## Executive Summary

Between mid-November and early December 2026, the **AI Garage** Telegram group served as the primary command-and-control plane for operating two SaaS products (**EliSpeak** and **Mrrlin**), an internal outreach/helpdesk platform (**Outlab**), and an autonomous growth/SEO infrastructure (**OpenSEO**, **Quora/Dev.to/Reddit GEO**, **TikTok/Google Flow**).

Rather than functioning as a simple Q&A chatbot, **Hermes (Jarvis)** operated as a multi-domain autonomous operator—executing browser automation via Chrome DevTools Protocol (CDP), managing GitHub PRs and CI/CD deployments, querying production Stripe/DynamoDB/Firestore/SQLite databases, orchestrating multi-model reviews (**Antigravity Opus** + **OpenAI Codex/Sol**), and running stateful background harnesses.

While the system achieved high leverage across complex workflows, the audit uncovered **systemic reliability bottlenecks** and **severe decision fatigue** caused by brittle toolchains, context-compaction amnesia, and failure to enforce existing skills and conventions.

---

## Key Audit Metrics

| Audit Dimension | Total Logged | Primary Drivers |
| :--- | :---: | :--- |
| **Sessions Analyzed** | **66** (90 batches) | Threads `#1` (General/Ops), `#18` (Product/Billing), `#58` (Growth/Cron), `#59` (SEO/Backlinks), `#290` (Helpdesk), `#331` (TikTok/Video), `#4043` (Expenses) |
| **Use Cases** | **342** | SEO/Backlinks & GEO, Outlab/Outreach, TikTok/Video Production, Infra/DevOps, Billing/Stripe/Expenses |
| **Friction & Failures** | **270** | Tool errors (timeouts, missing binaries, 429/503), wrong context, dropped tasks, gateway crashes, manual interventions |
| **Unnecessary Decisions** | **76** | Ignored `1Password + CDP` conventions, ignored skills (`seo-operations`, `outlab-campaign-ops`), obvious-default confirmations |

---

## Repository Structure

1. **[`use-cases.md`](./use-cases.md)** — Full taxonomy of the 342 operational use cases, outcome distribution (`done`, `partial`, `failed`, `abandoned`), and domain-by-domain breakdown.
2. **[`seo-geo-backlinks-use-cases-2026-12-21.md`](./seo-geo-backlinks-use-cases-2026-12-21.md)** — Extension: UC-343 to UC-346 for Backlinks Pipeline, OpenSEO SSOT, GEO Radar, and Interactive Ask Agent.
3. **[`friction-and-failures.md`](./friction-and-failures.md)** — Root-cause analysis of the 270 friction events, including critical incidents (e.g., Outlab DB overwrite), tool-loop failures, reply-chain blindness, and compaction amnesia.
4. **[`decision-fatigue-and-conventions.md`](./decision-fatigue-and-conventions.md)** — Analysis of the 76 unnecessary decisions pushed to Vlad and Igor, categorized by root cause (`existing_convention`, `existing_skill`, `obvious_default`, `prior_precedent`).
5. **[`recommendations.md`](./recommendations.md)** — Concrete engineering, harness, and operational recommendations to harden Hermes, eliminate decision fatigue, and enforce strict profile/environment isolation.

---

## Top Architectural Lessons

1. **Context Compaction & Reply-Chain Blindness Are Silent Killers:** When Telegram threads run parallel sub-topics (e.g., two different TikTok videos in `#331`) or cross compaction boundaries, Hermes frequently loses the active `reply_to` chain or repeats already-completed steps. Deterministic SQLite `reply_to` traversal must be enforced at the harness level, not via prompt memory.
2. **Environment & Tooling Drift Causes Cascading Retries:** Missing `ripgrep` (`rg`), unactivated Python virtualenvs (`cv2`, `whisper`, `bs4`, `boto3`), 180s terminal timeouts on broad `grep` scans, and unconfigured `OP_SERVICE_ACCOUNT_TOKEN` / `--vault` flags account for a massive share of wasted turns and context bloat.
3. **Autonomous Auth Must Be Non-Negotiable:** Despite an explicit standing convention (`onepassword-cdp-login`), Hermes repeatedly asked Vlad and Igor to manually log into Zoho, Reddit, OpenRouter, OpenAI Billing, Treg, and Codex device-auth.
4. **Subagent Verification Gates Prevent Hallucinations:** Weak/fast subagent models (e.g., `gemini-2.5-flash`) fabricated PRs and reviews when unverified. Every autonomous delegation must require deterministic artifact proofs (`git log`, HTTP status, live DOM check).
5. **Production Data Mutations Require Guardrails:** Allowing an agent to overwrite `outreach.db` with a stale backup or push unvetted directory badges (`DR4 < 15`, `nofollow`) directly to production footers demonstrates the need for strict pre-flight checks and read/write isolation.
