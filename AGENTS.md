# agent-skills

Skills shared by 2+ bardo-ttrpg repositories, as the Claude Code plugin `bardo-dev` (`plugins/bardo-dev/`, marketplace `.claude-plugin/marketplace.json`).

- Skills and `agents/comment-sicko.md` are copies, unchanged except as `plugins/bardo-dev/THIRD_PARTY.md` says. Bardo's own: `refactoring/SKILL.md`, `worktrees`, `managing-skills`. Never edit a copy in place. Claude Code only: leave out files for other harnesses (`agents/openai.yaml`), and say so in `THIRD_PARTY.md`.
- Agents `reviewer`, `writer` and `implementer` (`plugins/bardo-dev/agents/`) are our own files: edit in place. Models match the "Models" table in `~/projects/AGENTS.md`; change both together.
- Only skills two or more repos use, with a known source and licence. Adding, updating, moving: `/bardo-dev:managing-skills`.
- Run `claude plugin validate .` before every commit. The plugin has no `version`: every commit on `main` is a new version.
- PRs only. Never push to `main` or force-push.
