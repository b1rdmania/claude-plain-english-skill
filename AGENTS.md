# Agent instructions

## Install request

If a user asks you to install this skill, copy each of the folders `skills/plain-english/` and `skills/simple-english/` into your skill library, one folder per skill. Do not copy the repo root.

| Agent | Destination |
| --- | --- |
| Grok Bot | `~/agent-data/workflows/<skill-name>/` |
| Codex, other Agent Skills hosts | `~/.agents/skills/<skill-name>/` |
| Claude Code | `~/.claude/skills/<skill-name>/` |

Then tell the user the skill is installed, and that they start it with "plain English this" followed by the text, or "simple English" for technical docs.

## Maintaining this repo

The root `SKILL.md` and `REFERENCE.md` are the source for Plain English. The copy in `skills/plain-english/` is generated. Edit the root files, then run `scripts/sync-plugin-skill.sh`. CI fails if the two drift. `skills/simple-english/` is edited in place.
