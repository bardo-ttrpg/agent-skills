---
name: managing-skills
description: Add, move, update or remove an agent skill in the Bardo repositories, putting it in the right place (bardo-dev plugin, a repo's .claude/skills, or ~/.claude/skills). Use before creating or installing a skill, when a skill gains or loses a user, and when updating a copied skill from upstream.
---

# Managing skills

## Where a skill lives

- Used by two or more repos: `agent-skills`, in `plugins/bardo-dev/skills/`.
- Used by one repo: that repo's `.claude/skills/`, tracked in git.
- Unknown source or licence: `~/.claude/skills/` only, never published.
- Never `~/projects/.claude/skills/`: Claude Code reads project skills only up to the repository root.

## Add one

1. Check for a skill that already does the job: `agent-skills/plugins/bardo-dev/skills/`, bardo-cli's and bardo-site's `.claude/skills/`, and `~/.claude/skills/`.
2. Put it where the list above says.
3. In agent-skills: add its source, commit and licence to `plugins/bardo-dev/THIRD_PARTY.md` (or say it is Bardo's own), and its row to `README.md`'s skills table.
4. Run `claude plugin validate .` in agent-skills.

## Update a copied skill

Never edit it in place. Copy the new version from upstream, then change its commit in `THIRD_PARTY.md`.

## Move one in or out of agent-skills

When a second repo needs a repo-local skill, or only one repo still uses a shared one, move it, and in the same change update `README.md`'s table and the skills section of each affected repo's `AGENTS.md`.
