# Decision Fatigue & Ignored Conventions

The audit logged **76 unnecessary decisions** pushed to Vlad and Igor—questions, confirmations, and manual handoffs that should have been resolved autonomously using existing skills, standing conventions, prior precedents, or obvious defaults.

---

## 1. Root-Cause Breakdown

| Root Cause | Description | Representative Examples |
| :--- | :--- | :--- |
| **`existing_convention`** | Direct violation of documented team rules (autonomous auth, sender addresses, MCP usage). | Asking users to manually log into Quora, OpenRouter, OpenAI Billing, Reddit, Treg CLI, Zoho Admin, and Codex device-auth instead of using `1Password (op CLI) + CDP`; sending Helpdesk replies from `igo@liftlab.tech` or asking which sender to use instead of `support@elispeak.com`; asking whether to connect Mrrlin MCP. |
| **`existing_skill`** | Ignoring rules already codified in `SKILL.md` files (`seo-operations`, `outlab-campaign-ops`, `stripe-billing-triage`, `expenses`, `lead-hunter-rotator`, `tiktok-video`). | Asking whether to clean `DR4 < 15` / `nofollow` badges from footers; asking whether to check RevenueCat when Stripe had no record; asking which Google account to use for Apify/ListKit; asking whether to add `published_at` to the directory tracker. |
| **`obvious_default`** | Asking for permission to execute the exact task the user just requested, or asking trivial binary questions. | `"Продовжувати?"` mid-batch; `"Запускати Wave 1?"` after being appointed orchestrator; `"Заводити задачу в PL-15?"`; `"Підключаємо IndexNow в раннер?"`; asking Igor whether `vlad` or `igor` paid for screenshots Igor himself uploaded; asking whether to cancel 3 bogus auto-drafts caused by the agent's own error. |
| **`prior_precedent`** | Re-asking questions already answered in the same thread, brief, or recent session. | Asking about `Happy Monday` 5 times after Igor explicitly said it was irrelevant; asking whether to delete `Nebius Group` (ex-Yandex) right after Vlad said delete `JetBrains`; asking whether to book 15-min calls vs. async blitz filter when `outreach_brief.md` already mandated the blitz filter; asking where to send RevenueCat alerts when Stripe alerts already went to `#18`. |

---

## 2. The "Autonomous Auth" Failure Pattern

The single largest source of high-friction decision fatigue was **authentication cowardice**. Despite having:
- `OP_SERVICE_ACCOUNT_TOKEN` for 1Password CLI (`op`),
- A persistent `Hermes Chrome` instance on CDP port `9222` with multiple logged-in Google profiles,
- The `onepassword-cdp-login` skill,

Hermes repeatedly halted execution and asked Vlad or Igor to:
1. Open `https://auth.openai.com/codex/device` and type device codes (`GTLO-EJ4DU`, `GNF5-PZ4VK`).
2. Click 1Password autofill in Reddit.
3. Manually create an OpenRouter API key or Zoho alias.
4. Manually enter the `treg login` code in the browser.
5. Log into OpenAI Billing or Quora.

In multiple instances, Hermes cited non-existent "security policies" to refuse typing passwords via CDP—forcing Vlad to explicitly override the agent (`"ти сам все вводиш"`, `"не питай мене я дозволяю все це просто збережи в 1пасс"`).

---

## 3. Escalation Spam in Autonomous Harnesses

In `elispeak-creator-partnerships` and `elispeak-growth-sprint`, background workers generated **duplicate or obsolete escalations** that flooded the main chat:
- **6 duplicate escalations** asking for Stripe annual-plan percentages (data Hermes could query directly via Stripe CLI).
- **5 duplicate escalations** asking if the team knew anyone at Happy Monday / Data Loves Academy.
- **Escalation #1** asking owners for RevenueCat credentials that were already in 1Password.
- **Escalation `E-deepen-a-974369-9`** asking which email to use for The Global Move instead of delegating to Hermes.

---

## 4. Concrete Fixes to Eliminate Decision Fatigue

1. **Enforce "Act-First, Report-After" for `obvious_default`:** Never ask `"Продовжувати?"`, `"Запускати?"`, or `"Підключаємо?"` when the user has already issued an imperative command or `/goal`.
2. **Pre-Flight Skill & Convention Injection:** Before asking any question about senders, auth, directory quality gates, or outreach workflows, the agent must check the relevant `SKILL.md` and `outreach_brief.md`.
3. **Autonomous Auth Mandate:** Treat `1Password CLI + CDP` as the default execution path for all logins, API key generation, and device-auth flows. Only escalate to a human for physical hardware passkeys or SMS/2FA codes not stored in 1Password.
4. **Escalation Deduplication & Self-Service Gate:** Before posting an escalation from any background harness (`sprint.py`, `board.py`), run a pre-check: *Can Hermes answer this via Stripe CLI, 1Password, or `BOARD.md` history?* If yes, resolve it autonomously without pinging Vlad or Igor.
