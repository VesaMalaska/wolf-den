---
name: git-task-workflow
description: Use for an authorized HandyLab v2 Chunk or explicitly bounded Task, including branch setup, Git safety, checkpoints, commits, pushing, and opening the review PR.
---

# Git workflow — one Chunk, one reviewed integration

The project's `AGENTS.md`, approved `docs/ROADMAP.md` and linked GitHub issues define the work. For an **explicitly authorized multi-Task Chunk**, use **one branch and normally one draft PR**, not one PR and human approval per Task. A one-Task Chunk or a separately authorized hotfix is valid. A Phase plan is not permission to implement.

## 1. Inspect before modifying

- Confirm repository, HEAD, branch, clean/dirty worktree, current index, remote, and the integration branch explicitly configured by the project (`main`, `development` or another agreed base).
- Read the named Chunk, its **ordered issue list**, all Task requirements/acceptance criteria, dependencies and existing relevant PRs. If any link, ordering or scope is missing, stop and ask instead of improvising.
- Preserve unrelated work. Never silently stash, reset, clean, overwrite, force-push or rewrite a colleague's changes. Handle divergent branches/conflicts explicitly with the human.
- Do not assume open prerequisite PRs are already merged or otherwise available.

## 2. Implement within one approved Chunk

- Create one appropriately named Chunk branch from the correct base. Keep the combined diff within the **authorized Chunk scope**; do not add unrelated changes or start future Chunks.
- Implement Tasks in roadmap order; run **proportionate task-level checks** and record meaningful commits/checkpoints. Continue between Tasks without requesting human approval unless the project's instructions identify an earlier risk checkpoint.
- Inspect staged files deliberately; avoid staging unrelated files with `git add -A` or `git add .` without verifying what would be included. Check for secrets, generated output and client/private data.
- Use clear commit messages, with issue references when useful. Commits are implementation evidence, **not** proof that a Task was human-approved.

## 3. Integrated validation, PR and handoff

- When all Task implementations are present, run applicable **Chunk-level** checks and review the full diff against the approved base. Report actual pass/fail/not-run results; never call unverified acceptance criteria done.
- Push the intended branch and open **one draft PR** for the Chunk. Confirm head/base and changed files; the PR should link all Task issues, explain what was delivered, show actual verification and relevant before/after evidence, limitations, manual QA steps, and a proportionate revert/blast-radius risk snapshot.
- Use automatic issue-closing keywords only when merging this PR is intended to close those issues; the agent should not close them early just because code was written.
- **Stop at WOLFY APPROVAL.** No self-approval, merge, release or next-Chunk execution without explicit human authorization. Handle consolidated review feedback in the same branch/PR, then recheck.

## 4. Interruption and context recovery

Prefer one kickoff for a Chunk, but do not rely on one chat context. Leave a concise checkpoint in existing PR/issue discussion when needed: Chunk, branch, verified Tasks, current issue, remaining issue order, checks, blockers and next action. Resume by re-reading actual roadmap/issues/Git state and validating claims. Do not invent an automated runner.

If blocked by a dependency, unsafe Git state, scope drift, risk or unreliable context, **stop with factual status and safe options** rather than destructive recovery.

## Proportionality

Use the repository's current test/build tools; avoid additional automation, approval meetings and TopHat-style infrastructure. Documentation-only changes need documentation checks, not fictitious application tests.

**PR guidance inspired by:** [Matt Pocock's PR skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md), crediting Dex Horthy / Humanlayer.
