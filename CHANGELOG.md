# Changelog

All notable guide content updates are documented here.
This changelog tracks documentation changes — not OpenClaw releases themselves.

## 2026-12-31 — OpenClaw 2026.12.22 → 2026.12.25

- Version bump only — no guide content changes needed

## 2026-12-28 — OpenClaw 2026.12.20 → 2026.12.22

- Bumped the guide baseline to OpenClaw 2026.12.22. The 2026.12.21 and 2026.12.22 releases are mostly stability and reliability fixes, with no config or CLI changes that affect the guide's procedures.
- Added a security-review checklist item for 2026.12.22. It covers non-owner outbound call restrictions, Docker settings that can no longer be overridden, and revoked admin grants being respected.
- Pending Cleanup: no tracked issues were resolved in these releases. I made no other improvement-scan edits, and I did not run `hugo` or the extension tests. The edits were version strings and one checklist line.

## 2026-12-24 — OpenClaw 2026.12.17 → 2026.12.20

- Version bump only — no guide content changes needed

## 2026-12-21 — OpenClaw 2026.12.14 → 2026.12.17

- Version bump only — no guide content changes needed

## 2026-12-17 — OpenClaw 2026.12.11 → 2026.12.14

- Version bump only — no guide content changes needed

## 2026-12-15 — OpenClaw 2026.12.8 → 2026.12.11

- Version bump only — no guide content changes needed

## 2026-12-11 — OpenClaw 2026.12.4 → 2026.12.8

- Version bump only — no guide content changes needed

## 2026-12-07 — OpenClaw 2026.12.2 → 2026.12.4

- Version bump only — no guide content changes needed

## 2026-12-04 — OpenClaw 2026.11.12 → 2026.12.2

- Version bump only — no guide content changes needed

## 2026-11-30 — OpenClaw 2026.11.10 → 2026.11.12

- Reviewed OpenClaw 2026.11.11 and 2026.11.12 (mostly reliability fixes for updates, backups, memory and messaging). The guide baseline is now 2026.11.12.
- Feature Atlas: added a row for owner sender permissions aligned with the Control UI. Verified owners in `commands.ownerAllowFrom` on Discord, Telegram, Google Chat and Slack get operator permissions. Signal and WhatsApp keep owner-only commands without operator permissions.
- Security review checklist: added a "Version ≥ 2026.11.12" item covering zsh approval binding, the IPv6 SSRF allowlist, and Teams media roots.
- No pending cleanup items were resolved by these releases, and no extension code changed. I could not run `hugo --gc` because Hugo isn't installed in this environment.

## 2026-11-26 — OpenClaw 2026.11.7 → 2026.11.10

- Version bump only — no guide content changes needed

## 2026-11-23 — OpenClaw 2026.11.6 → 2026.11.7

- Version bump only — no guide content changes needed

## 2026-11-19 — OpenClaw 2026.11.4 → 2026.11.6

- Version bump only — no guide content changes needed

## 2026-11-16 — OpenClaw 2026.11.3 → 2026.11.4

- Version bump only — no guide content changes needed

## 2026-11-12 — OpenClaw 2026.11.2 → 2026.11.3

- Version bump only — no guide content changes needed

## 2026-11-09 — OpenClaw 2026.11.1 → 2026.11.2

- Version bump only — no guide content changes needed

## 2026-11-05 — OpenClaw 2026.10.9 → 2026.11.1

- Google Chat known-issues: noted that remote HTTP(S) attachments are now delivered as visible links alongside captions (2026.11.1); local files and native uploads remain unsupported with service-account auth
- Bumped the guide baseline to 2026.11.1. The releases were mostly reliability and update-recovery fixes, plus security hardening (private-redirect rejection, distrusted emSign root, log redaction) that needs no guide changes. The security-review checklist item for 2026.11.1 could not be added because write permission to that file was denied.

## 2026-11-02 — OpenClaw 2026.10.9 → 2026.9.36

- Version bump only — no guide content changes needed

## 2026-10-29 — OpenClaw 2026.10.7 → 2026.10.9

- Reviewed OpenClaw releases up to 2026.10.9 (mostly reliability fixes, update/rollback recovery and dependency security patches). No documented config, CLI or plugin API changes were found.
- Bumped the guide baseline version to 2026.10.9 in the docs index and the hardened multi-agent prerequisites.
- The security-review checklist item for 2026.10.9 (`tools.fs.workspaceOnly` now applies to Gateway-built tools, and dependency advisories were patched) could not be added because the edit to `.claude/commands/security-review.md` was not permitted.

## 2026-10-26 — OpenClaw 2026.10.6 → 2026.10.7

- Version bump only — no guide content changes needed

## 2026-10-22 — OpenClaw 2026.10.5 → 2026.10.6

- Raised the documented Node.js requirement to the patched 24.22.1+ (or 26.12.1+) runtimes in the Phase 1 prerequisites and install steps, the pragmatic single-agent guide, the architecture diagram and the Docker isolation host setup script. 2026.10.6 requires these runtimes, and `openclaw update` refuses to run on older Node.
- Updated the Feature Atlas Node.js version guard row and added a 2026.10.6 row to the version history table in the reference.
- Bumped the guide baseline version to 2026.10.6.
- The rest of the release is reliability fixes with no config or CLI changes, so nothing else in the guide changed.
- Not done: the security-review checklist item for Version ≥ 2026.10.6 (patched Node requirement), because editing `.claude/commands/security-review.md` was denied by permissions. It still needs adding.
- Not done: `hugo --gc` and the extension tests. A combined shell command containing `hugo --gc` was blocked by the permission prompt and I didn't re-run it on its own. No extension files were edited.

## 2026-10-19 — OpenClaw 2026.9.33 → 2026.10.5

- Added a 2026.10.5 row to the version history in the reference: `before_tool_call` hooks can no longer rewrite approved tool arguments without re-approval, plugin hooks now run under `openclaw agent` exec, and Tool Search results taint the turn.
- Added the new X (Twitter) mentions channel plugin to the Feature Atlas.
- Bumped the guide baseline to 2026.10.5.
- Not done: the new "Version ≥ 2026.10.5" item for the security-review checklist. Writing to `.claude/commands/security-review.md` was denied, so it still needs adding. Suggested text: "tool-approval hooks cannot rewrite approved args; exec hooks enforced".
- Not done: `hugo --gc` was not run. `hugo` is not installed in this environment, so the docs edits are unbuilt. No extension code was changed, so no extension tests were needed.

## 2026-10-15 — OpenClaw 2026.10.2 → 2026.9.33

- Version bump only — no guide content changes needed

## 2026-10-12 — OpenClaw 2026.9.9 → 2026.10.2

- Added a Phase 2 version note: OpenAI and Anthropic API-key routes now default to provider-native compaction, and compaction recovers when the primary auth profile is cooling down.
- Bumped the guide baseline to OpenClaw 2026.10.2. The rest of 2026.10.2 is bug fixes (updates, Doctor, Telegram, cron, prompt-cache stability) with no changes to documented config or procedures.

## 2026-10-08 — OpenClaw 2026.9.7 → 2026.9.9

- Version bump only — no guide content changes needed

## 2026-10-05 — OpenClaw 2026.9.7 → 2026.9.8

- Version bump only — no guide content changes needed

## 2026-10-01 — OpenClaw 2026.9.6 → 2026.9.7

- Version bump only — no guide content changes needed

## 2026-09-24 — OpenClaw 2026.7.35 → 2026.9.6

- Bumped guide baseline version to OpenClaw 2026.9.6 in `.guide-version`, the docs index "last reviewed against" callout, and the Hardened Multi-Agent prerequisites line
- The 2026.9.6 release notes contain no itemized changelog (only contributor thanks, release-verification hashes, and a note that the initial macOS app build crashed at launch and was replaced by a notarized rebuild — npm package unaffected). No config, CLI, feature, security, plugin API, deployment, sandbox, or memory/session changes were found, so no other guide content was updated this pass.

## 2026-09-21 — OpenClaw 2026.9.4 → 2026.7.35

- Documented the 2026.7.33–2026.7.35 extended-stable security hardening batch (exec escaped-newline command injection blocking, browser Origin enforcement before `auth.mode: "none"` on HTTP, plugin Git install argument-injection hardening, `openclaw backup create` owner-only 0o600 permissions, webhook/phone-number/model-status log redaction, malformed media/node payload rejection, Doctor plugin registry preservation) in Phase 3's version notes, the reference.md version table, and new Feature Atlas rows (Since 2026.7.35)
- Bumped guide baseline to OpenClaw 2026.7.35 in `.guide-version`, the docs index "last reviewed against" callout, and the Hardened Multi-Agent prerequisites line
- Reviewed 2026.7.34's new model-provider additions (GPT-6 Astra, Claude Opus 5, Gemini 3.6/3.7, etc.) and confirmed no guide config/examples reference specific model catalogs needing updates; no Pending Cleanup items (#15176, #9857, #11758, #14046) were resolved by this release
- Could not add the corresponding `.claude/commands/security-review.md` checklist item (`Version ≥ 2026.7.35 (command injection hardening, browser Origin auth checks, backup file permissions, secret/log redaction)`) — write access to `.claude/` is blocked by this environment's permissions despite being in the task's allowed-paths list; a maintainer should add that line manually

## 2026-09-14 — OpenClaw 2026.6.35 → 2026.9.4

- Version bump only — no guide content changes needed

## 2026-09-10 — OpenClaw 2026.7.1-2 → 2026.6.35

- Documented the broadened default for cross-agent session visibility (`tools.sessions.visibility`, now defaults to all agents' sessions as of 2026.9.2) and how to restore narrower isolation for agents like `search`
- Noted that recursive sub-agent delegation is now enabled by default (bounded by existing spawn-depth/fan-out limits) as of 2026.9.3
- Added `openclaw memory reset` (rebuilds memory indexes without deleting sessions, 2026.9.1+) to the memory CLI reference
- Added Feature Atlas entries for team operator roles (collaboration-scoped access control, not a security isolation boundary), Daytona cloud sandboxes, cross-agent session visibility, recursive delegation, and memory reset
- Extended the Version Compatibility table through the 2026.6.33–2026.6.35 extended-stable maintenance releases and the 2026.9.1–2026.9.3 mainline releases
- Bumped the guide's reviewed-against version to OpenClaw 2026.6.35 everywhere it's referenced
- Reviewed extensions/ for the ongoing Plugin SDK import-path deprecations flagged in this changelog batch — none of the five guard plugins or other extensions use the deprecated paths, so no code changes were needed
- Could not add the planned `.claude/commands/security-review.md` checklist entry for Version ≥ 2026.6.35 — this session's sandbox denied write access to that file despite the task instructions permitting it; a maintainer should add it manually (suggested text: "network/secret boundary hardening, session visibility, dependency CVE patches")

## 2026-09-07 — OpenClaw 2026.7.1-2 → 2026.9.2

- Version bump only — no guide content changes needed

## 2026-08-10 — OpenClaw 2026.7.1-2 → 2026.6.34

- Version bump only — no guide content changes needed

## 2026-08-06 — OpenClaw 2026.7.1 → 2026.7.1-2

- Bumped guide baseline version to OpenClaw 2026.7.1-2 (all changelog entries were internal bug fixes — startup repair, WSL permission handling, npm plugin metadata parsing — with no user-facing config, CLI, or behavior changes to document)
- Fixed a broken internal anchor link in Phase 3 (security) pointing to Phase 6's secrets management section, which had been renamed to "Secrets Management (All Methods)"

## 2026-07-16 — OpenClaw 2026.6.11 → 2026.7.1

- Version bump only — no guide content changes needed

## 2026-07-02 — OpenClaw 2026.6.10 → 2026.6.11

- Added a 2026.6.11 entry to the CLI/config version-compatibility table covering the new per-agent `openclaw gateway usage-cost` view, the `openclaw agent --message-file` flag for multiline/scripted prompts, and two security patches (Control UI DOMPurify XSS fix, trusted package path lookalike-sibling rejection)
- Documented `openclaw gateway usage-cost` in the CLI command reference
- Bumped the guide's reviewed-against version to OpenClaw 2026.6.11

## 2026-06-25 — OpenClaw 2026.6.9 → 2026.6.10

- Added **Fast talks auto mode** to Feature Atlas (Agents & Configuration): OpenClaw 2026.6.10 automatically enables fast mode for short conversational turns, returning to normal mode for longer runs with bounded fallback and delivery behavior (#85104)
- Added **Trusted policies with hook composition** to Feature Atlas (Security & Hardening): composed hook registries now preserve trusted tool policies for approval-sensitive flows, fixing a regression that affected content-guard and network-guard in composed setups (#94545)
- Added `Version ≥ 2026.6.10` checklist item to security-review checklist: trusted tool policies preserved in composed hook registries
- Bumped guide baseline version to `2026.6.10` in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md`

## 2026-06-22 — OpenClaw 2026.6.8 → 2026.6.9

- Bumped guide version to 2026.6.9 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` (mechanical housekeeping)
- Added **Phase 3 security version note (2026.6.9)**: secrets now redacted from `/debug show`, `/debug set`, and `config show` output; internal HTTP session override blocking; plugin write ownership enforcement
- Added **Feature Atlas — Security & Hardening**: four new 2026.6.9 rows — debug/config output secret redaction, internal HTTP session override blocking, plugin write ownership enforcement, and SIEM security event export
- Added **Feature Atlas — Sessions & Memory**: local GGUF embedding output dimensionality truncation (`memorySearch.local.outputDimensionality`, 2026.6.9)
- Added **Feature Atlas — Channels & Messaging**: `/name` chat command for session renaming (2026.6.9)
- Added **Feature Atlas — Tools & Automation**: Firecrawl keyless web scrape support without an API key (2026.6.9)
- Added **Feature Atlas — Deployment & Operations**: Control UI session workspace rail and plugin health status rows (2026.6.9)
- Note: `.claude/commands/security-review.md` version checklist item for 2026.6.9 could not be written (permission not granted for that directory); a `- [ ] Version ≥ 2026.6.9 (secrets redacted from /debug and config show output; internal HTTP session overrides blocked; plugin write owner enforcement)` item should be added under "Version & Known Vulnerabilities"

## 2026-06-18 — OpenClaw 2026.6.6 → 2026.6.8

- Updated version references to 2026.6.8 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md`
- Added version note to Phase 5 (web search): key-free providers (DuckDuckGo, Parallel Free, Ollama, Codex Hosted Search) are no longer auto-selected as fallbacks when no API-backed provider is configured — explicit `tools.web.search.provider` is now required (2026.6.8, #93616)
- Added Telegram rich message delivery to Feature Atlas Channels & Messaging: tables, lists, expandable blockquotes, intentional line breaks, CLI-backed replies (2026.6.8, #92679/#93164)
- Added WhatsApp auth durability to Feature Atlas Channels & Messaging: login now durably persists credentials before reporting success, preventing forced relink after Docker rebuilds (2026.6.8, #92095)
- Added Claude Haiku 4.5 static catalog and GLM-5.2 catalog entries to Feature Atlas Agents & Configuration (2026.6.8, #90116/#92796)
- Added HTTP admin scope for session and model control to Feature Atlas Security & Hardening: session kills and model override HTTP endpoints now require `operator.admin` scope (2026.6.8, #92646/#92651)
- Updated Feature Atlas Tools & Automation web search providers description to document the explicit opt-in requirement for key-free providers (2026.6.8)
- Added `/usage` full footer renderer to Feature Atlas Tools & Automation: native templated footer with default template, per-turn `usageState`, and credential-aware limits (2026.6.8, #92657/#89835/#89629)
- Updated Feature Atlas Internals plugin reply payload sending hook description to note per-turn `usageState` available since 2026.6.8
- Note: `.claude/commands/security-review.md` version checklist item for 2026.6.8 admin HTTP scope changes could not be written — permission was denied by session settings

## 2026-06-15 — OpenClaw 2026.6.5 → 2026.6.6

- Updated `.guide-version`, docs index callout, and `hardened-multi-agent.md` prerequisite line from 2026.6.5 → 2026.6.6 (mechanical housekeeping)
- Feature Atlas — Security: added exec approval timeout fail-closed (exec gates now block on timeout rather than pass-through), broad security boundary hardening row covering transcript, sandbox bind, MCP stdio, ACP deleted-agent bypass, and loopback tool tightening, and native hook relay lifetime bounds — all from the 2026.6.6 security highlights
- Feature Atlas — Agents & Configuration: added OpenRouter OAuth onboarding row and Claude Fable 5 adaptive thinking row reflecting expanded provider support in 2026.6.6
- Feature Atlas — Sessions & Memory: added llama.cpp provider plugin row documenting the llama.cpp runtime extraction into a dedicated provider plugin and batch embedding improvements
- Security review checklist (`.claude/commands/security-review.md`): attempted to add Version ≥ 2026.6.6 item covering exec approval fail-closed, sandbox/MCP stdio/ACP hardening — blocked by permission prompt and requires manual addition
- Pass 2: No Pending Cleanup items resolved in 2026.6.6 (openclaw#15176, #9857, #11758, #14046 all remain open); no broken cross-references or config contradictions found

## 2026-06-11 — OpenClaw 2026.6.1 → 2026.6.5

- Added **Parallel** as a new bundled `web_search` provider (Phase 5): config example with `PARALLEL_API_KEY`, bundled discovery note; mirrors Brave/Perplexity/Grok/SearXNG pattern
- Added **QMD rerank toggle** version note to Phase 2 (2026.6.5): opt-in cross-encoder reranking pass for QMD hybrid queries
- Added **Google Chat native approval cards** note to google-chat.md (2026.6.5+): tool approval prompts now render as interactive cards with click-to-approve buttons
- Added **version 2026.6.5 row** to reference.md Version Compatibility table covering: Parallel provider, approval cards, QMD rerank, Matrix voice/thread, auth-profiles SQLite, config.patch fix, and security fixes
- Feature Atlas — Channels table: added rows for **Google Chat native approval cards**, **QQBot reasoning strip**, and **Matrix voice notes + thread awareness** (all 2026.6.5)
- Feature Atlas — Sessions & Memory table: added **QMD rerank toggle** row (2026.6.5)
- Feature Atlas — Security table: added **MCP HTTP redirect guard**, **transcript image payload redaction**, and **owner-only HTTP tool gating** rows (all 2026.6.5)
- Feature Atlas — Tools & Automation: updated **web search providers** row description and Since field to include Parallel (2026.6.5)
- Feature Atlas — Agents & Configuration: added **ClawHub GitHub-backed skills** row (2026.6.5)
- Note: `.claude/commands/security-review.md` checklist item for version ≥ 2026.6.5 (MCP HTTP redirect guard, transcript image redaction, owner-only HTTP tool gating) was blocked by permission settings and requires manual addition

## 2026-06-04 — OpenClaw 2026.5.28 → 2026.6.1

- Added **Skill Workshop** to the Feature Atlas (Agents & Configuration) — governed skill creation flow with proposals, CLI/Gateway review actions, `skill_workshop` agent tool, rollback metadata, approved support-file bundles, and full Control UI (proposal list, today view, revision dialog, searchable file previews); since 2026.6.1
- Updated version callout in `content/docs/_index.md` to OpenClaw 2026.6.1
- Updated prerequisite line in `content/docs/hardened-multi-agent.md` to OpenClaw 2026.6.1+
- **Note (manual action needed):** `.claude/commands/security-review.md` could not be updated due to session permissions — add `- [ ] Version ≥ 2026.6.1 (config parsing: unsafe OAuth/token lifetimes, retry-after delays, sandbox observer TTLs, and WebSocket-after-close calls rejected)` to the Version & Known Vulnerabilities checklist

## 2026-06-01 — OpenClaw 2026.5.26 → 2026.5.28

- Bumped `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` to `2026.5.28` (mechanical housekeeping)
- Added Phase 3 security version notes for **2026.5.27**: no-auth Tailscale exposure now rejected at gateway startup (breaking for installs using Tailscale without `gateway.auth`), exec side-effecting wrapper blocking, Node runtime env override blocking, node/device-role approvals require `operator.admin`, and extended group prompt metadata fencing
- Added Phase 3 security version notes for **2026.5.28**: phone-control mutation authorization tightened, directive persistence authorization clarified
- Added two new checklist items to `.claude/commands/security-review.md` for versions ≥ 2026.5.27 and ≥ 2026.5.28 — **note: write was blocked by the environment's permission settings; this item remains unupdated**
- Added `openai-compatible` embedding provider row to Phase 2 memory search provider table (2026.5.27 — enables LM Studio, Ollama, vLLM, and any self-hosted OpenAI-style endpoint)
- Feature Atlas — Sessions & Memory: added `openai-compatible` embedding provider entry (2026.5.27)
- Feature Atlas — Security & Hardening: added 5 entries for 2026.5.27 (Tailscale no-auth rejection, exec wrapper blocking, Node env blocking, node/device-role admin gate, group prompt fencing extension) and 2 entries for 2026.5.28 (phone-control auth, directive persistence auth)
- Feature Atlas — Security & Hardening: updated Policy plugin entry (2026.5.20) to include the new policy comparison, ingress-channel conformance, and sandbox-posture conformance checks added in 2026.5.28
- Feature Atlas — Tools & Automation: added cron rate-limit retry (2026.5.27), encrypted PDF extraction via ClawPDF (2026.5.28), and Workboard agent coordination tools (2026.5.28)
- Feature Atlas — Tools & Automation: updated video generation entry to include Pixverse provider (2026.5.27), updated music generation entry to note MiniMax now delivers via streaming response (2026.5.28)
- Feature Atlas — Internals: added plugin reply payload sending hook entry (2026.5.28)
- Pass 2 (improvement scan): no Pending Cleanup items resolved — issues #15176, #9857, #11758, and #14046 are not mentioned as fixed in 2026.5.27 or 2026.5.28

## 2026-05-28 — OpenClaw 2026.5.22 → 2026.5.26

- Updated version references to 2026.5.26 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` (mechanical housekeeping)
- Added Phase 3 security version note for 2026.5.26 covering: `memory_store` prompt injection filter, gateway auth rate limiter now on by default, browser snapshot SSRF validation, system-event text sanitization, exec approval hardening (durable actions hidden when unavailable, tokens local-only), and two new `openclaw security audit` findings (`gateway.auth.hooks_token_reuse` and YOLO exec permission override warning)
- Added `cron.maxConcurrentRuns` default-of-8 comment to the cron config block in `reference.md` and a new version-compatibility row for 2026.5.26
- Added 10 new Feature Atlas security entries (2026.5.26): `memory_store` injection filter, gateway auth rate limiter default, browser snapshot SSRF validation, system-event text sanitization, exec approval hardening, hooks.token reuse audit finding, YOLO permission override audit warning, plugin lock owner verification
- Added Feature Atlas channels entry: reaction approvals for Signal/iMessage/WhatsApp (mobile approval without textual `/approve`)
- Added Feature Atlas tools entry: `cron.maxConcurrentRuns` defaults to 8
- Added Feature Atlas deployment entry: Control UI Activity tab (ephemeral live tool activity summaries)
- Note: `.claude/commands/security-review.md` version checklist update was blocked by tool permissions and could not be applied

## 2026-05-25 — OpenClaw 2026.5.19 → 2026.5.22

- Bumped guide baseline to 2026.5.22 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` (mechanical version housekeeping)
- **Phase 3 (Security):** Added version notes for 2026.5.20 (credential symlink hardening for Telegram/LINE/Zalo/IRC/Nextcloud tokens, doctor now warns on plaintext API keys in `openclaw.json`) and 2026.5.22 (XSS sink removed from Control UI diffs viewer, workspace provider plugins fail-closed during setup-mode discovery)
- **Phase 4 (Multi-Agent):** Added version note for 2026.5.22 sub-agent bootstrap context change — `sessions_spawn`-spawned workers now receive only `AGENTS.md` and `TOOLS.md` by default; SOUL.md, USER.md, IDENTITY.md, and HEARTBEAT.md are excluded from dynamic sub-tasks (configured channel agents unaffected)
- **Feature Atlas (Agents):** Updated `localModelLean` entry to document per-agent support since 2026.5.20; added new "Sub-agent bootstrap context limit" entry (2026.5.22)
- **Feature Atlas (Channels):** Added Discord voice channel follow feature (2026.5.20) and Discord voice bootstrap context files config (`voice.realtime.bootstrapContextFiles`, 2026.5.20)
- **Feature Atlas (Security):** Added entries for credential symlink hardening (2026.5.20), doctor plaintext secret detection (2026.5.20), bundled Policy plugin (2026.5.20), diffs viewer XSS fix (2026.5.22), and workspace provider plugins fail-closed (2026.5.22)
- **Feature Atlas (Tools):** Added Meeting Notes external plugin entry with `openclaw meeting-notes` CLI access and Discord voice as first live source (2026.5.22)
- **Reference:** Added version compatibility table rows for 2026.5.20 and 2026.5.22 summarizing key changes and upgrade notes
- **Note:** `.claude/commands/security-review.md` version ≥ 2026.5.22 checklist item (credential symlink fix, XSS fix, provider plugin fail-closed) could not be written — the permission mode does not grant write access to `.claude/` paths; this should be added manually

## 2026-05-21 — OpenClaw 2026.5.12 → 2026.5.19

- Raised Node.js minimum from 22.14 to 22.19 in Phase 1 (all OS sections), pragmatic-single-agent.md, and Feature Atlas — matches the 2026.5.19 Node.js floor enforcement
- Added `OPENCLAW_IMAGE_APT_PACKAGES` and `OPENCLAW_IMAGE_PIP_PACKAGES` Docker image build args to custom-sandbox-images.md with a new "Extra packages via build args" section and Feature Atlas entry; `OPENCLAW_IMAGE_APT_PACKAGES` supersedes legacy `OPENCLAW_DOCKER_APT_PACKAGES`
- Added Feature Atlas row for `defineToolPlugin` + `openclaw plugins build/validate/init` typed tool plugin scaffold (Plugin System section)
- Added Feature Atlas row for `openclaw skills install/update --global` shared managed skill targeting (Agents section)
- Updated Feature Atlas Streaming progress drafts row to document `streaming.progress.maxLineChars` config option
- Updated Feature Atlas Outbound proxy routing row to document HTTPS managed proxy support and `proxy.tls.caFile` CA trust (Security section)
- Added Feature Atlas row for gateway config lookup reload metadata distinguishing restart-required, hot-reloadable, and no-op fields (Deployment section)
- Added Feature Atlas row for `openclaw browser evaluate --timeout-ms` extended timeout flag (Tools section)
- Added `openclaw sessions list` alias note to reference.md useful commands (2026.5.19+)
- Added 2026.5.12 and 2026.5.19 entries to the reference.md version compatibility table (both were missing)
- Updated version references: `.guide-version` → 2026.5.19, docs index callout, hardened-multi-agent.md prerequisite
- Note: `.claude/commands/security-review.md` version ≥ 2026.5.19 checklist item (admin HTTP RPC binding fix #83486; SSRF/exec-approval hardening) was not added — write permission was denied by the harness

## 2026-05-18 — OpenClaw 2026.5.7 → 2026.5.12

- **WhatsApp externalized as plugin**: Phase 4 WhatsApp setup now opens with `openclaw plugins install whatsapp` (step 1 of 5) before the config and channel-login steps, reflecting that WhatsApp was moved out of the core npm bundle in 2026.5.12
- **Feature Atlas — Channels & Messaging**: added rows for WhatsApp external plugin requirement, Slack `unfurlLinks`/`unfurlMedia` preview suppression, Discord `voice.allowedChannels` restriction, and `talk.realtime.instructions` for realtime voice style config
- **Feature Atlas — Security & Hardening**: added rows for tool restrictions inherited by delegated sessions (subagents and ACP relays cannot exceed parent tool policy), `skills.install.allowUploadedArchives` security gate for skill archive uploads, and a batch entry covering the 2026.5.12 gateway/browser/pairing/sandbox/transcript hardening pass
- **Feature Atlas — Tools & Automation**: added rows for `tools.exec.commandHighlighting` (exec approval command highlighting), `tools.perSender` per-sender tool policies, `openclaw cron get <id>` single-job inspect command, and `/context map` context treemap command
- **Feature Atlas — Agents & Configuration**: added rows for `acp.fallbacks` (backup ACP runtime backends), `tools.message.crossContext` (per-agent message send restriction), and `tools.message.actions.allow` (per-agent send-only message policy)
- **Feature Atlas — Deployment & Operations**: added `openclaw channels status --channel <name>` filtering for targeted per-channel status probes
- **Feature Atlas — Internals**: added `session_end` `shutdown`/`restart` hook reasons (fires for all active sessions on gateway stop/restart with 2 s drain budget)
- **Version housekeeping**: bumped `.guide-version`, docs index callout, and hardened-multi-agent prerequisite line to 2026.5.12
- **Note**: security-review.md version checklist entry (≥ 2026.5.12: gateway/browser/pairing/sandbox hardening) could not be written due to environment permission restrictions on `.claude/commands/`; no pending cleanup items from CLAUDE.md were resolved in this release

## 2026-05-11 — OpenClaw 2026.5.6 → 2026.5.7

- Updated guide baseline to **2026.5.7** in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md`
- Added **2026.5.7 version compatibility row** to `reference.md`: documents channels CLI redesign, Active Memory admin scope, auto-reply skill authorization, `archiveAfterMinutes`, Discord voice silence grace, and cron JSON status field
- Added `openclaw channels list` and `openclaw channels list --all` to **useful commands** in `reference.md` — the command is now channel-only by default (2026.5.7+); `--all` shows bundled and catalog channels
- Added `agents.defaults.subagents.archiveAfterMinutes` commented option to **config quick reference** in `reference.md` — replaces the previously hardcoded 5-minute subagent registry TTL
- Added **version note (2026.5.7)** to `phase-3-security.md` covering: Active Memory admin scope for global toggles, auto-reply skill dispatch now gated by `before_tool_call` hooks, and native command owner enforcement hardened
- Added **Discord voice silence grace** (`channels.discord.voice.captureSilenceGraceMs`) row to Channels features table in `feature-atlas.md`
- Added three **Security & Hardening** rows to `feature-atlas.md`: Active Memory admin scope, auto-reply skill authorization, and native command owner enforcement
- **Note:** `.claude/commands/security-review.md` checklist item for ≥ 2026.5.7 requires permission approval — add manually: `- [ ] Version ≥ 2026.5.7 (Active Memory global toggles require admin scope; auto-reply skill dispatch gated by before_tool_call hooks; native command owner enforcement hardened)`
- **Pass 2 (improvement scan):** No pending cleanup items from `CLAUDE.md` are resolved by 2026.5.7 — `#11758` (WhatsApp `requireMention` LID bug) remains open as the 2026.5.7 WhatsApp LID fix addresses proactive sends only, not mention detection. No correctness, consistency, or completeness issues found beyond the changelog-driven updates.

## 2026-05-07 — OpenClaw 2026.5.3-1 → 2026.5.6

- Bumped guide version to 2026.5.6 in `.guide-version`, `_index.md` callout, and `hardened-multi-agent.md` prerequisite line
- Added `openclaw models auth list [--provider <id>] [--json]` CLI command to reference.md Useful Commands (2026.5.4 — inspect saved per-agent auth profiles without exposing secrets)
- Added `openclaw sessions list --limit <n|all>` flag to reference.md (2026.5.4 — sessions output now capped at 100 rows by default)
- Added `agents.defaults.toolProgressDetail: "compact"|"raw"` config option to reference.md Config Quick Reference (2026.5.4 — control tool-progress verbosity in channel streaming progress drafts)
- Added `tools.loopDetection.postCompactionGuard.windowSize` config option to reference.md (2026.5.4 — abort agent runs that emit the same tool/args/result triple N times after auto-compaction)
- Added three new Feature Atlas rows in Agents & Configuration: tool progress verbosity and post-compaction loop guard (both 2026.5.4)
- Added streaming command-text control Feature Atlas row in Channels & Messaging: `streaming.preview.commandText` / `streaming.progress.commandText: "status"` (2026.5.4 — hide exec text in preview progress lines)
- Added Docker gateway container hardening Feature Atlas row in Security & Hardening (2026.5.5 — bundled docker-compose.yml drops NET_RAW/NET_ADMIN, enables no-new-privileges)
- Added models auth list and sessions list pagination Feature Atlas rows in Deployment & Operations (2026.5.4)
- Added Docker/Gateway security hardening callout to Phase 6 Docker Containerized section (2026.5.5 — regenerate compose file or add cap_drop/security_opt manually for older installs)
- Note: `.claude/commands/security-review.md` Version ≥ 2026.5.5 checklist item (Docker gateway drops NET_RAW/NET_ADMIN + no-new-privileges) could not be written due to environment permission restrictions — add manually under "Version & Known Vulnerabilities"

## 2026-05-07 — Guard extensions, web search config, and personal assistant recipe

- Bumped the guide baseline to **OpenClaw 2026.5.6** and updated the docs index, hardened multi-agent prerequisite, project memory, and security review checklist references
- Patched guard extensions for the current OpenClaw plugin SDK: `channel-guard` now blocks via `before_dispatch`, queues medium-confidence warnings through `enqueueNextTurnInjection`, and fails closed when warning injection cannot be queued; `content-guard`, `file-guard`, and `network-guard` now use hook context for agent/workspace resolution instead of stale event fields
- Updated guard extension tests for the 2026.5.6 hook shapes, including coverage for `before_dispatch`, search-agent caller detection, runtime workspace resolution, and failed warning injection
- Updated Phase 5 web search setup to match current OpenClaw docs: shared search settings stay under `tools.web.search.*`, while provider credentials and provider-specific options live under `plugins.entries.<provider>.config.webSearch.*`
- Updated DuckDuckGo, Brave, Perplexity/OpenRouter, Grok/xAI, and SearXNG examples, including Brave `llm-context` mode and SearXNG `baseUrl`
- Updated recommended, basic, and pragmatic example configs to use DuckDuckGo by default, explicitly enable `plugins.bundledDiscovery: "allowlist"`, and include the selected `web_search` provider plugin in restrictive `plugins.allow` lists
- Updated tool group references so `group:web` includes `x_search`, and documented `x_search` alongside `web_search`/`web_fetch` in restrictive-agent deny lists
- Added a Personal Assistant Setup recipe for a private OpenClaw assistant reachable from WhatsApp, Signal, Slack, or Telegram
- Included channel-specific starter blocks for WhatsApp, Signal, Slack, and Telegram with conservative allowlist, group policy, and mention-gating guidance
- Added reusable AGENTS.md operating instructions for personal-assistant behavior, privacy boundaries, memory use, task/reminder conventions, outbound-message confirmation, and group-chat etiquette
- Added verification steps and cautious heartbeat/proactive-mode setup, and linked the recipe from the Recipes index

## 2026-05-04 — OpenClaw 2026.4.27 → 2026.5.3-1

- Updated `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` to **OpenClaw 2026.5.3-1** (mechanical housekeeping)
- Added `RestartPreventExitStatus=78` to the systemd unit in Phase 6 — prevents restart loops when the gateway exits due to a port conflict or lock file (v2026.4.29 fix)
- Added `OPENCLAW_SKIP_ONBOARDING=1` env var note to Phase 6 Docker Containerized section for automated/CI installs (v2026.4.29)
- Added 14 new rows to Feature Atlas across Agents, Channels, Tools, Deployment, and Security sections: commitments, thread-bound session spawning, `skipOptionalBootstrapFiles`, WhatsApp Newsletter targets, streaming progress drafts, Grok 4.3 catalog, file-transfer plugin, `/steer` + `/side` commands, `gateway restart --force/--wait`, gateway config fail-closed, `OPENCLAW_SKIP_ONBOARDING`, timing-safe credential compare, COMSPEC/CLOUDSDK_PYTHON env blocking, tool profile restriction narrowing, workspace state-dir env block, and Gateway env file secrets preservation
- Added gotcha 6 to reference.md: `tools.exec`/`tools.fs` no longer implicitly widen restrictive profiles (`messaging`, `minimal`) — explicit `alsoAllow` required (v2026.4.29 breaking change)
- Added gotcha 28b to reference.md: invalid config now fails closed on startup/hot-reload; `openclaw doctor --fix` owns last-known-good repair (v2026.5.3 behavior change)
- Note: `.claude/commands/security-review.md` version checklist item (timing-safe compare, log sanitization, workspace env injection blocking) could not be written due to environment permission restrictions on the `.claude/` directory

## 2026-04-30 — OpenClaw 2026.4.24 → 2026.4.27

- Bumped guide baseline to **2026.4.27** — updated `.guide-version`, version callout in `content/docs/_index.md`, and prerequisite line in `content/docs/hardened-multi-agent.md`
- Added **Security & Hardening** atlas entries (2026.4.25–4.27): device token scope containment (pairing-only sessions cannot mutate operator tokens), session transcript redaction applied to persisted JSONL, opt-in outbound proxy routing (`proxy.enabled` / `proxy.proxyUrl`), managed LaunchAgent secrets loaded from owner-only env files instead of plist `EnvironmentVariables`, and media MIME sanitization hardening
- Added **Agents & Configuration** atlas entries: `agents.defaults.compaction.maxActiveTranscriptBytes` preflight compaction trigger (2026.4.26) and `models.pricing.enabled` for offline/restricted-network installs (2026.4.27)
- Added **Channels & Messaging** atlas entry: Tencent Yuanbao channel via `openclaw-plugin-yuanbao` external plugin (2026.4.27)
- Added **Sessions & Memory** atlas entries: asymmetric embedding config (`memorySearch.queryInputType` / `documentInputType`, 2026.4.26) and `dreaming.model` override for Dream Diary narrative subagents (2026.4.26)
- Added **Tools & Automation** atlas entries: `openclaw migrate` config importer (2026.4.26), `sandbox.docker.gpus` passthrough (2026.4.27), and `cron.jobs[].failureAlert.includeSkipped` (2026.4.27)
- Added **Deployment & Operations** atlas entries: `OPENCLAW_NO_AUTO_UPDATE=1` kill switch (2026.4.26), `openclaw matrix encryption setup` (2026.4.26), and `openclaw nodes remove --node` (2026.4.26)
- Added **Plugin System** atlas entries: `before_agent_finalize` hook (2026.4.25) and explicit `activation.onStartup` plugin manifest declarations (2026.4.27)
- Added Phase 6 deployment note on **`OPENCLAW_NO_AUTO_UPDATE=1`** in the Incident Response section — hold automatic package updates during incident recovery without editing config
- Added Phase 6 deployment note on **`models.pricing.enabled: false`** for air-gapped / restricted-network VPS installs that cannot reach OpenRouter or LiteLLM pricing catalogs at startup
- Note: `.claude/commands/security-review.md` could not be updated (write-protection hook blocks all writes to `.claude/`); the two new version checklist items (2026.4.25 and 2026.4.27) should be added manually

## 2026-04-27 — OpenClaw 2026.4.21 → 2026.4.24

- Phase 2 memory: `node-llama-cpp` is no longer bundled by default (2026.4.24) — added explicit `npx pnpm add node-llama-cpp` install step to local embedding setup and updated verification checklist accordingly
- Phase 2 memory: documented that dreaming is now fully decoupled from heartbeat (2026.4.23); added migration note to run `openclaw doctor --fix` for stale cron jobs
- Phase 2 memory: documented new `memorySearch.local.contextSize` config option for tuning local embedding context on RAM-constrained hosts (2026.4.23)
- Feature Atlas security: added 8 new hardening entries covering plugin integrity drift fail-closed, Control UI config endpoint auth, WhatsApp/group-chat prompt injection fencing, gateway config allowlist approach, exec-approval explicit enablement, MCP owner-tool privilege escalation fix, and browser SSRF policy in sandboxed sessions (2026.4.22–2026.4.24)
- Feature Atlas channels: added WhatsApp native reply quoting (`replyToMode`) and per-group/direct system prompts injected as `GroupSystemPrompt` context (2026.4.22)
- Feature Atlas tools: added Google Meet bundled plugin (personal auth, Chrome/Twilio, artifact/attendance exports), browser coordinate clicks, `browser.actionTimeoutMs` 60 s default, per-profile headless override, and Talk WebRTC realtime voice sessions (2026.4.24)
- Feature Atlas agents: added DeepSeek V4 Flash/Pro bundled catalog (V4 Flash is new onboarding default) and `agents.defaults.contextInjection: "never"` bootstrap control (2026.4.24)
- Feature Atlas memory: added `memorySearch.local.contextSize`, dreaming heartbeat-independence row, and hybrid search raw `vectorScore`/`textScore` exposure (2026.4.23–2026.4.24)
- Feature Atlas deployment: added gateway diagnostics export (2026.4.22), OTEL span export, Matrix self-device verification (`openclaw matrix verify self`), and node pairing `autoApproveCidrs` (2026.4.24)

## 2026-04-23 — OpenClaw 2026.4.15 → 2026.4.21

- Added Phase 3 security version notes for 2026.4.20 (dotenv `OPENCLAW_*` env key blocking from workspace `.env`; non-admin device pairing scope restriction; gateway tool mutation guard extended to cover per-agent `agents.list[]` overrides; WebSocket broadcast auth requires `operator.read` for chat/agent events; MCP stdio servers block interpreter-startup env keys like `NODE_OPTIONS`) and 2026.4.21 (`enforceOwnerForCommands` bypass via permissive `allowFrom` wildcard or empty `ownerAllowFrom` fixed)
- Added security review checklist items for versions ≥ 2026.4.20 and ≥ 2026.4.21 in `.claude/commands/security-review.md` (pending user permission approval — write was blocked by permission mode)
- Added 9 new rows to the Feature Atlas security section covering the 2026.4.20–2026.4.21 security hardening (dotenv blocking, device pairing scope, gateway tool guard extension, WebSocket broadcast auth, MCP env injection blocking, `enforceOwnerForCommands` fix)
- Added cron state/definition split row to Feature Atlas tools section: `cron/jobs.json` (definitions, stable) vs `cron/jobs-state.json` (runtime state, ephemeral) — since 2026.4.20
- Added `cron/jobs.json` row to Phase 7 migration overview table noting to copy definitions but skip `jobs-state.json` (auto-rebuilt on target)
- Added note to reference.md cron section explaining the `cron/jobs.json` vs `cron/jobs-state.json` split and migration guidance
- Bumped `.guide-version` to `2026.4.21`, updated "last reviewed against" callout in `content/docs/_index.md`, and updated prerequisite line in `content/docs/hardened-multi-agent.md`

## 2026-04-20 — OpenClaw 2026.4.14 → 2026.4.15

- Updated memory dreaming storage default: `dreaming.storage.mode` changed from `inline` to `separate` (2026.4.15) — dreaming phase blocks now land in `memory/dreaming/{phase}/YYYY-MM-DD.md` instead of being injected into daily memory files; Phase 2 documents the opt-out config for operators who relied on inline behavior
- Added GitHub Copilot as a memory search embedding provider to Phase 2 provider table and Feature Atlas
- Added LanceDB cloud storage support for durable memory indexes to Feature Atlas
- Added Control UI Model Auth status card (OAuth token health and provider rate-limit pressure at a glance) to Feature Atlas
- Added local model lean mode (`agents.defaults.experimental.localModelLean: true`) to Feature Atlas — drops heavyweight tools for weaker local-model setups
- Added v2026.4.15 security version note block to Phase 3 covering: exec approval secret redaction, gateway auth bearer resolved per-request (token rotation now immediately effective on HTTP without restart), MCP loopback constant-time comparison, workspace file symlink hardening, QMD memory path restriction closing a tool-policy bypass
- Added exec approval secret redaction, gateway auth per-request resolution, and workspace file symlink hardening rows to Feature Atlas Security section
- Note: `.claude/commands/security-review.md` v2026.4.15 checklist item could not be applied — write permission was not granted; the item to add is: `- [ ] Version ≥ 2026.4.15 (secrets redacted in exec approvals, gateway auth token rotation effective immediately on HTTP, workspace file symlink hardening, QMD memory path restriction)`

## 2026-04-16 — OpenClaw 2026.4.11 → 2026.4.14

- **Phase 3 security: 2026.4.12 version note added** — documents exec safe-bins hardening (busybox/toybox removed), approval list now fails closed on empty list, shell-wrapper/env-argv injection blocked, and gateway startup now rejects placeholder credentials copied from `.env.example`
- **Phase 3 security: 2026.4.14 version note added** — documents model-facing `config.patch`/`config.apply` blocked for all `openclaw security audit`-flagged flags (extending the 2026.4.7 exec write lock), browser SSRF enforced on snapshot/screenshot/tab routes, Control UI ReDoS fix (marked.js replaced with markdown-it), and doctor/systemd no longer re-embeds dotenv secrets on repair
- **Security review checklist updated** — added `Version ≥ 2026.4.12` and `Version ≥ 2026.4.14` checklist items covering the major security hardening in each release (note: permission was not granted to write this file, so this change was not applied)
- **Reference version compatibility table updated** — added 2026.4.12 entry (LM Studio provider, Active Memory improvements, security hardening) and 2026.4.14 entry (extended gateway-tool restriction, browser SSRF routes, ReDoS fix, doctor/systemd fix, Ollama streaming fix, sendPolicy fix)
- **Feature atlas updated** — added LM Studio bundled provider row (since 2026.4.12) and self-hosted private network opt-in row (since 2026.4.10) under Agents & Configuration; updated "Gateway config exec write lock" row to note the 2026.4.14 extension covering all security-audit-flagged flags
- **Version housekeeping** — bumped `.guide-version`, docs index, and hardened-multi-agent prerequisite line to `2026.4.14`

## 2026-04-13 — OpenClaw 2026.4.9 → 2026.4.11

- Updated version references to 2026.4.11 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` (mechanical housekeeping)
- Added Phase 3 security version note for 2026.4.10: browser/sandbox SSRF navigation hardening, exec preflight + host-media `toolsBySender` authorization, hook event trust (agent hook events marked untrusted), dreaming admin scope required for persistent `/dreaming` changes, gateway/pairing fail-closed for no-token device records
- Added **Active Memory** feature row to Feature Atlas Sessions & Memory table (2026.4.10): optional plugin that auto-surfaces relevant context before each reply without explicit "remember" prompts
- Added **Dreaming ChatGPT import + memory-wiki** feature row to Feature Atlas Sessions & Memory table (2026.4.11): ChatGPT import ingestion, `Imported Insights` and `Memory Palace` diary subtabs
- Added version compatibility table entries for 2026.4.2 through 2026.4.11 in `content/docs/reference.md`, covering breaking exec YOLO default (4.2), legacy config alias removal (4.5), exec env sanitization + webhook-ingress (4.7), SSRF/CRLF fixes (4.9), Active Memory + exec-policy command + security hardening (4.10), and Dreaming memory-wiki + asyncCompletion schema fix (4.11)
- **Note:** `.claude/commands/security-review.md` version ≥ 2026.4.10 checklist entry was not added — write permission was denied during this run; add manually: `- [ ] Version ≥ 2026.4.10 (browser/sandbox SSRF hardening, exec preflight + host-media auth via toolsBySender, hook event trust, dreaming admin scope required)`

## 2026-04-09 — OpenClaw 2026.4.5 → 2026.4.9

- Updated version references to 2026.4.9 in `.guide-version`, docs index, and hardened-multi-agent prerequisites (mechanical housekeeping)
- Added Phase 3 security version note for 2026.4.7: extended host exec env sanitization (Java, Rust, Cargo, Git, Kubernetes, cloud creds, Helm vars blocked); gateway config write lock preventing model turns from weakening exec approval policy (safeBins, strictInlineEval); /allowlist owner-auth requirement; fetch redirect body drop on 307/308 cross-origin; browser SSRF redirect tracking; runtime event trust (notifyOnExit, ACP relays, wake-hook marked untrusted); ClawHub plugin archive SHA-256 verification; gateway auth session invalidation on token rotation
- Added Phase 3 security version note for 2026.4.9: browser SSRF interaction-bypass fix (blocked-destination checks re-run after click/evaluate navigations); workspace .env blocked from overriding runtime-control env vars; remote node exec events marked untrusted; plugin onboarding auth isolation; basic-ftp forced to 5.2.1 for CRLF injection fix
- Updated Phase 2 dreaming tooling to document `rem-harness --path` for grounded REM historical backfill (2026.4.9); added note about Control UI diary view
- Added Phase 2 version note for pluggable compaction provider registry (`agents.defaults.compaction.provider`, 2026.4.7)
- Feature Atlas — Sessions & Memory: added Dreaming REM historical backfill and Dreaming diary view rows (2026.4.9); added Pluggable compaction provider row (2026.4.7)
- Feature Atlas — Agents & Configuration: added System prompt override row (`agents.defaults.systemPromptOverride`, 2026.4.7)
- Feature Atlas — Tools & Automation: added `openclaw infer` CLI hub and Webhook ingress plugin rows (2026.4.7)
- Feature Atlas — Security & Hardening: added Runtime event trust hardening, Plugin archive integrity, Gateway config exec write lock, and Dotenv runtime-control env blocking rows (2026.4.7–2026.4.9)
- Note: security-review.md version checklist items for 2026.4.7 and 2026.4.9 could not be written — the `.claude/commands/` path was blocked by the automated environment's permission system despite being listed as an allowed path in CLAUDE.md

## 2026-04-06 — OpenClaw 2026.4.1 → 2026.4.5

- Added version notes for 2026.4.2 security changes to Phase 3: exec now defaults to YOLO mode (security=full, ask=off) for host exec, gateway session kill scope enforcement, channel setup plugin hardening, additional exec env injection blocks, dotenv OPENCLAW_PINNED_PYTHON protection, and transport policy centralization
- Added version notes for 2026.4.5 security changes to Phase 3: plugin tool allowlists enforced and fail-closed on `before_tool_call` crash, `/allowlist` requires owner access, SSRF redirect bypass blocked, plugin route scope fix, Claude CLI env isolation, device pairing hardening, and legacy config alias removal (`agents.*.sandbox.perSession`, `browser.ssrfPolicy.allowPrivateNetwork`, `hooks.internal.handlers`, channel `allow` toggles)
- Added Memory Dreaming section to Phase 2: covers the new experimental background memory promotion feature (light/deep/REM phases), basic config (`dreaming.enabled`, `dreaming.frequency`), aging controls (`recencyHalfLifeDays`, `maxAgeDays`), and CLI tooling (`rem-harness`, `promote-explain`)
- Added Amazon Bedrock embeddings provider to Phase 2 memory search providers table (Titan, Cohere, Nova, TwelveLabs; AWS credential-chain auto-detection)
- Added `compaction.notifyUser` version note to Phase 2 (opt-in suppression of the compacting notice, since 2026.4.2)
- Updated Feature Atlas Sessions & Memory table: added Amazon Bedrock embeddings, memory dreaming (enabled/frequency), dreaming aging controls, dreaming REM tooling, and compaction notifyUser rows
- Updated Feature Atlas Channels table: added `contextVisibility` per-channel config (filter supplemental context by sender allowlist)
- Updated Feature Atlas Tools table: added `video_generate` (native, xAI/Wan/Runway providers), `music_generate` (native, Google Lyria/MiniMax), and ComfyUI workflow plugin rows
- Updated Feature Atlas Internals table: added `before_agent_reply` hook (short-circuit LLM with synthetic replies, since 2026.4.2); updated plugin hook count in diagram from 4 to 6

## 2026-04-02 — OpenClaw 2026.3.28 → 2026.4.1

- Added SearXNG as a self-hosted `web_search` provider option in Phase 5, with config example showing `provider: "searxng"` and `searxng.host` — no API key required, queries stay on-prem (v2026.4.1)
- Added `memorySearch.qmd.extraCollections` note in Phase 2 QMD section for per-agent cross-agent session search without flattening all collections into a shared namespace (v2026.3.31)
- Added `agents.defaults.params` global default provider parameters entry to the Feature Atlas and Reference config quick reference (v2026.4.1)
- Added QQ Bot bundled channel plugin row to Feature Atlas Channels table with `channels.qqbot` config key (v2026.3.31)
- Added WhatsApp emoji reactions row to Feature Atlas Channels table with `reactionLevel` config key (v2026.3.31 + v2026.4.1)
- Added `cron --tools` per-job tool allowlist feature to Feature Atlas and Reference, with CLI example showing how to restrict cron jobs to specific tools (v2026.4.1)
- Added `openclaw flows list|show|cancel` background task flow control to Feature Atlas Tools section and Reference useful commands (v2026.3.31)
- Added `QMD cross-agent collections` row to Feature Atlas Sessions & Memory table (v2026.3.31)
- Added three security feature rows to Feature Atlas Security table: exec env injection blocking, plugin install fail-closed, and gateway auth hardening (v2026.3.31)
- Updated Reference tool list to reflect expanded `web_search` provider support (SearXNG, xAI, and others)
- Added version compatibility rows for 2026.3.31 (breaking changes summary) and 2026.4.1 (new features) in Reference version notes table
- Bumped `.guide-version` to `2026.4.1`, updated "last reviewed against" callout in `content/docs/_index.md`, and updated prerequisite line in `content/docs/hardened-multi-agent.md`

## 2026-03-30 — OpenClaw 2026.3.24 → 2026.3.28

- Updated version references to 2026.3.28 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md` (mechanical housekeeping)
- Added `openclaw config schema` command (new in 2026.3.28) to the Config Validation section and Useful Commands in `reference.md`, and as a new row in the Feature Atlas Agents & Configuration table
- Updated `tools.sandbox.tools.alsoAllow` gotchas in `reference.md`: the key is now honored as of 2026.3.28 (previously documented as non-functional); users on older versions still need the full `allow` list
- Added async `requireApproval` to `before_tool_call` plugin hook documentation in `reference.md` Plugin Hooks table and Feature Atlas internals table — plugins can now pause tool execution and prompt for user approval via exec overlay, Telegram, Discord, or `/approve`
- Added MiniMax `image-01` image generation provider support to Feature Atlas Tools & Automation image-gen plugin row (2026.3.28)
- Added version entry for 2026.3.28 to the Version Compatibility table in `reference.md`, including the breaking Config/Doctor migration change: legacy config keys older than two months now fail validation instead of being silently rewritten; run `openclaw doctor --fix` on the old version before upgrading old configs
- Added Config/Doctor breaking change as gotcha #28a in `reference.md`
- Added version ≥ 2026.3.28 checklist item to `.claude/commands/security-review.md` noting that `openclaw security audit` now recognizes Gemini, Grok/xAI, Kimi, Moonshot, and OpenRouter credentials (write was blocked by session permissions — requires manual addition of: `- [ ] Version ≥ 2026.3.28 (security audit now recognizes Gemini, Grok/xAI, Kimi, Moonshot, OpenRouter credentials)`)

## 2026-03-26 — OpenClaw 2026.3.13-1 → 2026.3.24

- **Security hardening (2026.3.22)**: Added version note to Phase 3 documenting `jq` removal from default exec safe-bin allowlist, new `tools.exec.strictInlineEval` option, exec macOS allowlist spoofing hardening, gateway auth scope + loopback hop fixes, voice-call webhook pre-auth body limits (64 KB/5 s), and device pairing profile binding fix (`GHSA-7jrw-x62h-64p8`)
- **Security hardening (2026.3.23–2026.3.24)**: Added version note to Phase 3 for sandbox media dispatch `mediaUrl`/`fileUrl` alias bypass fix and canvas/admin-scope gateway auth hardening
- **Security review checklist**: Added version ≥ 2026.3.22 and ≥ 2026.3.24 checklist items to `.claude/commands/security-review.md` (note: write was permission-blocked in this run — entries need manual verification)
- **Feature Atlas — Security**: Added `tools.exec.strictInlineEval` (exec inline eval hardening, since 2026.3.22) and marketplace manifest security (reject remote manifests that expand outside repo, since 2026.3.22)
- **Feature Atlas — Tools**: Updated web search providers row to include Exa, Tavily, and Firecrawl as bundled plugins (since 2026.3.22); added native `image_generate` tool row with `agents.defaults.imageGenerationModel.primary` config key (since 2026.3.22); added `before_dispatch` plugin hook row (since 2026.3.24)
- **Feature Atlas — Agents**: Added per-agent thinking/reasoning/fast defaults row (`agents.list[].defaults.think`, since 2026.3.22) and native image generation model config row
- **Feature Atlas — Internals**: Added Plugin SDK row documenting migration from `openclaw/extension-api` to `openclaw/plugin-sdk/*` (since 2026.3.22)
- **Node.js minimum floor**: Updated Phase 1, Pragmatic Single Agent, feature atlas, and reference version notes from Node.js 22.16.0+ to 22.14+ (Node 24 recommended), reflecting the floor reduction in 2026.3.24
- **Reference version notes**: Added entries for 2026.3.22 and 2026.3.24 to the version compatibility table

## 2026-03-16 — OpenClaw 2026.3.11 → 2026.3.13-1

- Updated guide baseline version to 2026.3.13-1 in `.guide-version`, docs index, and hardened-multi-agent prerequisite line
- Added security-review checklist item for ≥ 2026.3.12 covering workspace plugin auto-load disabled, exec approval Unicode/obfuscation hardening, `/config`+`/debug` owner-only enforcement, device pairing bootstrap token improvements, and gateway auth scope fixes
- Added Phase 3 version note for 2026.3.12 documenting all CVE-tagged security fixes (GHSA-99qw-6mr3-36qr, GHSA-pcqg-f7rg-xfvv, GHSA-9r3v-37xh-2cf6, GHSA-f8r2-vg7x-gh8m, GHSA-r7vr-gr74-94p8, GHSA-2pwv-x786-56f8, GHSA-rqpp-rjj8-7wv8, GHSA-jv4g-m82p-2j93/GHSA-xwx2-ppv2-wx98)
- Added Phase 2 memory version note for new `agents.defaults.compaction.postIndexSync` and `agents.defaults.memorySearch.sync.sessions.postCompactionForce` config options (2026.3.12)
- Updated Node.js minimum version requirement from 22+ to 22.16.0+ in Phase 1, pragmatic-single-agent guide, to match the runtime guard enforced since 2026.3.13-1
- Added Phase 6 Docker notes: `OPENCLAW_TZ` timezone environment variable support and warning against passing secrets as Docker build args (token leak fix from 2026.3.13-1)
- Added Signal `groups` config block to Phase 6 Signal config example and noted schema support added in 2026.3.13-1
- Fixed session key format throughout the guide: `:dm:` → `:direct:` in sessions.md, architecture.md, phase-4-multi-agent.md, and google-chat.md (correcting a long-standing documentation error confirmed by upstream fix in 2026.3.13-1)
- Added version table entries for 2026.3.12 and 2026.3.13-1 to reference.md

## 2026-03-12 — OpenClaw 2026.3.8 → 2026.3.11

- Added version ≥ 2026.3.11 checklist item to security-review.md covering the cross-site WebSocket hijacking fix (GHSA-5wcw-8jjv-m286) in trusted-proxy mode, secret file symlink hardening, and plugin/session auth fixes
- Added cron delivery breaking change gotcha to reference.md (2026.3.11): isolated cron jobs can no longer notify via ad hoc `message` tool calls or fallback main-session summaries; migrate to `delivery.mode: "announce"` and run `openclaw doctor --fix` for legacy cron storage migration
- Updated phase-2-memory.md provider table: `gemini-embedding-2-preview` is now available (2026.3.11+) with configurable output dimensions
- Added version note to phase-2-memory.md `extraPaths` section: opt-in multimodal image/audio indexing is now available with the `gemini` provider using `gemini-embedding-2-preview` (2026.3.11+)
- Bumped guide version to 2026.3.11 in `.guide-version`, `content/docs/_index.md`, and `content/docs/hardened-multi-agent.md`

## 2026-03-09 — OpenClaw 2026.3.2 → 2026.3.8

- Updated Brave Search plan name from "Data for Search" to "Search" (plan was renamed upstream; free tier includes $5/month credits)
- Added `brave.mode: "llm-context"` opt-in config to Phase 5 web search — calls Brave's LLM Context endpoint and returns grounding snippets with source metadata
- Added `agents.defaults.compaction.postCompactionSections` config option to Phase 2 compaction docs — lets deployments choose which AGENTS.md sections are re-injected after compaction
- Added `openclaw backup create` / `openclaw backup verify` CLI commands to Phase 7 migration as the recommended backup method, alongside the existing manual tar approach
- Added `OPENCLAW_EXTENSIONS` build arg documentation to Custom Sandbox Images — pre-bakes bundled extension npm dependencies into Docker images for faster, more reproducible container starts
- Added Version ≥ 2026.3.7 security checklist item to `/security-review`: ACP `/acp spawn` sandbox bypass via command-path was closed
- Bumped guide version to 2026.3.8 across `.guide-version`, docs index callout, and hardened-multi-agent prerequisite line

## 2026-03-03

### Guide updated for OpenClaw 2026.2.22 → 2026.3.2

- Added tool profile default note (`tools.profile: "messaging"`) to Phase 1
- Documented SSRF policy key rename (`allowPrivateNetwork` → `dangerouslyAllowPrivateNetwork`), exec obfuscation detection, config snapshot redaction, and exec trusted dirs hardening (2026.2.23–2026.2.25)
- Documented ACP sandbox bypass fix, gateway WebSocket security, workspace FS hardening, LaunchAgent `Umask=077`, plugin HTTP auth changes, and multi-platform reaction auth (2026.2.26–2026.3.2)
- Updated Phase 6 deployment with LaunchAgent plist permission guidance
- Updated reference config with new options
- Updated Docker isolation setup script

### Guide updated for OpenClaw 2026.2.19 → 2026.2.22

- Documented shell startup-file env injection blocking, heredoc body expansion token blocking, and per-segment shell allowlist evaluation (2026.2.21)
- Documented Control UI secure context enforcement, Tailscale header auth scoping, sandbox browser container hardening, and TTS provider switching opt-in (2026.2.21)
- Documented `config get` credential redaction, `safeBins` trusted directory changes, `sessions_history` token redaction, `groupPolicy: "allowlist"` fail-closed behavior (2026.2.22)
- Added new security audit findings: `open_groups_with_runtime_or_fs`, `allow_commands_dangerous`
- Updated reference config: compaction `reserveTokens`/`keepRecentTokens`, subagent `announceTimeoutMs`, `safeBinTrustedDirs`

### Signal groups and version reference fixes

- Fixed Signal group configuration guidance in Phase 3 and reference
- Corrected version references across docs
- Updated example config for consistency

## 2026-02-20

### Guide updated for OpenClaw 2026.2.17 → 2026.2.19

- Documented gateway token auto-generation default behavior
- Added SSRF hardening notes for IPv6 transition addresses (NAT64, 6to4, Teredo)
- Updated browser SSRF policy documentation (`browser.ssrfPolicy`)
- Added plugin/hook path containment enforcement notes

### Recipes, corrections, and content-guard improvements

- Added knowledge vault and morning briefing recipes
- Fixed content-guard plugin for group messaging scenarios
- Updated content-guard tests for edge cases
- Clarified group messaging security guidance in Phase 3 and Phase 4
- Corrected and updated example configs (`openclaw-basic.json`, `openclaw-pragmatic.json`)
- Updated custom sandbox image documentation and reference

### Custom sandbox images

- Added `content/docs/custom-sandbox-images.md` — building, deploying, and using custom Docker images
- Added `scripts/custom-sandbox/` — Dockerfile and build script
- Updated Docker isolation scripts and reference docs
