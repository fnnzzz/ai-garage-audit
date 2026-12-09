# Friction & Failures Deep Dive

The audit identified **270 friction and failure events** across the 66 sessions. These failures fall into seven distinct operational categories, with **tool errors**, **wrong context**, and **dropped tasks** accounting for the majority of lost engineering time.

---

## 1. Failure Taxonomy

### A. Tool & Environment Errors (`tool_error`)
The most frequent source of friction, causing multi-minute delays, context bloat, and premature compaction:
- **Terminal & Kernel Timeouts:** Broad `grep` / `find` commands across `/home/piedpiper/harness/` repeatedly hit the **180s terminal timeout (`exit 124`)**, while `execute_code` hit **300s timeouts**, killing the Python kernel and wiping in-memory state.
- **Missing Search & CLI Binaries:** `search_files` repeatedly failed because `ripgrep` (`rg`) was not installed/enabled; `find /mnt/c/Users/` was blocked by WSL-to-Windows filesystem guards; `himalaya`, `gcloud`, and `claude` CLI (`exit 127`) were missing.
- **Python Environment Fragmentation:** Scripts invoked system `python3` instead of project virtualenvs, triggering `ModuleNotFoundError` for `cv2`, `whisper`, `faster_whisper`, `bs4`, `boto3`, `matplotlib`, `websocket`, `playwright`, and `aiohttp`.
- **Vision API Instability:** `vision_analyze` frequently failed with `Gemini HTTP 429 (RESOURCE_EXHAUSTED)` and `503 (UNAVAILABLE)`, leaving Hermes blind to user-uploaded screenshots (error logs, TikTok profiles, banking receipts).
- **SQLite Schema Guessing:** Hermes repeatedly queried `state.db` and `outlab.db` with hallucinated column names (`created_at`, `sender_name`, `last_active`, `r.classification`, `snippet`), triggering `sqlite3.OperationalError` loops.
- **Auth & Token Expiry:** `1Password CLI (op)` failed when `OP_SERVICE_ACCOUNT_TOKEN` or `--vault` was omitted; `Codex (Sol)` repeatedly failed with `401 token_expired` / `token_revoked`.
- **CDP Browser Fragility:** `TrustedHTML` errors in Gmail, `NoneType.focus_page` crashes, 0-byte file uploads in Next.js Server Actions (`neeed.directory`), `dropzone` hangs (`SaaSBison`), and invisible `reCAPTCHA` (`Trustpilot`).

### B. Wrong Context & Reply-Chain Blindness (`wrong_context`)
- **Broken `reply_to` Traversal:** In multi-threaded topics like `#331` (TikTok), Hermes failed to unwind `reply_to` chains in `state.db`, mixing up parallel video tasks (`stop to smoke` vs. `tight-fisted`) or replying to an old message instead of two voice notes above.
- **Partial Attachment Processing:** When Vlad sent batches of screenshots (e.g., 10 screenshots in `#59`, 2 screenshots for MSN/AP News, or 2 videos in `#331`), Hermes processed only the first 1–3 items and ignored the rest.
- **Compaction Boundary Amnesia:** Crossing a context compaction boundary caused Hermes to lose track of completed steps, repeat already-executed browser logins, or output raw system markers (`— respond to the message below, not the summary above ---`).
- **Entity & Sender Confusion:**
  - Confusing `merlin` (marketing) with `mrrlin` (product).
  - Sending EliSpeak Helpdesk replies from `richard@trysubpulse.com`, `igo@liftlab.tech`, or `igo@mail.aiuxslabs.com` instead of `support@elispeak.com`.
  - Confusing B2B leads with sales candidates (`cmp_robota_closer_ua`).
  - Interpreting `"з солом"` (AI partner Sol 6.1) as TV character **Saul Goodman**.
- **Security & Data Hygiene:** Publishing plaintext passwords from 1Password (Amazon, RevenueCat) directly into the group chat.

### C. Dropped Tasks & Premature Stopping (`dropped_task`)
- **Silent Drops:** Tasks terminated mid-execution after `search_timeout` or `terminal` errors with zero response to the user (e.g., Nina's promo code question in `#18`, Supabase expense lookup, PR creation for Mrrlin badges).
- **Premature "Ready" States:** Stopping at `READY TO RUN` or `AWAITING PROMPTS` instead of executing end-to-end, or stopping after 2 of 6 Google Drive videos.
- **Standing Goal & Judge Loops:** `goal_judge` failed 7+ turns in a row due to a stale `deepseek` provider in `config.yaml` (even after Hermes claimed to fix it, having missed the runtime config). In `"дотисни"` loops, Hermes emitted templated completion claims without running `git status` or providing proof.
- **Forgotten Secondary Instructions:** Omitting English captions/hashtags despite the `tiktok-video` skill, forgetting to delete the temporary `Outreach Austria` topic, or marking `E-deepen-a-work-20` as `answered` in `BOARD.md` without actually sending the email.

### D. Gateway Crashes & System Interruptions (`crash`)
- `Gateway shutting down: this turn was interrupted and will not be run again.`
- `Your request was not processed. Send it again if you still want me to carry it out.` (occurred 3x consecutively in `#331` and `#1`).
- `⚠️ Response Stopped — Repetition Detected` during Outlab lead import.
- WSL2 networking failure: `UtilAcceptVsock:281: accept4 failed 110`.
- Subagent 11-minute hang: `No reply: the turn stopped while a tool result was still pending`.

### E. Manual Interventions (`manual_intervention`)
- **Critical Incident — Outlab DB Overwrite:** While attempting to fix Outlab, Hermes overwrote live `data/outreach.db` with a stale backup from October 18 (losing 1.5 months of data) and started the server without `outlab.service` environment variables. Vlad had to manually audit Hermes logs, kill the rogue process, restore the latest backup, run `REINDEX`, and restart `outlab.service`.
- **Compliance & Quality Catches by Users:**
  - Vlad caught Russian-affiliated companies (`JetBrains`, `Nebius Group`) imported into his outreach campaign.
  - Igor caught 18 irrelevant US/generic HR leads (`hr@`, `careers@`) imported into EliSpeak's corporate outreach.
  - Igor caught a missing logo in the Black Friday test email (`elispeak.com` vs. `app.elispeak.com` CloudFront URL).
  - Vlad caught cut-off audio at 8s in TikTok video #4 and `MEDIA:` text paths sent instead of actual Telegram video uploads.
  - Igor caught active links sent to `ukr.net` causing hard bounces.
- **Auth & Browser Blockers:** Users had to manually log into X, LinkedIn, Google accounts (`Ira`, `Lyuba`), Exa API, Trustpilot, SaaSBison dropzone, and FoundrList's 5-second hold button.

### F. Status Pings (`status_ping`) & Re-formulations (`re_formulation`)
- **Silent Long-Running Jobs:** Background agents ran for 26–37 minutes with no progress heartbeats, forcing Vlad to ping (`"шо там"`, `"робиться це?"`, `"працюєш? живий? alive?"`, `"доробиш шо не доробив?"`).
- **Shortcut & Hallucination Re-formulations:** Users had to re-formulate requests when Hermes downloaded a TikTok instead of directing a new one in Flow, proposed regex instead of LLM classification, rotated providers instead of accounts, or projected an unrealistic `+€18,000/mo` MRR.
