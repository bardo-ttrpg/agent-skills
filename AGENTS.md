# Working in agent-skills

This repository holds the skills that more than one bardo-ttrpg repository uses, as the Claude Code plugin `bardo-dev` (`plugins/bardo-dev/`), listed in the marketplace `.claude-plugin/marketplace.json`.

- Every skill here is a copy from another project, unchanged except where `plugins/bardo-dev/THIRD_PARTY.md` says. Never edit a copied skill in place: copy the new version from upstream, and update its line in `THIRD_PARTY.md` with the commit.
- The agents `reviewer`, `writer` and `implementer` in `plugins/bardo-dev/agents/` are this repository's own files, not copies: edit them in place. Their models and preloaded skills follow the "Delegation" section of `~/projects/AGENTS.md`; change them together.
- A skill belongs here only when two or more repositories use it. A skill only one repository uses lives in that repository's `.claude/skills/`. When a skill moves in or out, update the table in `README.md` and the "Agent skills" paragraph of each repository's `AGENTS.md` in the same change.
- Before adding a skill, check that no installed skill already does the same job: here, in bardo-cli's and bardo-site's `.claude/skills/`, and in `~/.claude/skills/`.
- Publish only skills whose source and licence are known. A skill without them stays in `~/.claude/skills/` on the machine that has it.
- Run `claude plugin validate .` before every commit. The plugin has no `version`, so every commit on `main` is a new version.
- Changes go through pull requests. Never push to `main`, never force-push.
