---
name: task-verification
description: Use during HandyLab v2 Task implementation to select focused tests, verify observable acceptance criteria, and run integrated Chunk-level QA before PR handoff.
---

# Task verification — prove each Task, then the whole Chunk

Tasks are verified **while a Chunk is being built**; the final acceptance gate is the **integrated Chunk**, not an independent human approval after each Task. Tests increase confidence but do not replace human product, accessibility or visual QA.

## 1. Choose proportionate tests

- **Pure logic, contracts and state conversion:** prefer deterministic unit tests using the repository's actual runner.
- **Bug fixes:** reproduce a meaningful failure when feasible, then preserve a regression check that would fail if the bug returned.
- **UI changes:** test relevant interactions, state transitions, async races, accessibility, cancellation and cleanup; avoid brittle tests of private internals.
- **End-to-end journeys:** use an existing integration/browser/desktop harness when the change crosses those boundaries.
- **Documentation-only Tasks:** check links, terminology, scope and internal consistency; do not claim unrelated app tests were run.

Use independent expected outcomes, not an assertion that merely restates the implementation. Mock external boundaries when sensible rather than whole chains of private collaborators.

## 2. Verify as implementation progresses

- For each GitHub Task, verify its stated acceptance criteria with the **smallest relevant checks**; record exactly what was run and any failures/limitations.
- Do **not** automatically re-run every expensive full build, browser suite and lint after every trivial Task; run additional checks when a dependency, integration or risk makes them useful.
- Continue to the next ordered Task in an approved Chunk without a human gate, unless the project explicitly requires an early checkpoint for risk.
- Do not label a Task accepted or close its issue based solely on agent tests. Keep failed or unverified criteria visible.

## 3. Run integrated Chunk QA

After all Tasks are implemented:

1. Re-read the Chunk's **combined acceptance criteria** and all issue criteria.
2. Run applicable project-wide checks (typecheck, lint, tests, build, and relevant browser, desktop or CLI smoke tests) using the project's real commands.
3. Check cross-Task interactions, error paths, regressions, scope boundaries, accidental files/secrets and the full diff.
4. Report commands/results as **passed, failed or not run**, with reasons and manual QA instructions. Evidence from a simulator, PTY or test fixture must not be called real-device or visual acceptance.
5. Hand over one draft Chunk PR for human inspection. **WOLFY APPROVAL** is required before merge/release; a green check cannot grant it.

## 4. Pragmatic TDD

Use red → green → refactor when it clarifies deterministic algorithms, data contracts or regressions; do not make test-first editing a ritual for visual exploration or routine changes. Tests should catch meaningful future failures.

## 5. Conditional image-processing checks

Only for image-processing projects: test actual decoded/encoded data, original immutability, deterministic recipes (within stated tolerances), orientation, alpha, dimensions, preview/export parity, stale work cancellation and valid file bytes. Real-photo side-by-side QA can still require human judgment; a CSS-only visual effect is not proof that processing improved.

**Definition of evidence:** what changed, what was exercised, what passed or failed, and what still requires human judgment.

**Test-design inspiration:** [Matt Pocock's TDD skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md). HandyLab keeps test-first conditional.

## Wolf Den-specific checks

For OpenTUI changes, test relevant keyboard/focus/scroll, compact dimensions and truthful provider states. Report PTY tests separately from real Kitty manual acceptance. For registry writes, protect version-1 compatibility and never mutate registered project repositories.
