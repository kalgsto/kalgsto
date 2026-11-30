# AI Agent Harnesses, MCP Infrastructure & Deterministic Tooling

I design and ship multi-surface AI agent harnesses, ground-truth Model Context Protocol (MCP) servers, and deterministic verification pipelines that keep LLM systems accurate across long-running engineering workflows.

My work focuses on three practical failure modes in production agent setups: **context rot and instruction dilution**, **monolithic memory overwrite loss (Context Collapse)**, and **schema or offset hallucinations over complex engine data**.

## Featured Systems & Open-Source Repositories

### 1. [Daily Reflection for Self-Improving AI Agents](https://github.com/kalgsto/daily-reflection-ai-agents)
**Live Essay:** [kalgsto.github.io/daily-reflection-ai-agents](https://kalgsto.github.io/daily-reflection-ai-agents/) | **Raw Agent Spec:** [AGENT_HARNESS_BLUEPRINT.md](https://kalgsto.github.io/daily-reflection-ai-agents/AGENT_HARNESS_BLUEPRINT.md)

Practical context organization and daily (or on-demand) reflection pattern for existing off-the-shelf AI assistants -- no custom agents to build and no runaway overnight token loops:
- **Four-Ring Progressive Disclosure:** Separates always-loaded routing pointers (`~5,000` tokens across global rules), domain-scoped atomic memories (`<= 2,500` tokens per file), on-demand task skills, and external ground-truth MCP/notebook stores.
- **Closed-Loop Evolution Ledger:** Tracks explicit user corrections and silent tool-retry trajectories in `evolution_ledger.json`, requiring pre-patch backups, confirm-first surgical diffs, 3-run post-apply verification windows, `wontfix` memory, and deterministic `banned_regression_tokens` checks.
- **Cross-Stack Agent Ingestion:** Ships a zero-boilerplate `AGENT_HARNESS_BLUEPRINT.md` and `llms.txt` index so collaborators on Gemini Web, Google Antigravity, Claude Code, Cursor, Windsurf, or GitHub Copilot can run a read-only diagnostic audit on their own environments.

### 2. [Shared AI Skills (`Shared_AI_Skills`)](https://github.com/kalgsto/Shared_AI_Skills)
Modular, cross-surface `SKILL.md` packages for Gemini Web and Google Antigravity (`v1.2.0`):
- **`self-evolution-auditor`:** Daily 24-hour trace reflection, 4-layer deduplication across cloud memories and synced local IDE rules, weekly precision telemetry, and multi-file skill preservation.
- **`local-file-drive-collector`:** PowerShell 7.6 snapshot generator with automatic credential redaction (`<REDACTED>`), SHA-256 manifests, and sync-safe cloud staging.
- **`github-repo-publishing`:** Public-repo leak gates, [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) + [SemVer](https://semver.org/) release automation, and guarded GitHub CLI squash-merge workflows.
- **`starfield-xedit-reference`:** Multi-file Creation Engine 2 plugin, master-ceiling, `BSArch v1.1 x64`, and `JvInterpreter` Pascal crash-prevention reference (`v4.1.5s`).

### 3. Production Ground-Truth MCP Server & Sharded Corpus (Cloud Run + FastMCP)
Remote OAuth 2.1 **FastAPI + FastMCP** server over Streamable HTTP backed by an offline Python + PowerShell 7 ETL pipeline (shared with a multi-developer collaborator group):
- **Hybrid Hot/Cold Indexing:** Compiles **204** engine and plugin packages (**5,557** structured JSON, decompiled script, and TSV shards capped at `<= 2 MB`), **6,788** engine settings (`4,366` mapped to runtime cross-references), and **910,630** mapped 64-bit executable RVAs (`221` headless Ghidra 12.2 symbol, RTTI vtable, and string-xref shards) into a `SQLite` hot index paired with on-demand cloud object storage retrieval.
- **Deterministic Validation Tools:** Exposes cross-plugin override-chain inspection, game-setting lookup, archive/script search, and byte-accurate release-copy validators so connected AI agents query verified ground truth instead of guessing record layouts or offsets.
- **Idempotent Delta Pipeline:** Checksums upstream inputs and exits early when nothing changed, skipping redundant `SQLite` rebuilds, bucket syncs, and container deployments.

## Developer Tooling & VS Code Extensions

- **[Starfield-Log-Buttons](https://github.com/kalgsto/Starfield-Log-Buttons):** VS Code extension for live-streaming `Papyrus.0.log` with status-bar filter controls, clickable timestamps, and autoscroll locking.
- **[starfield_plugins-txt_vscodeextension](https://github.com/kalgsto/starfield_plugins-txt_vscodeextension):** High-contrast syntax highlighting, `Alt+X` load-order toggling, and real-time active plugin counters for `plugins.txt`.
- **[starfield-bat-file-syntax-highlighter](https://github.com/kalgsto/starfield-bat-file-syntax-highlighter):** Dedicated VS Code grammar for Creation Engine console batch scripts.

## Technical Stack

- **Agent & Context Engineering:** Model Context Protocol (`FastMCP`, Streamable HTTP, OAuth 2.1), `AGENTS.md` / `SKILL.md` harness design, Gemini Web & Google Antigravity orchestration, deterministic evaluation gates.
- **Backend, Systems & Automation:** Python (`FastAPI`, `SQLite`, `zlib`/`LZ4` parsers), PowerShell 7.6 (`pwsh`), Rust / Tauri v2 desktop tooling, JavaScript / Node.js (`118`-test stateless compiler harness), Git / GitHub CLI, Google Cloud Run & Cloud Storage.
- **Reverse Engineering & Data Pipelines:** Headless Ghidra 12.2 (`PyGhidra`, RTTI/vtable & RVA indexing), PE64 executable & structured plugin parsing, `xEdit` (`JvInterpreter` Pascal).
