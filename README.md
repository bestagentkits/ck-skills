# ck-skills

> **Best Toolkits for Your AI Agents** — 14 battle-tested Claude Code skills, ready for the Claude plugins marketplace.

Curated and maintained by the team behind [**GoClaw.sh**](https://goclaw.sh) and [**AgentBrain.sh**](https://agentbrain.sh).

---

## What's inside

A single plugin (`ck-skills`) bundling 14 production-grade skills:

| Skill | Purpose |
|---|---|
| `ck:brainstorm` | Trade-off analysis and brutal-honesty ideation before you commit to a direction. |
| `ck:research` | Deep technical research, architecture analysis, requirements gathering. |
| `ck:ck-plan` | Detailed implementation plans with phased roadmaps. |
| `ck:cook` | Structured feature/plan/fix execution pipeline. |
| `ck:scout` | Fast parallel codebase scouting and file discovery. |
| `ck:xia` | Extract / port / adapt features from another repo into yours. |
| `ck:code-review` | Adversarial code review on diffs, PRs, commits, or full codebases. |
| `ck:codex` | OpenAI Codex CLI as a second opinion + image generation. |
| `ck:databases` | Schema design and queries for PostgreSQL and MongoDB. |
| `ck:copywriting` | Conversion copy: headlines, emails, landing pages, CTA. |
| `ck:ui-ux-pro-max` | UI/UX design intelligence across React, Vue, Svelte, SwiftUI, RN, Flutter, Tailwind, shadcn/ui. |
| `ckm:design` | Brand identity, logos, banners, CIP, social photos, slides. |
| `ck:ai-artist` | Image generation via Nano Banana with 129 curated prompts. |
| `ck:remotion` | Programmatic video creation in React with Remotion. |

Each skill lives under [`plugins/ck-skills/skills/`](./plugins/ck-skills/skills) with a `SKILL.md` and any supporting references, scripts, or templates.

---

## Install via Claude Code marketplace

```bash
# Add this repo as a marketplace
/plugin marketplace add bestagentkits/ck-skills

# Install the plugin
/plugin install ck-skills@bestagentkits
```

Once installed, every skill becomes invokable as a slash command (e.g. `/ck:plan`, `/ck:research`, `/ck:code-review`).

## Manual install

Clone and symlink any skill into your `~/.claude/skills/` directory:

```bash
git clone https://github.com/bestagentkits/ck-skills.git
ln -s "$(pwd)/ck-skills/plugins/ck-skills/skills/ck-plan" ~/.claude/skills/ck-plan
```

---

## About GoClaw & AgentBrain

These skills were extracted from the agent stack powering **GoClaw** and **AgentBrain** — and we open-source them so individual developers get the same toolkit our enterprise users do.

### [GoClaw.sh](https://goclaw.sh) — *The Secure, Scalable AI Agent Platform for Enterprise*

A Go-based rebuild of OpenClaw for deploying AI agent teams at scale.

- Multi-tenant PostgreSQL with row-level security
- 5-layer security architecture (rate limiting, injection detection, SSRF protection, encryption)
- Sub-1-second startup, ~25 MB binary
- 20+ LLM providers (Anthropic, OpenAI, Google, …)
- Agent team coordination with shared task boards and conversation handoff
- 7 messaging channels (Telegram, Slack, Discord, WhatsApp, …)
- 40+ built-in tools + MCP support

### [AgentBrain.sh](https://agentbrain.sh) — *The agent runtime that knows who can do what*

**"GoClaw for Enterprises"** — the rebranded enterprise edition. Deploy, govern, and scale AI agents across an organization with department-level controls.

- Multi-agent orchestration across departments
- Enterprise RBAC with full audit trails
- Multi-channel deployment (web, Slack, Teams, LINE, Zalo, APIs)
- Secure vector knowledge base over documents and databases
- Model-agnostic: OpenAI, Anthropic, Google, Azure, open-source
- Integrates with PostgreSQL, MySQL, MongoDB, BigQuery, Notion, ClickUp, and more
- Cloud, on-premise, or air-gapped deployment

---

## License

MIT — see [LICENSE](./LICENSE). Each skill ships under MIT as declared in its `SKILL.md` frontmatter.

## Contributing

Issues and PRs welcome. The repo follows the Claude Code [plugin marketplace spec](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces) — drop new skills into `plugins/ck-skills/skills/<name>/` with a valid `SKILL.md`.
