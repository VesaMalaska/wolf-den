# Project Status Contract & Discovery — v0.4 design

**Status:** Eight core design decisions approved by WOLFY on 2026-12-03. **Planning/documentation only**: no v0.4 implementation Chunk, Task issues or coding authorized yet.  
**Related:** [Wolf Den roadmap](ROADMAP.md), [HandyLab v2 workflow](HANDYLAB-WORKFLOW.md), [future direction](FUTURE-DIRECTION.md), [v0.3 UX/config spec](V0.3-UX-AND-CONFIG-SPEC.md).

## Purpose and ownership

Wolf Den currently displays a manual registry `nextAction`, which causes duplicate maintenance. A producer-owned snapshot lets a registered project's own workflow report the latest observed work, handoff and human attention. Wolf Den consumes it **read-only**, without knowing whether the producer is HandyLab, Dingu, TopHat, a human or a script.

| Owner | Responsibility |
| --- | --- |
| Producer | Maintain truthful snapshot at meaningful transitions, validate it, and publish it safely |
| Shared contract | Portable, versioned schema and minimal tooling independent of any producer or consumer |
| Wolf Den | Read optional snapshots from explicitly registered directories; validate and present source, age, errors and fallback without affecting Git/GitHub |
| Human | Configure reporter instructions and retain all design, QA, merge and release authority |

This is **status reporting**, not agent orchestration. Never infer that an agent is currently running, that an approval was granted, or that a task finished just because a snapshot exists.

## Approved v1 snapshot

**Exact location relative to each registered project root:** `.project-status/status.json`. One file, one convention. No path override, auto-discovery, filesystem-wide search, database or history stream in v0.4.

**Illustrative example (not an actual reporter output):**

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-03T10:00:00Z",
  "state": "waiting",
  "currentWork": "Project Status Contract v1",
  "lastCompleted": "HandyLab v2 workflow integration",
  "nextAction": "Review the contract design",
  "needsHumanAttention": true,
  "attentionReason": "WOLFY design review requested"
}
```

Seven required core fields, even when the value is unknown, and one optional description:

| Field | Approved meaning and type |
| --- | --- |
| `schemaVersion` | Required integer, **1** for contract v1; independent of Wolf Den's app release version |
| `updatedAt` | Required ISO 8601 date-time with explicit time zone/offset, set when the producer actually updates the snapshot |
| `state` | Required enum: `unknown`, `in-progress`, `waiting`, `blocked`, `idle` |
| `currentWork` | Required nonempty descriptive string or `null` when unknown |
| `lastCompleted` | Required nonempty descriptive string or `null` when unknown |
| `nextAction` | Required nonempty descriptive string or `null` when unknown |
| `needsHumanAttention` | Required `true`, `false` or `null` when unknown |
| `attentionReason` | Optional nonempty string; only report a factual reason when known |

**State meanings:** `in-progress` = work was in progress *as last reported*, **not** an active process; `waiting` = awaiting a handoff/event/decision; `blocked` = a known obstacle prevents progress; `idle` = no current work is reported; `unknown` = no supported conclusion. The snapshot does **not** describe live agent session state.

Unknown information stays unknown: the producer writes `null` (or `state: "unknown"`) rather than guessing. A missing required field is a schema error, **not** implicit unknown. The optional `attentionReason` must not manufacture a reason when human attention is unknown. No Phase/Chunk/Task-specific IDs, agent IDs, heartbeats, process state, extra issue/PR/commit references or events in the initial contract.

**Schema:** portable JSON Schema is authoritative for runtime validation; optional TypeScript types are derived from it, not separately hand-maintained. Non-TS producers must be able to create and validate snapshots. Validation proves structure, not factual truth. A producer should write a complete validated document using a safe same-directory temporary file and atomic rename, not leave a partial snapshot.

## Contract package, CLI and Git policy

WOLFY approved a **small independent GitHub repository/package** for the schema, example fixtures, CLI and optionally generated TS types, rather than coupling producers to Wolf Den's runtime. The approved standalone repository is [VesaMalaska/project-status-contract](https://github.com/VesaMalaska/project-status-contract). Initial installation/distribution mechanism and generation/validator tooling remain implementation choices for P04-C01. No publishing pipeline, framework, or elaborate package infrastructure is authorized merely for this contract.

Minimal CLI commands:

- `project-status init`: create a minimal valid example at the fixed relative path; **never overwrite** an existing file or silently rewrite `.gitignore`.
- `project-status validate`: validate structure and version with field-specific actionable errors; use a nonzero exit code on failure.

The status snapshot is **Git-ignored by default** as a documented project setup step. A team may explicitly choose to version it in Git; the CLI and Wolf Den do not make that decision or commit it automatically. Respect local work and privacy; no private paths, secrets or invented client data in examples.

## Reporter skill — independent producer integration

Create a reusable **Project Status Reporter** skill in the separate [HandyLab Skills Library](https://github.com/VesaMalaska/handylab-skills-library). The skill describes when and how to report Task/Chunk start, verified result, blocker, PR handoff, observed WOLFY decision, merge/completion, and how to run the CLI validator before handoff.

**Human setup must explicitly install/enable the skill and require it in the project's ordinary agent instructions (`AGENTS.md` or equivalent).** Never assume an optional skill is remembered. The skill is *not* installed by this planning change and must not invent a status document before the contract exists. Pilot with one producer; the format must work without HandyLab.

## Consumer, failures and Next Action migration

Wolf Den reads snapshots **only** for registered project directories; a missing file is normal. Validate before interpreting any field. Keep the provider independent from local Git, GitHub and the registry. Never write producer-owned files.

| Snapshot condition | Selected-project Next Action and explanation |
| --- | --- |
| Valid snapshot and `nextAction` string | Show **reported Next Action** (not registry action) |
| Valid snapshot and `nextAction: null` | Show **Unknown (reported)**; do **not** resurrect manual action |
| Missing snapshot | Fall back to existing manual registry action, clearly labeled as manual |
| Invalid/unsupported version or malformed snapshot | Fall back to manual action with explicit status-source warning |
| Unreadable snapshot | Fall back to manual action with explicit read warning |
| Valid old snapshot | Continue showing reported action **with its age**; do not silently substitute the manual one |

If the manual fallback is itself absent, say **Not set (manual)** rather than inventing a next step. Keep the existing manual registry field and Settings → Projects editing during migration; do not synchronize/overwrite the two sources. Issue [#28](https://github.com/VesaMalaska/wolf-den/issues/28), the direct cockpit editor, remains deferred and outside v0.4.

Distinguish **missing file**, **valid report with unknown data**, **invalid document**, and **unreadable file**. A previous successful read with a later refresh failure is different from the age of a valid snapshot; any previously loaded information must not be presented as freshly read. Error in one status source must not suppress available Git/GitHub data. Keep selection/path changes and asynchronous refreshes from showing one project's old snapshot for another project.

**Freshness:** show `updatedAt` and report age. **No automatic expiry threshold or background checking in v0.4.** Read at startup and on the existing manual refresh path. Snapshot age is not a heartbeat. Presentation uses concise truthful labels in wide and compact OpenTUI layouts; implement precedence and source interpretation outside UI rendering with direct tests.

## Delivery and approval — HandyLab v2

The [roadmap](ROADMAP.md) is authoritative for the proposed **P04 → v0.4.0** Phase and four **proposed** Chunks:

1. **P04-C01 — Portable Contract & CLI** (standalone repository): schema, examples, optional TS types, `init`/`validate` CLI.
2. **P04-C02 — Reporter Skill & Pilot** (Skills Library + one pilot producer): factual validated workflow reporting and explicit human setup.
3. **P04-C03 — Wolf Den Status Discovery**: read-only provider, schema validation and independent missing/error/refresh behavior.
4. **P04-C04 — Cockpit Status Integration**: truthful UI, accepted Next Action precedence, full automated/Kitty QA and release readiness.

**C01 has three created Task issues in the standalone repository, linked in the roadmap, but execution is still gated. C02–C04 are outlines only.** The repo is initialized; no schema, CLI, reporter or Wolf Den runtime has been implemented and no executable Chunk has been authorized. A Chunk requires WOLFY's specific authorization and **real ordered GitHub Task links** before Dingu may execute it. One feature branch and generally one draft PR per Chunk in the **repository being changed**, followed by integrated QA and WOLFY APPROVAL. Wolf Den PRs target `development`; external repositories follow their explicitly approved integration branch. A v0.4 release remains a separate human gate.

## v0.4 acceptance and scope boundaries

- A valid snapshot from HandyLab **or another producer** appears in Wolf Den without manually maintaining Next Action.
- JSON Schema is authoritative and portable; `validate` accepts valid fixtures and rejects malformed/unsupported examples with useful errors. `init` never overwrites.
- Missing, invalid, unreadable and unknown are represented honestly; old snapshots show age; independent Git/GitHub work stays visible.
- Producer's explicit unknown action remains unknown; manual fallback works only in the approved circumstances.
- Reporter has explicit human setup instructions and produces a verified snapshot; no claimed approval or live execution without evidence.
- No database, daemon, watcher, agent orchestration, event bus, filesystem-wide project discovery, CLI-driven Git mutations or extra producer integration framework.

**Deferred independently:** Where Was I?, recent commits, cross-project review queue, search/filter, optional docs discovery; v0.5 Agent Awareness and later visions remain separate.

**Small details for C01/C04 implementation:** choose exact independent repository name, JSON Schema validator/type generator and simple distribution approach; specify timestamp error format and conditional `attentionReason` checks consistent with the approved nullable fields; settle compact UI copy and refresh error behavior against the approved precedence table. These are execution details, **not permission to expand the eight approved design decisions**.

**Guiding rule:** HandyLab philosophy — dead simple; enough to solve the real problem, no TopHat-style expansion.
