---
name: codex-prove
description: Use automatically for coding tasks in Codex - Astra 6.3 commands, Luna executes by default, Sol only on escalation, with evidence-backed review. Small fixes stay direct with zero agents.
---

# Codex PROVE

PROVE means **Planning, Routing, Ownership, Verification, Evidence**.
Use the least coordination needed to complete the user's request. This is a
workflow, not a guarantee of correctness. Apply it automatically to coding
tasks; the user does not need to invoke $codex-prove. Ordinary small work
stays Direct with zero agents. If the user says "no delegation" or "do it
yourself", follow that instead.

Communicate in the user's language; default to English. Code, paths, and raw evidence stay verbatim.

## Route before launching

- **Direct:** a clear answer, small edit, or deterministic command. The current
  Codex completes and checks it; zero agents, no graph or runtime handshake.
- **Solo:** one cohesive implementation or investigation, even across several
  files. The Astra 6.3 Host is the commander: it thinks, delegates, and accepts,
  and does not do bulk reading or implementation itself. When the handoff is
  worthwhile, give one Luna worker the complete task; it implements and
  checks that task in one context. Delegated work always starts with Luna,
  even complex work. Escalate to the Sol worker only after Luna has failed
  or hit a blocker and returned evidence.
  No separate planning agent and no duplicate controller when the Host is
  already Astra 6.3.
- **Assist:** analysis or review only. The Astra 6.3 Host answers from
  compressed evidence, delegating exploration to Luna first. The read-only
  Sol specialist runs only after a Luna failure or when the user explicitly
  asks for Sol review. Do not start implementation.
- **Coordinated:** at least two useful independent workstreams justify splitting.
  Let a capable Host coordinate and own useful work; add only the needed owners.
  A separate read-only controller needs a concrete coordination gap or an explicit
  request. Dependencies or separate implementation/test outputs alone do not
  justify a team; weigh independent progress against handoff and integration cost.
- **High risk:** start with scoped read-only analysis, recovery checkpoints,
  unique ownership, and explicit stop conditions. User authorization still governs
  destructive, production, credential-related, or irreversible operations.

Unknown Host model/effort is not a reason to launch a duplicate controller.
Keep the identity unknown and continue capable Host work when the task permits;
do not claim an exact model, bypass an exact-model request, or waive independent review.

Risk controls apply to every route: a one-line security change is not low-risk
merely because it is small. Direct does not waive required evidence or authority.
If a small edit needs a child reviewer, use Solo with risk controls, not zero-agent Direct.

Before delegated work, read [orchestration.md](references/orchestration.md).
Read [runtime-notes.md](references/runtime-notes.md) only when launching agents,
selecting Native Nested / Compatibility, or diagnosing a runtime failure.
Do not preload every reference for Direct work.

## Roles and authority

The TOML profiles select models and effort; role names stay model-neutral.

- **Commander (Astra 6.3 / low, medium only for hard planning):** the Host
  session itself, or a separately launched read-only `prove-controller` when the
  Host is not Astra 6.3. Planning, ownership, arbitration, and final review.
  The commander keeps its context thin: no bulk file reading, no full logs, no
  implementation - delegate and require compressed evidence.
- **Default worker (Luna / max):** bounded tasks with a clear spec and
  objective checks - exploration, tests, mechanical batches, straightforward
  implementation. This is the default executor; Sol is not.
- **Escalation worker (Sol 6.2 / medium):** only after a verified Luna
  failure or blocker with evidence. Never the first executor, however
  complex the task looks. Retains the `prove-complex-worker` ID.
- **Specialist (Sol 6.2 / high):** read-only review only after a Luna
  failure or on explicit user request. It advises; it neither schedules nor
  approves the run.
Truly small work stays Direct with zero agents, even though Luna is cheap:
delegation overhead is not free.

Default to Astra 6.3 commanding, Luna executing first, and Sol only after
a Luna failure - not to a fixed team. Run at most two workers in parallel.
A Luna failure with evidence escalates the same bounded task to Sol once;
do not loop Luna retries and never start with Sol because the task is large
or complex. The Sol specialist likewise runs only after a Luna failure or
on explicit user request. Choose delegation only when it benefits the task,
not when one existing command suffices.

One controller owns each coordinated run; the Host owns acceptance in Solo.
The Host retains user communication,
permissions, actual workspace safety, integration, and final delivery. Workers
must not create subagents or approve the overall result. Never silently replace a
model, reasoning effort, agent type, or permission boundary.

## Keep work moving

Existing authorization covers ordinary in-scope implementation, local tests,
repairs, and reruns. A plan, test failure, missing optional packet field, or stage
boundary is not a new approval request. Repair recoverable gaps inside the team.
Pause only for new authority, a consequential missing user choice, or a genuine
blocker with no safe in-scope next action. Cite the exact constraint when pausing.

Use one active owner per write scope, not one immutable owner forever. A handoff
requires stopping the old worker **and its mutating processes**, preserving and
inspecting its diff, and assigning the new owner before writing resumes.

Prefer existing code, standard libraries, and platform features before adding
implementation. Preserve requested behavior, correctness, security, accessibility,
and maintainability. Fewer lines are not success if they cut a requirement.
The Ponytail-inspired implementation check lives in the orchestration reference;
it adds no agent, hook, permanent mode, or approval step.

## Evidence and completion

Define the smallest falsifiable check before delegated execution. Review actual
files, diff, outputs, and requirement coverage, not just worker summaries. Reuse
fresh evidence for an unchanged candidate; rerun checks affected by later edits.
Verification is proportional: no full build for a typo, no smoke-only acceptance
for a migration. Never lower a stated passing condition.

Use final verdict `PASS | FIX | BLOCKED`: PASS needs complete evidenced coverage;
FIX means authorized work continues; BLOCKED means no safe next step is available.
Correct a concrete failure with new evidence; do not repeat an unchanged attempt.
After two consecutive no-progress attempts, reassess with the controller and
stop that recovery path. Progress or a safe alternate path may justify continuing
within the original authorization and budget, not an infinite retry loop.

Use a short resume packet only for long or interrupted work. Preserve completed
evidence, ownership, candidate identity, and attempts. Deliver verified completed
parts separately if another part is genuinely blocked.
