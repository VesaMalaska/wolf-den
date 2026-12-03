---
name: chunk-planning
description: Use when the human asks to define a release Phase, plan a cohesive Chunk, propose or order its GitHub Task issues, or clarify dependencies. Planning only; never create issues or authorize execution without explicit approval.
disable-model-invocation: true
---

# Chunk planning — outcomes first, tickets second

Plan within the HandyLab v2 **Phase → Chunk → Task** model. A **Phase** is one planned release version; a **Chunk** is one cohesive result with one integrated human approval gate; a **Task** is a bounded implementation unit, usually a GitHub issue. A *Slice* is an optional description of a thin working result, not another required level.

## 1. Find the approved boundary

- Read `docs/ROADMAP.md`, the project's approved `docs/HANDYLAB-WORKFLOW.md` **when present**, current code and relevant issues/PRs.
- Identify the Phase's release goal and acceptance criteria. Map Phases through the intended MVP at a useful level, but **detail only the next approved or proposed Chunk**.
- If the Chunk outcome/scope is not approved, propose its boundaries and acceptance first; don't create issues or begin implementation.
- Separate verified project facts from proposals and unknowns; do not pretend a future issue or milestone already exists.

## 2. Design one coherent Chunk

- Give the Chunk an outcome that can be **demonstrated and reviewed as a whole**. Include in/out of scope and integrated acceptance criteria.
- Split into **small, verifiable Tasks**, each with a clear purpose, relevant checks, and constraints. Do **not** create an artificial human approval or PR gate for each Task.
- Put Tasks **in explicit execution order in the roadmap**, using real GitHub issue references once approved. Name genuine prerequisites; avoid invented sequencing where work is independent.
- Choose a Chunk size that one agent can safely work through with checkpoints, proportionate task checks and one final integrated QA/PR. If too large or unclear, propose smaller Chunks.
- Prefer a thin, end-to-end working capability when practical. Enabling tasks, design investigations or contract work are fine when independently verifiable.
- Identify high-risk/irreversible actions needing an earlier **explicit human checkpoint**, rather than silently bypassing the Chunk gate.

## 3. Ask for planning approval

Present: Phase version/goal, Chunk ID/outcome, acceptance criteria, ordered Task proposals with real dependencies, and what the human can validate at the final gate.

**This skill is planning only.** Do not create, assign, update or close GitHub issues or start a Chunk unless the human expressly authorizes that action. An approved roadmap is not blanket authorization to implement all Chunks.

After a Chunk's approved merge, update the plan only if its goals/order materially changed; do not create duplicated task-status ledgers. GitHub issues and PRs provide implementation facts.

**Inspired by:** [Matt Pocock's to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md). Adapted for HandyLab v2.
