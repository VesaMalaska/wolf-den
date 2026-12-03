---
name: diagnosing-bugs
description: Use for investigating a defect, regression, flaky test, race condition, performance problem or corrupted output within an approved HandyLab v2 Chunk or a specifically authorized investigation.
---

# Diagnosing bugs — evidence before guesses

Diagnose within the **assigned Chunk/Task scope**. If a new, unrelated defect is found, record evidence and propose separate work; do not silently expand the Chunk.

## 1. Establish the observable failure

- Record actual versus expected behavior, affected version, environment and reproduction conditions.
- Prefer the fastest reliable signal that fails **on the actual symptom**: a small regression test, browser/CLI scenario, controlled fixture, profiling probe or repeatable manual steps.
- Try reproducing on the relevant commit before declaring root cause. If it cannot be reproduced, report what was tried and what is still unknown.
- Keep private user data, credentials, images and local paths out of committed fixtures and public reports.

## 2. Isolate and explain

- Minimize the failing input and moving parts without accidentally hiding the defect.
- Separate a regression from an existing limitation; identify a small number of falsifiable hypotheses.
- Use logs, boundary checks and code inspection to distinguish causes, not a random series of speculative rewrites.
- For intermittent failures, run repeated controlled trials and record rates rather than relying on a test that always passes.
- For image-processing defects where relevant, inspect decoded/encoded pixels, alpha, clipping, orientation, stale results, memory use and processing boundaries.

## 3. Repair the smallest cause

- Change only the responsible area within the authorized work; verify the original failure signal changes and check neighboring behavior proportionately.
- Keep a regression test when it could actually catch recurrence.
- Report any unverified edge conditions or plausible second causes. Silence in logs or a CSS-only workaround is not evidence of a real fix.

## 4. Report clearly

Describe reproduction evidence, root cause and confidence, exact fix, commands/results, and remaining risk. For an in-scope Task in a multi-Task Chunk, continue according to the roadmap after appropriate checks; **integrated QA and WOLFY APPROVAL occur at the Chunk gate**.

If a blocker or out-of-scope discovery prevents safe progress, stop with a factual handoff and options. Never invent a diagnosis.

**Inspired by:** [Matt Pocock's diagnosing-bugs](https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md). Adapted for HandyLab v2.
