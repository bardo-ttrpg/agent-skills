# Bardo agent skills

The agent skills that every [bardo-ttrpg](https://github.com/bardo-ttrpg) repository shares, as one Claude Code plugin, `bardo-dev`. Each repository keeps only the skills that it alone needs in its own `.claude/skills/`; everything used in more than one place lives here, once.

This repository is for working on Bardo. The skill that runs a game for players ships with Bardo itself, in [bardo-cli](https://github.com/bardo-ttrpg/bardo-cli) (`plugins/bardo/`).

## Install

Once per machine, in a terminal:

```sh
claude plugin marketplace add bardo-ttrpg/agent-skills
claude plugin install bardo-dev@bardo-agent-skills
```

The plugin is then on in every folder you open with Claude Code, every Bardo repository and worktree included. bardo-cli's and bardo-site's `.claude/settings.json` also name it, so Claude Code offers to install it when you open one of them without it. Get new versions with `claude plugin marketplace update bardo-agent-skills`, or turn on auto-update in `/plugin`.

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
| `code-review` | Claude, when it fits | Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?) |
| `codebase-design` | Claude, when it fits | Shared vocabulary for designing deep modules |
| `diagnosing-bugs` | Claude, when it fits | Diagnosis loop for hard bugs and performance regressions |
| `domain-modeling` | Claude, when it fits | Build and sharpen a project's domain model |
| `grill-with-docs` | you type it | A relentless interview to sharpen a plan or design, which also creates docs (ADRs and glossary) as we go |
| `grilling` | Claude, when it fits | Grill the user relentlessly about a plan, decision, or idea |
| `handoff` | you type it | Compact the current conversation into a handoff document for another agent to pick up |
| `implement` | you type it | Implement a piece of work based on a spec or set of tickets |
| `improve-codebase-architecture` | you type it | Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick |
| `no-comments` | you type it | Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints |
| `principle-boundary-discipline` | you type it | Apply when wiring validation, error handling, or framework adapters |
| `principle-type-system-discipline` | you type it | Apply when designing types, reviewing a function signature, or writing code in any statically-typed language |
| `prototype` | Claude, when it fits | Build a throwaway prototype to answer a design question |
| `refactoring` | you type it | Behaviour-preserving restructuring: pin the behaviour with a test, subtract before adding, migrate every caller |
| `research` | Claude, when it fits | Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo |
| `retro` | you type it | Conduct a retrospective on a coding session |
| `security-audit` | Claude, when it fits | Security guidance and vulnerability review for any code; a full audit only when asked. Its dependency check is the one step that sends data out (public package names and versions, to api.osv.dev and the package registries), and it asks first |
| `tdd` | Claude, when it fits | Test-driven development |
| `teach` | you type it | Teach the user a new skill or concept, within this workspace |
| `to-spec` | you type it | Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed |
| `to-tickets` | you type it | Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker) |
| `triage` | you type it | Move issues and external PRs through a state machine of triage roles, categorise, verify, grill if needed, and write agent-ready briefs |
| `typescript-best-practices` | you type it | TypeScript best practices |
| `unslop` | Claude, when it fits | Cut AI tells from any writing |
| `wait-what` | you type it | Stop: the last message did not land, so re-pitch it |
| `wayfinder` | you type it | Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on your issue tracker, and resolve them one at a time until the way to the destination is clear |
| `wizard` | Claude, when it fits | Generate an interactive bash wizard that walks a human through steps only they can perform |
| `writing-for-agents` | Claude, when it fits | Writing documents for agents |

`agents/comment-sicko.md` is the reviewer that `no-comments` starts.

## Licence

The plugin files and this README are MIT (`LICENSE`). Every skill is copied from another MIT project: sources, commits and their licences are in `plugins/bardo-dev/THIRD_PARTY.md`.
