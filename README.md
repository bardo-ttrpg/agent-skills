# Bardo agent skills

The agent skills that every [bardo-ttrpg](https://github.com/bardo-ttrpg) repository shares, as one Claude Code plugin, `bardo-dev`. Each repository keeps only the skills that it alone needs in its own `.claude/skills/`; everything used in more than one place lives here, once.

This repository is for working on Bardo. The skill that runs a game for players ships with Bardo itself, in [bardo-cli](https://github.com/bardo-ttrpg/bardo-cli) (`plugins/bardo/`).

## Install

Once per machine, in a terminal:

```sh
claude plugin marketplace add bardo-ttrpg/agent-skills
claude plugin install bardo-dev@bardo-agent-skills
```

The plugin is then on in every folder you open with Claude Code, every Bardo repository and worktree included. bardo-cli's, bardo-site's and homebrew-tap's `.claude/settings.json` also name it, so Claude Code offers to install it when you open one of them without it. Get new versions with `claude plugin marketplace update bardo-agent-skills`, or turn on auto-update in `/plugin`.

A skill you type takes the plugin's name first: `/bardo-dev:tdd`, `/bardo-dev:no-comments`. Claude picks the others when they fit, by their description.

## Where each skill lives

| Where | Skills |
| --- | --- |
| Here, shared | the table below |
| [bardo-cli](https://github.com/bardo-ttrpg/bardo-cli) `.claude/skills/` | `effect-type-safety` (only bardo-cli uses Effect) |
| bardo-site `.claude/skills/` (kept local) | `impeccable`, `seo-audit`, `ai-seo`, `vercel-cli`, `deployments-cicd` (the web page and its hosting) |
| homebrew-tap | none of its own |

A skill moves here when a second repository needs it, and moves back into a repository when only that one still uses it.

## The skills

| Skill | Who starts it | What it does |
| --- | --- | --- |
| `code-review` | Claude, when it fits | Review changes since a fixed point against repo standards and the spec |
| `codebase-design` | Claude, when it fits | Shared vocabulary for designing deep modules |
| `diagnosing-bugs` | Claude, when it fits | Diagnosis loop for hard bugs and performance regressions |
| `domain-modeling` | Claude, when it fits | Build and sharpen a project's domain model |
| `grill-with-docs` | you type it | Interview that stress-tests a plan and writes ADRs and glossary |
| `grilling` | Claude, when it fits | Grill the user relentlessly about a plan, decision, or idea |
| `improve-codebase-architecture` | you type it | HTML report of deepening opportunities, then grill one |
| `no-comments` | you type it | Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints |
| `principle-boundary-discipline` | you type it | Apply when wiring validation, error handling, or framework adapters |
| `principle-type-system-discipline` | you type it | Apply when designing types, reviewing a function signature, or writing code in any statically-typed language |
| `managing-skills` | Claude, when it fits | Where a skill goes (this plugin, one repository, or `~/.claude/skills/`), and how to add, update or move one |
| `refactoring` | you type it | Behaviour-preserving restructuring: pin the behaviour with a test, subtract before adding, migrate every caller |
| `security-audit` | Claude, when it fits | Security review; full audit only when asked; asks before sending package names to registries |
| `tdd` | Claude, when it fits | Test-driven development |
| `typescript-best-practices` | you type it | TypeScript best practices |
| `unslop` | Claude, when it fits | Cut AI tells from any writing |
| `worktrees` | Claude, when it fits | Create, push, move and remove a worktree under `~/projects/.worktrees` |
| `writing-for-agents` | Claude, when it fits | Writing documents for agents |

`agents/comment-sicko.md` is the reviewer that `no-comments` starts.

## The agents

Each agent has its model fixed. They are this plugin's own files, not copies. Claude Code names them `bardo-dev:<name>`.

| Agent | Model | What it does |
| --- | --- | --- |
| `implementer` | Sonnet | A planned code change in its own worktree, beside the main session, with `tdd` and the two principle skills preloaded |
| `reviewer` | Sonnet | One read-only review of a branch or pull request that is ready, using `code-review` (Standards and Spec passes); runs each finding |
| `writer` | Haiku | Small prose and documentation edits, with `unslop` and `writing-for-agents` preloaded; only when you ask for it |

An agent's `model` applies only while `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` is unset.

## Licence

The plugin files and this README are MIT (`LICENSE`). Every skill but `refactoring`, `worktrees` and `managing-skills` (Bardo's own) is copied from another MIT project: sources, commits and their licences are in `plugins/bardo-dev/THIRD_PARTY.md`.
