---
name: codebase-design
description: Use for design decisions, new module boundaries, contracts, adapters, dependency boundaries or architectural refactoring within an approved HandyLab v2 Chunk or explicit design assignment.
---

# Codebase design — small interfaces, meaningful capabilities

Use this skill inside the **authorized Chunk scope**. A design question is not automatic permission to redesign the product or entire codebase. Optimize for understanding and maintainability, not an extra layer of abstractions.

## Find the meaningful boundary

- Start with the Chunk's intended outcome and the specific Task that needs a design decision. Trace current behavior through code and existing tests.
- Prefer a cohesive module hiding real complexity behind a small, stable interface over many thin pass-through wrappers.
- Make inputs, outputs, errors, lifecycle, invariants and cost/performance constraints understandable at the boundary.
- Favor named concepts over ambiguous primitives when they prevent repeated interpretation or invalid states.
- Keep changes localized. If one feature reaches across many unrelated layers, consider a smaller and better-owned responsibility.
- Make dependencies testable without inventing adapters or plugin systems for hypothetical futures.

## Match the actual stack

- UI components should own presentation and interaction; pure business rules and serialization should remain testable without the UI framework **where useful for this project**.
- Browser, server, native and external-service boundaries need explicit trust and lifecycle rules when the project actually crosses those boundaries.
- For image-processing projects, a stable recipe/processing contract with real decoded/encoded-data checks may be valuable; don't add a browser/Node adapter pair unless both are in the approved scope.
- Design tests around observable behavior and public seams instead of chains of private helpers.

## Check whether an abstraction earns its place

Ask what complexity the interface hides, how many callers need to understand it, whether removing the layer would simplify things, and which real changes it makes easier. Base the answer on current code, not speculative platform plans.

If a substantial architecture change exceeds the approved Chunk, **stop and propose a decision** rather than expanding the implementation on your own. Routine refactoring needed for the assigned Task may stay within the Chunk.

**Inspired by:** [Matt Pocock's codebase-design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md). Adapted for HandyLab v2.
