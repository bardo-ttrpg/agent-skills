# Third-party skills

Every skill in `plugins/bardo-dev/` is copied from another project, under that project's MIT licence, given in full below, except `skills/refactoring/SKILL.md`, `skills/worktrees/` and `skills/managing-skills/`, which are Bardo's own (MIT, `LICENSE` at the repository root). Each is unchanged unless the list says otherwise. To update one, copy the new version from upstream and change its line here; never edit a copied skill in place.

## Matt Pocock's skills

From https://github.com/mattpocock/skills. The commit is the one that introduced the version copied here. Each skill's `agents/openai.yaml` (Codex metadata) is left out: this plugin is for Claude Code only.

- `skills/code-review/`: commit 793bb19
- `skills/codebase-design/`: commit 3216582
- `skills/diagnosing-bugs/`: commit 932effb
- `skills/domain-modeling/`: commit 64dedfb
- `skills/grill-with-docs/`: commit 447ca70
- `skills/grilling/`: commit 72188b2
- `skills/improve-codebase-architecture/`: commit 1429e4d
- `skills/tdd/`: commit 5bcbaba
- `skills/writing-for-agents/`: commit 3216582

MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## pstack

From pstack by Lauren Tan, published at https://github.com/poteto/plugins/tree/main/pstack (earlier at https://github.com/cursor/plugins/tree/main/pstack).

- `skills/principle-boundary-discipline/`: commit 45c66fd of poteto/plugins
- `skills/principle-type-system-discipline/`: commit 91be0f9 of poteto/plugins
- `skills/unslop/`: commit 99559f2 of poteto/plugins
- `skills/no-comments/` and `agents/comment-sicko.md`: cursor/plugins commit 0b46ec399d55f2829e88822998f53b84944837d3, with one change: `no-comments` starts the reviewer as `bardo-dev:comment-sicko`, the name Claude Code gives a plugin's agent. It also names pstack skills this plugin does not ship (`poteto-mode`, `/architect`, `/why`, two principle skills); those steps are guidance by name only.
- `skills/refactoring/playbook.md`: cursor/plugins commit 0b46ec399d55f2829e88822998f53b84944837d3, from `pstack/skills/poteto-mode/playbooks/refactoring.md`, unchanged; the `SKILL.md` beside it is Bardo's own
- `skills/typescript-best-practices/`: cursor/plugins commit 0b46ec399d55f2829e88822998f53b84944837d3, with one change: the `paths` frontmatter line is removed, because with `disable-model-invocation: true` it hid the skill from the `/` menu

MIT License

Copyright (c) 2026 Lauren Tan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Cloudflare

- `skills/security-audit/`: from https://github.com/cloudflare/security-audit-skill (`skills/security-audit/`), commit 75b4314 (2026-12-14), unchanged

MIT License

Copyright (c) 2025-2026 Cloudflare, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
