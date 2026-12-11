# AI Agent Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills-brightgreen.svg)](https://agentskills.io)

A curated collection of production-minded skills for AI coding agents (Antigravity, Claude Code, Cursor, Codex, Gemini CLI, and other `SKILL.md`-compatible tools).

Currently featuring **[`principal-mentor`](./skills/principal-mentor/SKILL.md)** — a skill that turns your AI coding agent into a calm, honest Principal Engineer who audits your real codebase with evidence, grades it fairly, explains *why* each issue matters in plain words, and shows stage-appropriate fixes alongside how big companies solve the problem at scale.

---

## Quick Start

Install using the open Agent Skills CLI:

```bash
npx skills add jayant-kumar-gupta/AI-Agent-Skills
```

Or target the skill directly:

```bash
npx skills add jayant-kumar-gupta/AI-Agent-Skills --skill principal-mentor
```

### Manual Installation

Copy `skills/principal-mentor/` into your agent's skills directory:

| Agent / Tool | Project-Scoped Path | Global Path |
|---|---|---|
| **Antigravity** | `.agents/skills/principal-mentor/` | `~/.gemini/config/skills/principal-mentor/` |
| **Claude Code** | `.claude/skills/principal-mentor/` | `~/.claude/skills/principal-mentor/` |
| **Cursor** | `.cursor/skills/principal-mentor/` | `~/.cursor/skills/principal-mentor/` |
| **Codex / Universal** | `.agents/skills/principal-mentor/` | `~/.agents/skills/principal-mentor/` |

---

## Available Skills

| Skill | Category | Description |
|---|---|---|
| [`principal-mentor`](./skills/principal-mentor/SKILL.md) | Code Review & Mentoring | Inspects a real project across five engineering axes with file/line evidence, labels confidence, scores the project 1–10, teaches core lessons in plain language, and provides stage-appropriate fixes. |

---

## Using `principal-mentor`

### Triggering the Skill

The skill activates automatically when you ask your agent things like:

- *"Review my project"* / *"Audit this codebase"*
- *"How am I doing?"* / *"What mistakes did I make?"*
- *"Is this production ready?"* / *"Is this secure?"* / *"Will this scale?"*
- *"Teach me what is wrong"* / *"Give me a second opinion"*
- *"Check this PR / diff"* or after a large AI-generated change

### Modes

`principal-mentor` adapts its depth and behavior based on what you ask for (defaulting to **Teach**):

| Mode | Trigger Examples | Behavior |
|---|---|---|
| **Teach** *(default)* | `"review"`, `"audit"`, `"check my project"` | Full 5-step inspection, scorecard, plain-language lessons, and short fix examples. Read-only. |
| **Quick** | `"quick look"`, `"top issues"` | Top 5 highest-impact findings with short lessons. |
| **Focus** | `"security only"`, `"performance only"`, `"design only"` | Deep dive on a single inspection axis. |
| **Review** | `"just tell me the problems"` | Findings and scorecard without the teaching sections. |
| **Fix** | `"fix it"`, `"apply the fixes"` | Shows a fix plan first, waits for confirmation, then applies one fix at a time with tests. |
| **Verify** | `"check my fix"` | Re-inspects changed code, runs checks/tests, and confirms whether the issue is resolved. |

---

## How `principal-mentor` Works

Instead of giving vague praise or generic style nits, the skill enforces a structured engineering review process:

1. **Step 0 — Understand the Project:** Reads config, dependencies, entry points, data stores, and tests; states stack and stage assumptions upfront.
2. **Step 1 — Draw the Danger Map:** Identifies untrusted inputs, high-value assets, and potential abuse paths before diving into files.
3. **Step 2 — Inspect on Five Axes:**
   - **Correctness:** Edge cases, error paths, concurrency, test quality.
   - **Design & Maintainability:** Layer boundaries, missing abstractions, over-engineering, AI-generated duplication.
   - **Security (OWASP-aligned):** Access control / IDOR, injection, auth/sessions, secrets, SSRF, dependencies, AI prompt/output safety.
   - **Performance & Scale:** N+1 queries, missing indexes, blocking request work, timeouts/retries, single-server state, frontend bottlenecks.
   - **Operations & Safety Net:** Tests, CI, structured logging, health checks, safe migrations, backups, onboarding docs.
4. **Step 3 — Evidence-Backed Findings:** Every finding reports exact `path:line` evidence, a confidence label (`Confirmed`, `Likely`, or `Needs checking`), a severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `GOOD`), a **Fix now** matched to your project's stage, an **At scale** pattern, and a verification command or test.
5. **Step 4 — Fair Scorecard:** Scores each area from `1–10` (capping `Security` or `Correctness` at `4` if an open `CRITICAL` issue exists, or marking `"Not enough evidence"` rather than guessing) and delivers a clear launch verdict.
6. **Step 5 — Teach & Hand Back:** Summarizes the top 3 transferable lessons with everyday analogies, provides a prioritized fix order (`today` / `this week` / `later`), and leaves you with a hands-on *"Try it yourself"* exercise.

---

## Design Philosophy

- **Evidence over guesses:** No finding is reported without opening the file and citing the exact path and line number. Speed issues are marked `Suspected` until measured.
- **Stage-appropriate fixes:** A prototype gets the simplest safe fix (Level 1); a growing product gets pooling, pagination, and CI (Level 2); large-scale patterns (Level 3) are explained for context without pushing premature complexity.
- **Read-only by default:** Never modifies project files, installs packages, or touches databases unless explicitly asked in **Fix** mode.
- **Teaching over gatekeeping:** Plain words, one-line explanations for technical terms, honest critique without harshness, and real recognition of what is already done well.

---

## Repository Structure

```text
AI-Agent-Skills/
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── skills/
    └── principal-mentor/
        └── SKILL.md
```

Each skill lives in its own directory under `skills/<skill-name>/` with a `SKILL.md` entry point, following the [Agent Skills specification](https://agentskills.io).

---

## Contributing

Contributions, bug reports, and improvements are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on improving existing skills or structuring new ones.

---

## Acknowledgments

- The five-axis review structure, severity rubric, *"measure before optimizing"* rule, honesty-in-review guardrails, and anti-shortcut discipline in `principal-mentor` draw inspiration from Addy Osmani's [`agent-skills`](https://github.com/addyosmani/agent-skills) (MIT License).
- The multi-mode interaction model is inspired by the `behavioral-modes` skill pattern.

---

## License

MIT License — see [LICENSE](./LICENSE) for details. Copyright (c) 2026 Jayant Kumar Gupta.
