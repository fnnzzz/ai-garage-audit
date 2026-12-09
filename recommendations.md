# Engineering & Operational Recommendations

To transform Hermes from a high-maintenance operator into a reliable autonomous system, the following engineering and operational changes are prioritized by impact.

---

## 1. Harden the Hermes Runtime & Tooling

### A. Fix Environment & Search Primitives
- **Install `ripgrep` (`rg`) globally** and ensure `search_files` uses it by default, eliminating `Broad local file search without ripgrep is disabled` errors.
- **Enforce `/mnt/c/` WSL guards** at the tool wrapper level with clear, fast-fail hints so the agent never wastes 180s timeouts scanning Windows filesystems.
- **Standardize Python Execution:** Configure a single, pre-warmed virtualenv (containing `cv2`, `faster_whisper`, `bs4`, `boto3`, `matplotlib`, `websockets`, `playwright`, `aiohttp`) as the default `python3` in `terminal` and `execute_code`.
- **Pre-load `OP_SERVICE_ACCOUNT_TOKEN`:** Export `OP_SERVICE_ACCOUNT_TOKEN` in the non-interactive shell environment used by both interactive turns and cron jobs, and default `op` wrappers to the target vault.

### B. Eliminate SQLite Schema Guessing
- **Expose Read-Only Schema/Query Helpers:** Provide a lightweight CLI or helper module for `state.db`, `outlab.db`, and `sprint.db` (e.g., `hermes-db reply-chain <msg_id>`, `hermes-db thread-history <thread_id>`) so the agent never guesses column names (`created_at`, `sender_name`, `last_active`).

### C. Vision API Resilience
- **Configure Multi-Provider Vision Fallback:** Eliminate single-point-of-failure `Gemini 429/503` outages by configuring an automatic fallback chain (e.g., Gemini -> OpenAI Vision / Antigravity -> local `tesseract` OCR for text-heavy screenshots).

---

## 2. Fix Context Loss, Reply Chains & Compaction

- **Deterministic Reply-Chain Unwinding:** At the start of every turn where `reply_to_message_id` is present, the gateway/harness—not the LLM—should automatically fetch the full `reply_to` ancestor chain and any attached media (`file_id` / local paths) from `state.db` and inject them into the prompt.
- **Multi-Attachment Enforcement:** When a user sends N images or videos in a media group, inject an explicit manifest (`[Attachment 1/N ... N/N]`) so the model cannot silently drop items 4–10.
- **Compaction Checkpointing:** Before context compaction triggers, serialize a structured `ACTIVE_TASK_STATE.json` (goal, completed steps, pending steps, modified files/PRs) and re-inject it post-compaction to prevent duplicate work and amnesia.
- **Clean `config.yaml` & Runtime Sync:** Remove dead providers (e.g., `deepseek` in `goal_judge`) from both `~/.hermes/config.yaml` and active runtime configs, and add a startup config validator.

---

## 3. Autonomous Auth, Browser & Media Pipelines

- **CDP Reliability Wrapper:** Wrap `browser_exec` / `cdp_helper.py` with automatic `Page.enable` retries, `TrustedHTML`-safe text injection, and explicit file-upload size verification (`> 0 bytes`) before form submission.
- **Autonomous Device-Auth & OAuth:** Implement a dedicated `codex-auth-refresh` / `oauth-cdp` script using `1Password + Chrome CDP` so expired Codex (`Sol`) or Google tokens are refreshed without human intervention.
- **Media Delivery & QA Gate:**
  - Never output raw `MEDIA:/path/to/file` strings in Telegram; enforce actual Telegram Bot API `sendVideo` / `sendDocument` calls.
  - Run an automated post-render check (`ffprobe` duration + `whisper` transcript completeness) on every generated video before sending to `#331`.

---

## 4. Production Safety, Verification & Profile Isolation

- **Database Mutation Guardrails:**
  - **Never** allow an agent to overwrite a live SQLite database (`outreach.db`, `sprint.db`) with a backup file without an automatic pre-overwrite snapshot (`cp db db.pre_restore.<ts>`) and explicit human confirmation.
  - Enforce `systemd` service restarts (`systemctl restart outlab`) rather than ad-hoc background process launches that drop `.env` variables.
- **Secret Redaction Filter:** Add an outbound Telegram message filter that scans for and redacts 1Password secrets, API keys, and passwords before posting to group chats.
- **Subagent Proof-of-Work Gate:** Ban unverified completion claims from fast/weak subagents (`gemini-2.5-flash`). Require deterministic evidence (`gh pr view`, `git rev-parse`, HTTP 200 check, or live DOM screenshot) before reporting `done`.
- **Strict Profile & Tenant Isolation:**
  - Maintain strict separation between `watchdog`, `outlab`, `mrrlin`, and `elispeak` runtime profiles, `.env` files, and Chrome CDP ports.
  - Enforce sender-domain invariants in Outlab (`support@elispeak.com` for EliSpeak Helpdesk; `igo@mail.aiuxslabs.com` for AIUXSLabs/EliSpeak cold outreach) at the API/DB layer, not just in prompts.
- **Background Progress Heartbeats:** Any `/bg` or `/goal` task running longer than 5 minutes must emit a concise status heartbeat (current step, items completed/remaining) to prevent user status pings.
