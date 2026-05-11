# feedback-skill

A powerful, production-ready AI skill for Claude Code, Codex, and Gemini CLI that extracts reusable corrections, preferences, and learnings from your sessions and saves them into a durable `FEEDBACK.md` file.

This turns ephemeral chat corrections into permanent, actionable guidance for future AI sessions.

## What it does

When triggered, this skill scans your current session and extracts:
- **Corrections:** Mistakes the AI made that you had to fix (negative constraints).
- **Preferences:** How you want things done (positive guidelines).
- **Learnings:** Domain knowledge and non-obvious project facts.

It then smartly merges this into a `FEEDBACK.md` file in your project root, handling conflicts, removing outdated rules, and keeping only future-actionable guidance.

## What it does NOT do
- It does **NOT** summarize your conversation.
- It does **NOT** record your private secrets, API keys, or personal details.
- It does **NOT** run automatically on every message (it only runs when explicitly triggered to prevent noise).
- It does **NOT** let the AI self-flagellate (e.g., "I learned to read files better").

## How it differs from memory

Most coding agents already have a per-user memory system (e.g. `CLAUDE.md` memories). `feedback-skill` is different in two ways:

- **Project-scoped, not user-scoped.** `FEEDBACK.md` lives in your repo and gets committed, so the whole team — and every future AI session on that repo — inherits the same rules.
- **Smart merging, not append-only.** When triggered, the skill rewrites conflicting entries, drops rules that are no longer actionable, and keeps the file tight.

## Installation

Install this skill globally for your CLI tool.

### Claude Code
```bash
git clone https://github.com/merttcetn/feedback-skill ~/.claude/skills/feedback-skill
```

### Gemini CLI
```bash
git clone https://github.com/merttcetn/feedback-skill ~/.gemini/skills/feedback-skill
```

### Codex
```bash
git clone https://github.com/merttcetn/feedback-skill ~/.codex/skills/feedback-skill
```

## Usage

Trigger the skill at the end of a session:

- `/feedback-skill`
- "save feedback"
- "extract session learnings"
- "what did I teach you today?"

The AI outputs a short diff of what it added, updated, or removed from `FEEDBACK.md`.

## Example output

See [`examples/FEEDBACK.example.md`](examples/FEEDBACK.example.md) for a realistic file. The structure is three sections:

```markdown
## Corrections
- Do not run heavy database migrations automatically — it blocks the local test runner.

## Preferences
- When writing tests, group related assertions under a single `describe` block.

## Learnings
- The legacy auth service expects a lowercase 'Bearer ' prefix — uppercase silently fails.
```

## License

[MIT](LICENSE)
