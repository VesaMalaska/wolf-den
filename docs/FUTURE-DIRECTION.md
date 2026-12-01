# Wolf Den — Future direction (vision note)

**Recorded:** 2026-12-01  
**Status:** Preliminary product direction discussed with and accepted by the owner as a basis for later planning. **Not an implementation roadmap, issue list, finalized specification, or authorization to begin future work.**  
**Current priority:** Complete v0.4 (Project Awareness) under the existing scope before detailed planning of subsequent releases.

## Product direction

Wolf Den remains a local-first, human-centered developer cockpit: understand projects, see what needs attention, and resume work. Extend that situational awareness to agent sessions without turning Wolf Den into a workflow or agent orchestration framework.

| Version | Direction | Preliminary scope |
| --- | --- | --- |
| v0.4 | Project Awareness | Existing Project Status Contract plan: producer-owned project snapshots and their read-only consumption. No scope expansion. |
| v0.5 | Agent Awareness | Agent Status Contract (working name), Agent Radar, Attention Queue, agent-specific adapters and navigation to the relevant existing session. TUI remains the primary interface. |
| v0.6 | Agent Interaction | Possible explicit permission responses, communication with agents and notifications. Details, security boundaries and feasibility remain open. |
| v0.7+ | Beyond the Terminal | Possible additional desktop GUI, remote access or mobile interface, only where observed use justifies them. TUI need not be replaced. |

The later version labels are tentative; no delivery dates, task breakdowns or implementation commitments are implied.

## Architectural direction

- Keep project workflow status distinct from live agent session state. A project may have zero, one or several agent sessions; a workflow in progress does not prove a running agent. A completed agent turn does not prove task completion or human acceptance.
- Wolf Den consumes independent sources of truth. HandyLab is one possible producer, not a required dependency. Agent-specific adapters may later normalize provider-specific events without imposing their vocabulary on project snapshots.
- Preserve presentation-independent domain, provider, aggregation and action boundaries. Keep OpenTUI-specific layout, input and rendering in the presentation layer.
- Keep the system local-first and small. Do not introduce a daemon, event bus, database, network API, shared-package framework, agent session tracking or GUI in v0.4 for hypothetical future requirements.
- Future agent interaction would require separately approved changes to the current read-only/action boundaries, with explicit human authorization, trusted session identity, failure handling and provider-specific security review. No automatic permission approval or arbitrary command execution is implied.

## v0.4 compatibility assessment (planning review, 2026-12-01)

Reviewed the development branch's [roadmap](ROADMAP.md), [Project Status Contract plan](PROJECT-STATUS-CONTRACT-PLAN.md), [agent instructions](../AGENTS.md), [domain model](../src/domain.ts), [project aggregation](../src/projects.ts) and initial UI imports/helpers in [ui.ts](../src/ui.ts).

**Conclusion:** the existing v0.4 plan is compatible with the future direction. No new deliverables or prerequisite refactor are warranted by this review. The contract is not finalized, and implementation has not been verified.

Existing strengths:
- Producer-independent, versioned JSON snapshot and portable JSON Schema; no runtime dependency on the external reporter skill or producer workflow.
- Explicit distinction between snapshot age and agent liveness, independent source failures and separate registry/manual next action ownership.
- Existing domain model and project aggregation are separate TypeScript modules without OpenTUI imports. Project registry entries have stable local IDs; reconciliation already considers project ID and configured targets.

Small design checks to apply within the existing v0.4 tasks when their details are approved (recommendations, not new approved scope):
1. Keep the Project Status Contract about project workflow only. Do not add agent session IDs, heartbeats, process state, event logs, permission requests or agent-specific fields in anticipation of v0.5. Keep the schema version independent of the Wolf Den release version.
2. Model the new project status source independently of Git, GitHub and registry data. Preserve missing/invalid/unreadable/old distinctions and source timestamp; an old snapshot's age and a failed refresh with previous data are different facts. A valid snapshot with an unknown next action is not automatically equivalent to a missing snapshot.
3. Put source validation, freshness interpretation and Next Action precedence in presentation-independent code with direct tests. Render the result in OpenTUI; avoid embedding policy in UI text/layout. Resolve fallback semantics as already required in the contract plan, explicitly labeling any manual fallback.
4. Associate loaded state with the registered project ID and relevant resolved path. Extend existing reconciliation and refresh behavior to avoid carrying a previous project's snapshot over after path changes or accepting late asynchronous results for removed/reconfigured projects. No need for a globally unique ID in the snapshot or a generic provider framework.
5. Keep reads independent and failures isolated; a missing or invalid snapshot must not suppress Git/GitHub data. Treat snapshot strings as untrusted display data, not commands or trusted executable links. Cover relevant source and fallback edge cases with the existing task tests.

These checks are a way to implement the existing plan cleanly, not additional functionality. Do not change the roadmap or open implementation issues on the strength of this note alone.

## Open questions for later planning

- Which agent runtimes actually expose reliable session events and session navigation? Which adapter should be proven first?
- How should session identity, project/worktree association, stale sessions and multiple simultaneous sessions be represented?
- Is locally persisted latest state sufficient, or is a background process justified by actual needs? Should attention items survive restarts?
- What actions can be safely supported without bypassing the agent's native approval model?
- Does TUI meet the actual v0.5 workflow? Evaluate real usage before deciding on GUI/remote/mobile architecture.

Revisit after v0.4 implementation and owner acceptance. Design the smallest useful v0.5 then; revisit v0.6 and later independently.
