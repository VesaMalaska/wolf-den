# HandyLab v2 — Wolf Den workflow

**Status:** Active for newly authorized work. **v0.4 feature implementation remains in planning**.

**Authority:** [AGENTS.md](../AGENTS.md), [Roadmap](ROADMAP.md), GitHub Task issues and WOLFY's explicit instructions. Adapted from the [canonical v2 contract](https://github.com/VesaMalaska/handylab-project-template/blob/main/docs/HANDYLAB-WORKFLOW.md). HandyLab guides Dingu; it is not an agent orchestrator.

## Vocabulary

| Level | Meaning | Approval |
| --- | --- | --- |
| **Phase** (`P04`) | One planned release version, e.g. Wolf Den `P04 → v0.4.0` | Release criteria, human QA and explicit release authorization |
| **Chunk** (`P04-C01`) | One coherent, demonstrable outcome inside a Phase | Integrated verification, WOLFY QA and approval before merge |
| **Task** | One bounded assignment, normally a GitHub issue within a Chunk | Agent verification; no routine per-Task human approval |

A *Slice* can describe a small result, but is not another planning tier or approval gate. Historical v0.1–v0.3 plans/PRs are not retroactively reorganized. A one-Task Chunk is valid.

## Where the truth lives

- **Roadmap:** release goals and criteria, active Chunk's outcome, boundaries, acceptance criteria, **explicit ordered list of actual GitHub Task issues**, genuine dependencies. Future Chunks stay outlines until ready.
- **GitHub issues:** Task requirements and testable acceptance criteria. One issue must not be assigned to two active Chunks.
- **Branch and PR:** actual implementation and evidence. Normally **one Chunk branch and one draft PR** targeting Wolf Den's `development` branch. Link all included issues. Closing keywords only if merge should close them.
- **GitHub milestone:** planning container for the active Phase; not evidence of publication. A real tag/GitHub Release needs separately explicit WOLFY authorization.
- **Project Status Contract:** independent product integration planned for v0.4, not a workflow dependency or implemented by this upgrade.

A plan or approved Phase does **not** authorize implementation. A Chunk becomes executable only when WOLFY explicitly approves and assigns that specific Chunk with clear scope, acceptance and ordered real issues. Do not invent missing issues or decisions.

## One kickoff, one integrated human review

1. **Orient.** Read `AGENTS.md`, this workflow, the roadmap, all ordered issues and relevant skills/code/tests. Inspect actual branch/HEAD, worktree and remote, and check prerequisites. Never overwrite unrelated changes.
2. **Prepare.** Create one Chunk branch from current `development`, using e.g. `feat/p04-c01-contract`. No direct commits to `main` or `development`. Honor Git safety.
3. **Implement.** Work through Tasks in approved order, verify each Task with proportionate tests, and preserve clear commits/checkpoints. **Continue without intermediate approval or a PR per Task**, unless an explicit high-risk or WOLFY DESIGN APPROVAL checkpoint applies.
4. **Integrate.** Verify the combined acceptance criteria, review the entire diff and cross-Task behavior. Run relevant `pnpm typecheck`, `pnpm test`, `pnpm build`, `git diff --check`. For OpenTUI changes, distinguish automated/PTY checks from real Kitty visual QA.
5. **Handoff.** Push the Chunk branch and open one **draft PR to `development`** with issue links, demonstrated outcome, actual checks (pass/fail/not run), limitations, risks, revert considerations and manual QA instructions.
6. **WOLFY gate.** WOLFY reviews the integrated Chunk. Fix feedback on the **same PR**, reverify and stop. No self-approval, ready-for-review transition, merge, issue closure as accepted, release or next Chunk without explicit human direction.

A separate, expressly authorized docs-only change or hotfix can be a single bounded assignment; do not manufacture a full Phase or multiple Task issues. Apply documentation checks instead of claiming unrelated test runs.

## Safe interruptions, truthful reporting

Stop on unclear dependencies or scope, unsafe Git state, security/destructive risks, major unapproved architectural changes, repeated test failures or context that cannot be trusted. No silent resets, cleaning, force pushes or bypassing approval.

An approved Chunk can span sessions. Leave a concise **factual** checkpoint in an existing issue or PR if needed: Chunk, branch, verified Tasks, remaining issues, tests, blockers and next action. Reconstruct state from Git/GitHub on return. No background runner, database, daemon or duplicated progress system.

The v0.4 **producer-independent Project Status Contract is not yet implemented**. Once separately approved, published and explicitly configured, HandyLab can report through its actual reporter skill; until then do not invent schema, status file, agent heartbeat, approval, or completed work. Wolf Den remains a passive read-only consumer.

**HandyLab principle:** the smallest useful workflow that leaves WOLFY in control.
