# Maxwell Agent Skills

Portable [Agent Skills](https://agentskills.io) for keeping AI-assisted repositories clean, high-signal, and fast across runtimes (Claude Code, Codex, Antigravity, Cursor, OpenCode, Pi, Multica, etc.).

## Skills

| Skill | Description |
| --- | --- |
| [`maxwell-documentation`](./skills/maxwell-documentation/SKILL.md) | Prevents redundant, stale, and agent-generated summary docs when code is the source of truth. Includes a Doc-GC audit mode. |
| [`maxwell-testing`](./skills/maxwell-testing/SKILL.md) | Enforces the testing hourglass: lean pure-logic & protocol tests, zero mock-mirror slop, deterministic async, and real replayable verification. Includes a Test-GC audit mode. |

## Install

```bash
npx skills add faroceann/skills
```

Or install a single skill:

```bash
npx skills add faroceann/skills --skill maxwell-testing
npx skills add faroceann/skills --skill maxwell-documentation
```
