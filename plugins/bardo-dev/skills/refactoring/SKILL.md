---
name: refactoring
description: "Behaviour-preserving restructuring: pin the current behaviour with a test, subtract before adding, migrate every caller and delete the old API in the same change. Use for cleanup passes and reshaping code without changing what it does."
disable-model-invocation: true
---

# Refactoring

Follow `playbook.md` in this folder (pstack's refactoring playbook, kept verbatim). In every repository:

- Delegate mechanical edits with the Agent tool; ignore the playbook's Cursor model name.
- The pin is a test that runs in the repository's full check, as its `AGENTS.md` names it. A repository's `AGENTS.md` may name more pins for some changes; they are part of the pin too.
- Skills the playbook names that this plugin does not ship (architect, figure-it-out) are guidance by name only.
