# Contributing

Thank you for contributing to **AI Agent Skills**!

## Repository Layout

All skills live under `skills/<skill-name>/` and follow the [Agent Skills specification](https://agentskills.io):

```text
skills/
└── <skill-name>/
    ├── SKILL.md        # Required: YAML frontmatter + instructions
    ├── references/     # Optional: supplementary reference docs
    ├── scripts/        # Optional: helper scripts
    └── assets/         # Optional: static templates or examples
```

## Guidelines for Skills

1. **Valid Frontmatter:** Every `SKILL.md` must start with YAML frontmatter containing:
   - `name`: lowercase kebab-case identifier matching its directory name.
   - `description`: clear, third-person summary explaining what the skill does and *when* an agent should trigger it.
2. **Actionable & Verifiable Instructions:** Prefer clear step-by-step workflows, explicit boundaries (e.g., read-only vs. write behavior), and concrete verification criteria over vague prompt advice.
3. **Portability:** Keep instructions agent-agnostic so the skill works cleanly across Antigravity, Claude Code, Cursor, Codex, and Gemini CLI.
4. **Keep It Focused:** Only add `references/`, `scripts/`, or `assets/` subdirectories when the skill genuinely needs them.

## Submitting Changes

1. Fork the repository and create a feature branch.
2. Make your edits in `skills/<skill-name>/`.
3. Update the `Available Skills` table and `Repository Structure` section in `README.md` if adding a new skill.
4. Open a pull request describing what changed and how you tested the skill on a real task.
