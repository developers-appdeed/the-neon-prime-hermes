# Project Instructions

Instructions for AI coding agents working in this repo. **This file is the source of truth.**

## Git branching — feature branch before any change (always on)

**Never commit directly to `main`.** Before touching any file, be on a feature branch cut
from `main`; merge back to `main` only after the user approves. This policy is identical in
**every repo of this workspace** (storefront, admin, fastify, flutter, ops, ops-functions,
brain, brain-engine, content, hermes, ds6c).

### Workflow

1. **Before touching any file**, check `git branch --show-current`.
2. On `main`? Cut a feature branch FIRST: `git checkout -b feature/<short-slug>`
3. **Naming:** `feature/<slug>` for features, `fix/<slug>` for bug fixes. One branch per
   feature/fix — no mixed-scope branches.
4. Branching is NOT a plan-approval pause — create the branch and start implementing
   immediately. Only the **merge** waits for approval.
5. **Merge to `main` only after the user approves.** When work is done, report
   `Ready to merge <branch> → main` and wait. Never merge, push, or rebase onto
   `main` unprompted.

### Worktrees — multi-repo or server-bound tasks

When a task spans **2+ repos** or needs a **dev server running while editing**, use a git
worktree instead of an in-place branch — conventions identical workspace-wide:
`git worktree add .wt/<slug> -b feature/<slug> origin/main` (`.wt/` is gitignored; the
`<slug>` is the SAME in every repo the task touches). Inside the worktree, symlink
gitignored `.env*` files (`for f in ../../.env*; do [ -f "$f" ] && ln -sf "$f" .; done`)
and install fresh (`pnpm install` / `flutter pub get` — never symlink `node_modules`).
Merge/approval flow unchanged: merge from the MAIN checkout after approval, then
`git worktree remove .wt/<slug> && git branch -d feature/<slug>`.

**Enforcement:** `.githooks/pre-commit` (checked in — on fresh clones run
`git config core.hooksPath .githooks` once) rejects direct commits on protected branches;
approved merges pass automatically; escape hatch `TNP_ALLOW_PROTECTED=1`. A ZCode pre-edit
hook also blocks Edit/Write on protected branches.
