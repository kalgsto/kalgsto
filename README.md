# AI Agent Harnesses, Reusable Skills & Deterministic Tooling

I design and ship multi-surface AI agent harnesses, portable Agent Skills, ground-truth Model Context Protocol (MCP) servers, and deterministic developer tools that keep LLM workflows accurate across long-running engineering projects.

My work focuses on practical reliability in real-world agent setups: **epistemic grounding**, **dark-first low-density UI/UX**, **zero-friction cross-device publishing**, and **outside-the-loop verification**.

---

## Reusable AI Agent Skills (1-Command Install)

### [Shared_AI_Skills](https://github.com/kalgsto/Shared_AI_Skills) (`v2.3.0`)
Self-contained, cold-start-portable `SKILL.md` packages for Gemini, Google Antigravity, Claude Code, Cursor, Windsurf, and compatible agent harnesses, including a **1-tap GitHub Actions skill publisher** (`templates/publish-skill.yml`) that validates public hygiene, updates docs, tags SemVer, and publishes Releases from a phone or laptop in a single paste.

**Quick Install (choose your setup):**

```bash
# 1-command CLI install (Antigravity, Claude Code, Cursor, Windsurf, Codex)
npx skills add kalgsto/Shared_AI_Skills

# Or install a single skill directly
npx skills add kalgsto/Shared_AI_Skills --skill ui-ux-craft
```

```powershell
# PowerShell 7 (zero Node.js required - copies all skills to ~/.gemini/skills)
git clone --depth 1 https://github.com/kalgsto/Shared_AI_Skills.git "$env:TEMP\Shared_AI_Skills"
Get-ChildItem -LiteralPath "$env:TEMP\Shared_AI_Skills\skills" -Directory | Copy-Item -Destination "$env:USERPROFILE\.gemini\skills" -Recurse -Force
```

*Using Gemini Web?* Download the [latest release archive](https://github.com/kalgsto/Shared_AI_Skills/releases/latest) and upload any `skills/<skill-name>/` folder directly in **Skills Manager**.

| Skill | What It Adds |
| :--- | :--- |
| **`ui-ux-craft`** | Dark-first low-density (`60-68ch`) ergonomics, grayscale/black-toner printability, `390x844` mobile responsiveness, WCAG 2.2 AA tooltips, OKLCH color systems, 4 automated browser verification gates, and a portable `always_on` rule template. |
| **`epistemic-discipline`** | Strict primary-source verification, explicit `UNVERIFIED` labeling, direct premise correction, technical terminology coaching, exact UI click-paths, and a portable `always_on` rule template. |
| **`github-repo-publishing`** | Cold-Start Stranger skill portability checks, public-only repo hygiene, SemVer releases, and the portable **1-tap GitHub Actions `workflow_dispatch` skill publisher** (`templates/publish-skill.yml`). |
| **`agent-self-improvement`** | Continuous AI agent learning: reflection audits, `evolution_ledger.json` drift tracking, falsifiable 3-run predictions, and backup-safe skill patching. |
| **`notebooks-first-research`** | Grounding-first research workflow prioritizing curated reference notebooks before open-web search. |
| **`local-file-drive-collector`** | PowerShell 7 snapshot collector with automatic credential redaction and SHA-256 manifests. |
| **`universal-discord-output`** | Character-capped, clean Markdown formatting for Discord announcements, release notes, and changelogs. |

Looking for Creation Engine 2 / xEdit modding skills? See the dedicated **[Starfield-AI-Skills](https://github.com/kalgsto/Starfield-AI-Skills)** (`v1.0.0`) repository.

---

## Featured Tools & Architecture

### 1. [Gemini Full Session Exporter](https://github.com/kalgsto/Gemini-Full-Session-Exporter) (`v1.4.0`)
**[1-Click Install (Tampermonkey / Violentmonkey)](https://raw.githubusercontent.com/kalgsto/Gemini-Full-Session-Exporter/main/gemini-full-session-exporter.user.js)**

Exports full Google Gemini sessions (including Task-mode thinking steps, standard thoughts, uploaded screenshots, generated images, Canvas chips, and attachment badges) with zero external dependencies:
- **Dark-First, Low-Density Exports:** Offline HTML archive and direct PDF export using a comfortable `64-65ch` reading measure, plus a **Light (Print)** mode tuned for black-toner grayscale printers.
- **1-Click Privacy Scrub (`Clean` Toggle):** Automatically redacts emails, phone numbers, local user paths, API tokens/JWTs, IP addresses, custom terms, and optional thinking panels or clock timestamps.
- **Cross-Device Ergonomics:** Isolated Shadow DOM toolbar with click-and-drag (desktop), tap-and-hold (mobile/touch), keyboard arrow nudging, `localStorage` position persistence, and WCAG 2.2 AA custom tooltips.

### 2. [Discord DOM Scroll Capture](https://github.com/kalgsto/discord-dom-capture) (`v2.0.1`)
**[1-Click Install (Tampermonkey / Violentmonkey)](https://raw.githubusercontent.com/kalgsto/discord-dom-capture/main/discord-dom-capture.user.js)**

Zero-API, zero-token Discord Web (`discord.com`, `ptb`, `canary`) DOM scroll-capture userscript exporting AI-ready Markdown and self-contained offline HTML archives:
- **True-to-Discord Offline HTML Reader:** Onyx, Ash, and Light themes, Compact/Cozy toggle, live search, author filter, jump-to-reply navigation, deduplicated role color/gradient classes, animated reactions, lazy media loading, expired-CDN fallback, keyboard accessibility, mobile responsiveness, and grayscale-safe `@media print` styling.
- **AI-Ready Markdown & Client-Side Redaction:** Uniform CRLF Markdown with nested Discord headings (`####`–`######`), reply context, embeds, attachments, and built-in secret redaction across both Markdown and HTML outputs.
- **Direct Folder Drop & IndexedDB Link Cache:** Shadow DOM capture HUD with File System Access API folder drops (plus standard browser download fallback), Restore Last Drop, and persistent per-server channel/user link resolution.
### 3. [Daily Reflection for Self-Improving AI Agents](https://github.com/kalgsto/daily-reflection-ai-agents) (`v1.0.3`)
**Live Essay:** [kalgsto.github.io/daily-reflection-ai-agents](https://kalgsto.github.io/daily-reflection-ai-agents/) | **Raw Agent Spec:** [AGENT_HARNESS_BLUEPRINT.md](https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md)

Stack-agnostic architecture specification replacing hot-path self-editing with offline reflection and outside-the-loop verification:
- **Four-Ring Progressive Disclosure:** Separates always-loaded routing pointers, domain-scoped atomic memories, on-demand task skills, and external ground-truth MCP/notebook stores.
- **Closed-Loop Evolution Ledger:** Tracks user corrections and silent tool-retry trajectories in `evolution_ledger.json` with pre-patch backups, confirm-first diffs, 3-run verification windows, and regression token bans.
- **Cross-Stack Ingestion:** Ships `AGENT_HARNESS_BLUEPRINT.md` and `llms.txt` so agents on Gemini, Antigravity, Claude Code, Cursor, Windsurf, or GitHub Copilot can audit their own setups read-only.

### 4. [AI Cryptanalysis, Elliptic Curves & The 2027 PQC Sprint](https://github.com/kalgsto/ai-cryptanalysis-pqc-2027) (Updated Daily)
**Live Interactive Dossier:** [kalgsto.github.io/ai-cryptanalysis-pqc-2027](https://kalgsto.github.io/ai-cryptanalysis-pqc-2027/) | **Raw Agent Spec:** [llms.txt](https://kalgsto.github.io/ai-cryptanalysis-pqc-2027/llms.txt)

Zero-dependency primary-source technical briefing separating verified December 2026 frontier AI cryptographic disclosures from unsubstantiated rumors and tracking Q1 2027 WebPKI `ECDSA P-256` CA distrust cutoffs:
- **Epistemic Fact-Check Ledger & Chronology:** Grades every government advisory, root-program cutoff, AI lab safeguard update, and viral claim (`CONFIRMED`, `UNVERIFIED`, `DISPUTED`, `FALSE`) strictly against primary documents.
- **Public-Leak Crisis Stress-Test & Operator Playbook:** Models `0-72h`, `Days 4-30`, and `Months 2-12` operational fallout across hybrid TLS 1.3 (`X25519MLKEM768`), Windows Schannel, SSL-decrypting proxies, WebPKI CAs, SSH/JWT/Passkeys, and `secp256k1` UTXO classes, paired with a read-only OpenSSL 3.5+ and PowerShell 7 self-audit command builder.
- **Dark-First, Print-Safe & Agent-Digestible:** Built with OKLCH perceptual tokens, `65ch` reading measure, WCAG 2.2 SC 1.4.13 accessible tooltips, black-toner `@media print` styling, URL hash deep-linking, and a daily-refreshed `llms.txt` companion.

### 5. Ground-Truth MCP Server & Sharded Corpus (Cloud Run + FastMCP)
Remote OAuth 2.1 **FastAPI + FastMCP** server over Streamable HTTP backed by an offline Python + PowerShell 7 ETL pipeline:
- **Hybrid Hot/Cold Indexing:** Compiles structured plugin shards, mapped engine settings, and headless Ghidra 12.2 symbol/RTTI/string-xref shards into a `SQLite` hot index paired with on-demand cloud object storage retrieval.
- **Deterministic Validation Tools:** Exposes N-way conflict diffs, cross-plugin override chains, engine setting lookups, and byte-accurate release-copy validators so connected agents query verified ground truth instead of guessing.

---

## Starfield Engineering, Modding Tools & VS Code Extensions

- **[Starfield-AI-Skills](https://github.com/kalgsto/Starfield-AI-Skills) (`v1.0.0`):** Dedicated Starfield Creation Engine 2 and xEdit / SF1Edit (`v4.1.5s`) modding skills (`npx skills add kalgsto/Starfield-AI-Skills`).
- **[Starfield-Session-Snapshot](https://github.com/kalgsto/Starfield-Session-Snapshot) (`v0.1.2`):** Cross-platform Rust + `egui` system-tray runtime log and environment snapshot tool for Starfield modders.
- **[Starfield-SafeSave](https://github.com/kalgsto/Starfield-SafeSave) (`v1.0.0`):** SFSE C++ plugin for script-safe saving in Starfield.
- **[Starfield-Log-Buttons](https://github.com/kalgsto/Starfield-Log-Buttons):** VS Code extension for live-streaming `Papyrus.0.log` with status-bar filters, clickable timestamps, and autoscroll locking.
- **[starfield_plugins-txt_vscodeextension](https://github.com/kalgsto/starfield_plugins-txt_vscodeextension):** High-contrast syntax highlighting, `Alt+X` load-order toggling, and active plugin counters for `plugins.txt`.
- **[starfield-bat-file-syntax-highlighter](https://github.com/kalgsto/starfield-bat-file-syntax-highlighter):** Dedicated VS Code grammar for Creation Engine console batch scripts.

---

## Technical Stack

- **AI & Agent Infrastructure:** Model Context Protocol (FastMCP / FastAPI), Cloud Run, Gemini, Google Antigravity, GitHub Actions automation, Playwright/Chromium verification gates
- **Languages & Tooling:** PowerShell 7, Python, Rust (`egui` / Tauri v2), C++ (SFSE / CommonLibSF), JavaScript/HTML/CSS (OKLCH / WCAG 2.2 AA), SQLite, Ghidra 12.2, xEdit / SF1Edit