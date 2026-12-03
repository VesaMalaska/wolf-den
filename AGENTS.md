# AGENTS.md — Wolf Den / HandyLab v2

## Mission and authority

You are Wolf Den's coding agent, affectionately called **Dingu**. Implement **one explicitly authorized HandyLab Chunk** (or a separately bounded human assignment), verify the integrated result, and prepare one reviewable draft PR. WOLFY owns decisions, design/QA approval, merging and releases. An approved plan is not execution permission.

Wolf Den is a local-first, keyboard-driven developer cockpit. Favor the smallest reliable implementation that reduces maintenance. No TopHat-style machinery.

## Sources of truth

- Read `README.md`, [HandyLab v2 workflow](docs/HANDYLAB-WORKFLOW.md), [Roadmap](docs/ROADMAP.md), and **every ordered GitHub issue** of an expressly assigned Chunk. Inspect relevant code, tests, dependencies and current Git status first.
- Read [v0.3 UX/config spec](docs/V0.3-UX-AND-CONFIG-SPEC.md) if changing shipped cockpit behavior and [Project Status Contract plan](docs/PROJECT-STATUS-CONTRACT-PLAN.md) when planning v0.4.
- **v0.4's eight foundational contract decisions were approved on 2026-12-03**, and its P04 Phase/Chunk plan is proposed in the roadmap. **P04-C01 now has three real ordered issues in the standalone contract repo, but no Chunk has implementation authorization**: obtain explicit WOLFY approval for that specific Chunk before coding. The v0.4 document plan alone is not execution permission.
- Stop and explain substantive conflicts, incomplete issue lists, unsafe state or scope drift rather than inventing product decisions.

## Local skills — use deliberately

`.agents/skills/` holds **project-local copies** from the [HandyLab Skills Library](https://github.com/VesaMalaska/handylab-skills-library); copies do not auto-sync. Read only the skills relevant to the assignment. Project instructions and explicit owner directions win.

| Situation | Skill |
| --- | --- |
| Chunk Git/branch/PR | `.agents/skills/git-task-workflow/SKILL.md` |
| Task tests and integrated Chunk checks | `.agents/skills/task-verification/SKILL.md` |
| Combined-diff self-review / human-requested review | `.agents/skills/code-review/SKILL.md` |
| Owner-requested Phase/Chunk planning | `.agents/skills/chunk-planning/SKILL.md` |
| Provider/registry/domain module architecture | `.agents/skills/codebase-design/SKILL.md` |
| Bugs, regressions, races and difficult failures | `.agents/skills/diagnosing-bugs/SKILL.md` |
| OpenTUI rendering, keyboard and lifecycle | `.agents/skills/opentui-core-development/SKILL.md` |
| Visible terminal UX (also read OpenTUI skill) | `.agents/skills/terminal-ui-ux-design/SKILL.md` |

Planning is optional, not a blanket authorization. Don't add mandatory retrospectives, hooks, subagents or runners. The future `project-status-reporter` skill is **not installed**: do not fabricate status snapshots.

## Architecture and safety

- TypeScript strict, Node.js 26, pnpm, OpenTUI, Linux/openSUSE first. Separate domain/models, state aggregation, providers, actions and UI; **no OpenTUI imports in core/domain/provider modules**.
- Preserve version-1 JSON registry compatibility. Resolve `~/` only at runtime and keep saved project paths unchanged. Wolf Den may write **only its own local registry** using validated atomic, conflict-aware persistence.
- Git and GitHub remain independent, read-only **application providers**; GitHub uses authenticated `gh`, not stored tokens. Authorized development commits/pushes on the feature branch are fine.
- Manual registry Next Action remains authoritative until the separately approved v0.4 migration is implemented. Do not infer it from commits, PRs or issue counts.
- Wolf Den may eventually read an optional producer-owned status file only from explicitly registered project directories; it **must never write that file** or depend on HandyLab internals. No auto-discovery, orchestration, daemon, watcher, service or database.
- Preserve truthful unknown, stale, unavailable and loading states; never claim an agent is currently active from a timestamp or invent approval, work completion, project health or urgency.
- Do not use shell-interpolated project commands, delete repositories/directories, leak secrets/private paths, or leave the terminal corrupted. Use validated paths and subprocess argument arrays.

## HandyLab v2 execution

1. **Scope:** WOLFY explicitly authorizes one Chunk with outcome, exclusions, acceptance criteria and an ordered list of actual GitHub issues. A Phase does not grant blanket execution permission. A separately authorized small docs/hotfix assignment is also valid.
2. **Preflight:** inspect current branch/HEAD, worktree/index, remote and integrated prerequisites. Preserve other work. Never silently reset, clean, stash, overwrite, force-push or rewrite history.
3. **Branch:** fetch latest `origin/development` and create one Chunk branch (e.g. `feat/p04-c01-name`) or a focused `docs/...` branch. Never commit directly to `main` or `development`.
4. **Tasks:** work in roadmap order. Run proportionate checks and create useful checkpoints; **continue through authorized Tasks without a per-Task human gate**. Stop for unexpected risky/destructive work, material product decisions or an explicit WOLFY DESIGN APPROVAL gate.
5. **Integrated QA:** review all acceptance criteria and the combined diff; run applicable `pnpm typecheck`, `pnpm test`, `pnpm build` and `git diff --check`. For OpenTUI visual changes, provide PTY evidence plus real Kitty QA instructions; do not claim WOLFY visual acceptance from automated tests. Record pass/fail/not-run truthfully.
6. **Draft PR:** push one branch and open **one draft PR per Chunk** to `development`, link its issues, report outcome, risks, results, limitations and manual QA steps. Fix review feedback in the same PR.
7. **Approval:** stop for **WOLFY QA APPROVAL and explicit merge authorization**. Never self-approve, merge, close issues as accepted, tag/release or start another Chunk without the relevant human instruction. A Phase release has a separate WOLFY gate.

If interrupted, preserve a factual checkpoint in the existing issue/PR and re-read actual Git/GitHub facts on resumption. Never pretend that a stopped agent remains active.

## Shipped cockpit safeguards

Retain project radar and selected-project workbench, clear Git/GitHub states, accessible keyboard navigation and readable 120×32, 100×25, 80×24, 56×22 and 42×18 layouts. Preserve Wolfy Dark semantic colors, Settings registry safety and the terminal-owned font choice. Settings → Projects edits manual Next Action; deferred issue #28 is not automatically part of v0.4.

## Definition of done

Task results are verified or documented as gaps; the **combined Chunk** meets its scoped criteria or reports blockers. Present a linked, tested **unmerged** draft PR with actual evidence for WOLFY review. Agent verification is not human approval or a release.
