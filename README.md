<div align="center">

<img src="assets/social-preview.png" alt="Intelux AI Skills: six free, production-grade skills for AI agents" width="820" />

# Intelux AI Skills

**Six free skills that teach an AI agent to do real company work: sell, support, research leads, run operations, catch payment fraud and map your code.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-6-blue.svg)](#the-skills)
[![Format](https://img.shields.io/badge/format-SKILL.md-8A63D2.svg)](https://github.com/anthropics/skills)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20any%20agent-black.svg)](#how-to-use-a-skill)

[Browse the skills](https://berserk-source.github.io/intelux-ai-skills/) · [In Lithuanian and English on northwesternsolutions.org](https://www.northwesternsolutions.org/en/skills)

</div>

---

## What is a skill?

A skill is a folder with a `SKILL.md` file: plain instructions that an AI agent reads and then carries out in **your** project.
Claude Code, Cursor, Copilot or any other agent can use them. Each skill here comes from work that ran in a real company.
We took out the parts specific to that company and published the rest.

Two rules hold for every skill:

1. **Real data only.** The agent reads your actual files, records and exports. Nothing is invented. If something cannot be checked, the skill says so instead of guessing.
2. **People stay in charge.** Anything that sends a message, spends money or changes a customer record waits for a human to approve it, unless you deliberately give the agent that authority.

---

## The skills

| Skill | Use it when you want an agent to… |
|---|---|
| [**AI Sales & Support Operator**](ai-sales-and-support-operator/) | …run sales, the CRM, support replies, a partner program and B2B outreach from one place. Every outgoing message goes through one guarded path: plan, check, human approval, send, read back. Success is counted in verified paid orders, not messages sent. Covers email, tickets and Telegram. Includes an offer and persuasion reference that keeps the structure of proven sales frameworks and removes everything that cannot be proven. |
| [**AI Company Control Board**](ai-company-control-board/) | …help run a whole company or a network of customers, suppliers and partners with several agents. One owner sets the authority, one coordinator agent hands out the work, and the other agents act within limits. A kill switch, per-task pauses, safe retries, reviewed bulk actions and one shared board record what happened. |
| [**B2B Lead Research & Outreach**](b2b-lead-research-and-outreach/) | …find the right companies in any niche and write to them truthfully. It researches how the industry works, builds a shortlist from public registers and signals, writes a dossier per company and a two-step letter in the target language, then checks every claim. Nothing is sent until a person approves it, behind opt-outs, deduplication and daily limits. |
| [**Chargeback Fraud Finder**](chargeback-fraud-finder/) | …find the accounts and card rings behind your disputes and fraud warnings, using your own payment export. It measures which signals really predict fraud and tests every rule charge by charge on past data, in money. It then proposes actions a person approves: watch, 3-D Secure, hold, refund before the dispute, or contest. Python scripts, tests and a sample report included. |
| [**Codebase 3D Map**](codebase-3d-map/) | …understand a large system at a glance. The agent reads the code and builds a live, clickable 3D map of every service and data flow, plus a static architecture diagram, both from one file that it checks against the code. |
| [**AI Agent Chat UI**](ai-agent-chat-ui/) | …give users a proper chat window for an AI agent. It streams the answer, shows each tool call as it happens, has a thinking panel and stop and retry buttons, and fails gracefully. React, `fetch` and Tailwind only, connected to any backend by one small event contract. |

Every skill has its own page with a preview card for sharing:
`https://berserk-source.github.io/intelux-ai-skills/<skill>/`, for example
[AI Company Control Board](https://berserk-source.github.io/intelux-ai-skills/ai-company-control-board/).

---

## How to use a skill

**Read it first.** A skill runs with your agent's permissions. Read the `SKILL.md` and any scripts before you install it.

**Claude Code / Claude Agent SDK.** Copy the folder into your project's `.claude/skills/` or into `~/.claude/skills/`:

```bash
git clone https://github.com/berserk-source/intelux-ai-skills.git
cp -r intelux-ai-skills/ai-sales-and-support-operator your-project/.claude/skills/
```

Claude finds the skill by the `description:` at the top of `SKILL.md` and uses it when your request matches.

**Cursor, Copilot, Windsurf or any chat.** Paste the contents of `SKILL.md` into the chat and add one line, for example
_"Follow this skill to build a 3D map of this repository."_

**API.** Send the `SKILL.md` text as the system message, give the model access to your files through your tools, and ask it to apply the skill.

> The skills need only an agent that can read files and run commands in your project. They never depend on our servers.

---

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). The bar: it must be something you really shipped, it must work on real systems (no mock data), and an agent must be able to follow it from start to finish without help.

Preview cards and share pages are generated with `node assets/og/build.mjs` from `assets/og/skills.json`. Add a row there for a new skill.

If a skill saved you time, a ⭐ tells us which ones to keep improving.

---

## License

MIT © 2026 berserk-source. See [LICENSE](LICENSE).
