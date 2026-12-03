---
name: code-review
description: Use for a human-requested PR review or an agent's final self-review of an approved HandyLab v2 Chunk, including its combined Task acceptance criteria and full diff.
---

# Code review — verify the whole approved Chunk

A review assesses a **specific diff against agreed requirements**; it is not permission to merge. In HandyLab v2, the normal review unit is the **Chunk PR**, encompassing several GitHub Task issues. Separate review agents are optional, never mandatory.

## Pin the candidate

- Identify repository, head SHA, approved integration base, full combined diff, and any unrelated changes.
- Read the specific Chunk in `docs/ROADMAP.md`, its **ordered GitHub issues**, their acceptance criteria and the project's `AGENTS.md`.
- Check what changed in code, tests, migrations and documentation; do not substitute the PR author's claims for evidence.

## Two complementary questions

**1. Fidelity to the approved Chunk:** Do the integrated result and **each Task's acceptance criteria** match the agreed outcome, scope and non-goals? Are user-facing states, edge cases, dependency conditions and necessary tests accounted for? Was any work silently omitted or expanded?

**2. Engineering quality:** Is the implementation readable, localized, testable and safe? Inspect error handling, stale async results, resource cleanup, trust boundaries, accessibility, migrations, high-risk dependencies and unnecessary abstraction. Prioritize actual risks over generic preferences.

Static checkers help, but don't prove behavior or UX. A coding agent's self-review can catch defects and revise the **same authorized Chunk branch**; it **cannot** substitute for human acceptance or authorize future work.

## Report and correct

- Lead with actionable findings ranked by severity, referring to a specific file/behavior, evidence and possible fix.
- Distinguish blockers from smaller improvements, and verified defects from hypotheses that need testing.
- If no findings, say what you actually inspected and what remains unverified; don't claim visual, manual, real-device or photo-quality QA without evidence.
- Consolidate fixes within the Chunk scope, rerun relevant tests and integrated checks, and update the **same Chunk PR**.
- **Wait for WOLFY APPROVAL** before merge. Do not create new Task scopes or start the next Chunk based solely on review findings.

**Inspired by:** [Matt Pocock's two-axis code-review approach](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md). Adapted without mandatory subagents.
