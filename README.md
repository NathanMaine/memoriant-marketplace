<p align="center">
  <h1 align="center">Memoriant Marketplace</h1>
  <p align="center">Curated Claude Code plugins for patent workflow, code quality, architecture, compliance, and developer experience.</p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/plugins-11-blue" alt="11 Plugins" />
  <img src="https://img.shields.io/badge/categories-8-green" alt="8 Categories" />
  <img src="https://img.shields.io/badge/platform-Claude_Code-8A2BE2" alt="Claude Code" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT" />
</p>

<!-- current-status:start -->
## Current status

Last update applied: 2026-12-30.

**Changed in this update**

- Added help for installs that fail with `Host key verification failed`.
- Corrected the description of the voice test plugin.

**Checked**

- The voice test plugin installs over HTTPS.

**Not checked**

- The other plugins.
<!-- current-status:end -->

## Add This Marketplace

```bash
/plugin marketplace add NathanMaine/memoriant-marketplace
```

Then install any plugin:

```bash
/plugin install memoriant-patent-skills@memoriant-marketplace
```

---

### If an install fails with `Host key verification failed`

Claude Code may fetch a plugin over SSH. Either set up SSH for GitHub, or tell git to use HTTPS:

```bash
git config --global url."https://github.com/".insteadOf git@github.com:
```

This applies to all your GitHub SSH addresses, including pushes.

## Plugins by Category

### Legal & Intellectual Property

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-patent-skills](https://github.com/NathanMaine/memoriant-patent-skills)** | `/plugin install memoriant-patent-skills@memoriant-marketplace` | Full patent workflow: prior art search (USPTO 7-step), patentability analysis (101-112), application drafting (provisional/non-provisional/PCT), review, and diagram generation. 6 skills + 4 agents. |

### Code Quality

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-test-coverage-skill](https://github.com/NathanMaine/memoriant-test-coverage-skill)** | `/plugin install memoriant-test-coverage-skill@memoriant-marketplace` | AST-powered test coverage analysis. Scans source and test directories, identifies untested functions, and generates test skeletons automatically. |

### Architecture

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-architecture-review-skill](https://github.com/NathanMaine/memoriant-architecture-review-skill)** | `/plugin install memoriant-architecture-review-skill@memoriant-marketplace` | Accepts architecture briefs and generates structured design reviews with risk assessments, open questions, and compliance checklists. |

### Documentation

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-docforce-skill](https://github.com/NathanMaine/memoriant-docforce-skill)** | `/plugin install memoriant-docforce-skill@memoriant-marketplace` | Detects documentation drift by comparing code and config against docs. Finds stale documentation with severity labeling and evidence logging. |

### Developer Experience

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-env-bootstrap-skill](https://github.com/NathanMaine/memoriant-env-bootstrap-skill)** | `/plugin install memoriant-env-bootstrap-skill@memoriant-marketplace` | Scans a project folder and generates a bootstrap script and onboarding checklist for new developer environments. |
| **[memoriant-screen-recorder-skill](https://github.com/NathanMaine/memoriant-screen-recorder-skill)** | `/plugin install memoriant-screen-recorder@memoriant-marketplace` | Screen recording from Claude Code. Guided 6-step flow: preflight check, window picker (lists all open windows), save location, record, format selection (video/GIF/both). Records specific windows via ffmpeg real-time crop. |

### Testing & Performance

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-perf-test-skill](https://github.com/NathanMaine/memoriant-perf-test-skill)** | `/plugin install memoriant-perf-test-skill@memoriant-marketplace` | Generates load test plans (steady, burst, soak) from service profiles and SLOs, with metrics interpretation and evidence logging. |
| **[memoriant-voice-test-skill](https://github.com/NathanMaine/memoriant-voice-test-skill)** | `/plugin install memoriant-voice-test-skill@memoriant-marketplace` | Tests voice and NLU intent test sets with noise injection, pass/fail reports and robustness scoring. Does not call your own endpoint yet. |

### Compliance & Security

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-llm-gateway-skill](https://github.com/NathanMaine/memoriant-llm-gateway-skill)** | `/plugin install memoriant-llm-gateway-skill@memoriant-marketplace` | Compliance-first LLM gateway with policy-as-code enforcement, tamper-evident audit trails, and compliance evidence export for regulated industries. |
| **[memoriant-governance-compiler-skill](https://github.com/NathanMaine/memoriant-governance-compiler-skill)** | `/plugin install memoriant-governance-compiler-skill@memoriant-marketplace` | Compiles governance policy Markdown into directed acyclic graphs for deterministic, auditable policy evaluation. |

### DevOps & Operations

| Plugin | Install | What It Does |
|--------|---------|-------------|
| **[memoriant-ops-bot-skill](https://github.com/NathanMaine/memoriant-ops-bot-skill)** | `/plugin install memoriant-ops-bot-skill@memoriant-marketplace` | Multi-provider AI agent remote control. Manage Claude Code, Codex CLI, and Gemini CLI agents from Telegram or Matrix. |

---

## Also Available

| Package | What | Install |
|---------|------|---------|
| **[memoriant-patent-core](https://github.com/NathanMaine/memoriant-patent-core)** | Python library for patent workflow | `pip install memoriant-patent-core` |
| **[memoriant-patent-platform](https://github.com/NathanMaine/memoriant-patent-platform)** | Full self-hosted patent platform | `docker compose up` |

---

## Cross-Platform

All plugins also work with:
- **OpenAI Codex CLI** — via AGENTS.md
- **Google Gemini CLI** — via gemini-extension.json

---

## Contributing

Want to add a plugin to this marketplace? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

All plugins are [MIT](LICENSE) licensed.

Built by [Nathan Maine](https://github.com/NathanMaine) | [Memoriant](https://memoriant.com)
