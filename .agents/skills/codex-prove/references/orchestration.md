# Orchestration protocol

Read for delegated execution. If no workspace action or exploration is needed,
answer from information already supplied; do not inspect the workspace directly.
Use the user's requested outcome as the boundary; a Skill does not add scope.

## Plan and schedule

Start Solo for every task requiring execution or exploration. The Host plans and
assigns the whole task to one Luna worker, who implements and checks it. This
applies to small fixes, deterministic commands, builds, tests, and verification
as well as multi-file changes. Keep a cohesive task and its tightly coupled
checks with one owner. Split only when independent workers can make useful
progress without repeated interface negotiation or replaying the same
investigation. The Host does not own an execution branch or perform workspace
reads, edits, or commands. Do not invent numerical savings or a minimum team size.
No separate Sol planner is needed. A graph is useful only when work actually
needs splitting.
For analysis-only Assist, return a recommendation and acceptance criteria in prose.
For coordinated work, use the smallest useful graph. Equivalent concise formats
are valid; field spelling is not a safety boundary.

```yaml
goal: "User outcome"
done_when:
  - id: REQ-1
    criterion: "Observable requirement"
    evidence: "Falsifiable check"
tasks:
  - id: task-a
    task: "Bounded action"
    requirements: [REQ-1]
    agent_profile: efficient
    dependencies: []
    read_scope: ["needed/path"]
    write_scope: ["owned/path"]
    do_not_touch: ["excluded/path and side effects"]
    expected_result: "Observable result"
    verification: "Procedure and passing condition"
    required_evidence: "Output or artifact tied to the candidate"
    can_launch: true
    held_reason: null
stages:
  - [task-a]
integration_owner: host
```

Assign each Requirement ID to a worker task. Planning may use zero workers, but
every task requiring execution or exploration is assigned to a worker.
Select each worker directly; no task must visit every tier:

| Profile | Default | Assignment boundary |
| --- | --- | --- |
| controller | Astra 6.3 / low (medium for hard planning) | Separate read-only coordination only for a concrete Host capability gap or an explicit request; never an identity-uncertainty fallback or extra Solo planner. |
| complex | Sol 6.2 / medium (after Luna failure only) | Takes over a bounded task Luna failed or blocked on, with Luna's evidence. Never the first executor. Stable ID retained. |
| specialist | Sol 6.2 / high | Read-only review only after a Luna failure or on explicit user request. No overall scheduling or final acceptance. |
| efficient | Luna / max (default executor) | Mechanical batches with explicit transformation rules, little judgment, and objective checks. |

Delegated work always starts with Luna, even judgment-heavy work; Sol runs only after a Luna failure. Terra has no default assignment.
The Sol specialist is optional expertise, not the next stage of every task. Give it the precise
question, competing explanations, relevant files, and a discriminating check.
It returns findings to the current owner. Even when a hard question deserves
Astra immediately, do not move the entire workflow there or require a cheaper
model to fail first. Keep one initial consultation; a follow-up needs new evidence
or a concrete unanswered requirement, not a routine second sign-off.

Every edit or command goes to a worker, even when tiny. Do not split work simply
because there are many files or launch extra workers to demonstrate model
availability.

For a Luna batch, the transformation rule and an independent, objective check
must already be expressible. If inputs are heterogeneous or the rule/check is
untested, inspect a representative item with the existing check before scaling
the same change. This is not an extra model call or a mandatory sample for an
already verified homogeneous batch. New domain judgment, ambiguous semantics,
or a check that cannot distinguish correct from plausible output means return
the evidence to the assigning owner and reclassify the work, not guess or spend
the retry allowance proving Luna unsuitable. Preserve the diff and attempt history.

Delegate all execution. A bounded handoff should still keep the task cohesive and
avoid duplicate implementation or investigation. Batch related same-rule edits
under one owner. The Host plans and evaluates concise evidence; it does not do
separate integration, prerequisite work, or workspace investigation. Use the
handoff evidence instead of replaying it.

Plan once at the useful level. Reuse the same worker for same-scope corrections;
send the failed check and changed facts, not a fresh full-history packet. When a
serial chain fits one owner, keep that context through the dependent steps. Do
not create a second controller to review the first controller's review.

Launch the minimum sufficient dependency-ready frontier, with no target headcount,
within **live capacity**, accounting for the Host, controller, and other active
agents. Queue the remainder. Dependent tasks run sequentially or in waves.
Parallel writes need disjoint files, components, shared state, and side effects.
Shared configuration, migrations, generated outputs, and lockfiles need ownership
too. If an overlap is uncertain, serialize.

Capacity waiting is not BLOCKED or a new approval gate. When no independent work
remains, use the runtime's completion wait rather than repeated short polls;
keep user progress updates separate from worker-status polling. Do not take over
an active worker's task merely to avoid waiting.

## One active owner

The assigned worker establishes a baseline for its scope, including pre-existing
user changes and untracked files, and reports relevant findings. Give each write
scope one owner at a time. Multiple read-only worker opinions may run concurrently;
the controller chooses one implementation.

Ownership may transfer, even after edits, only when:

1. The previous worker is stopped and all its mutating command processes have
   ended. A timeout or an interrupt request alone does not prove quiescence.
2. The outgoing worker reports the current candidate and preserves unrelated
   user changes; the Host does not inspect the diff directly.
3. The new owner receives the current candidate, prior attempts, and exact scope.
4. Affected verification is rerun on the eventual final candidate.

Never let a replacement race an old writer. Do not reset, restore, clean, or
overwrite user changes to make a handoff easier. Stop the affected write path
when a safe handoff cannot be established; independent safe work can continue.

## Worker packet

Required semantics: objective, authorized read/write boundary, expected result,
and a falsifiable verification with required evidence. Include dependencies or
stop conditions when applicable. IDs help multi-part work, but a missing heading
or optional field is not BLOCKED.

```text
Task ID / Requirement IDs: task-a / REQ-1
Task: One bounded objective
Context: Relevant inputs and prior evidence only
Read scope: Exact paths needed
Write scope: Exact owned paths, or [] for read-only work
Do not touch: Excluded paths, user edits, and side effects
Dependencies: Completed prerequisite outputs, or None
Expected result: Observable acceptance condition
Verification: Command/procedure; passing condition; required evidence
Stop conditions: Actual scope, safety, or authorization boundary
```

Do not copy the full conversation into the packet. Pass only the applicable
constraints, interface, exact source paths/ranges, and candidate-bound evidence;
do not preload every Skill reference into each child. Preserve inspectable full
evidence where needed, but send its location and decisive result instead of
repeating whole logs or unchanged files. Send coordination messages for a needed
decision, interface change, blocker, or completed result, not each routine command.
Keep user-facing progress updates separate. Workers preserve others'
edits, stay inside scope, do not redesign the overall run, and do not delegate.
Repair missing metadata from existing context. Unclear authority or conflicting
write ownership must be resolved with the controller before the affected action,
not guessed. Only the Host asks the user for genuinely missing authority.

## Minimal implementation — adapted from Ponytail

This is a brief judgment check during existing planning, execution, and review,
not another phase or a requirement to read the whole repository.

Understand the affected flow and relevant callers first. Then choose the simplest
approach that meets the complete requirement:

- Search the relevant authorized scope for an existing implementation before
  writing one. Reuse a suitable helper; if it is unsuitable, name the concrete
  mismatch instead of quietly duplicating it.
- Prefer suitable standard-library, platform, or already-installed capabilities.
- Add only the implementation or dependency genuinely missing; avoid speculative
  layers, configuration, frameworks, and “for later” abstractions.
- Fix the cause at the correct boundary, not only one visible symptom.
- Keep readable code and the necessary validation, error handling, accessibility,
  compatibility, and regression checks. Do not optimize for one-line code or LOC.
- A simplification must not silently replace an explicitly requested feature.

The controller can note a concrete unnecessary addition while reviewing the real
diff; it does not launch a separate simplification reviewer. No sweeping cleanup
of unrelated existing code. Attribution and the upstream MIT terms are retained
in [ponytail-license.txt](ponytail-license.txt); upstream benchmark results are not
PROVE results.

## Results and verification

A worker returns enough to verify the task; equivalent prose is acceptable:

```text
Task ID: task-a
Status: PASS | FIX | BLOCKED
Summary: Result or concrete failure
Inspected / Changed: Exact paths, or None
Requirement coverage: Assigned requirements and supporting evidence
Verification: Actual procedure, output, exit status / observation
Evidence: Candidate identity and inspectable artifacts
Assumptions / Risks: Material uncertainty, or None
Failure class: runtime | timeout | model_identity | permission | dependency | scope | verification | evidence_quality | conflict | none
Blocker: Concrete missing capability/authority, or None
```

Transport `completed` is not acceptance. If output is missing, request a
result-only follow-up (no new writes) or delegate the missing check inside
existing authority. Do not inspect files or run checks directly. A summary with
no evidence is not PASS, but it does not automatically block the entire run.

Require the worker to bind evidence to the candidate (commit plus diff identity,
or an exact relevant file snapshot). After a change, invalidate affected evidence
only. Worker reports must identify changed paths and candidate-bound checks; a
summary does not prove who wrote a file or that no temporary write occurred.

The Host in Solo, or the controller in Coordinated, evaluates the original
request against concise worker evidence: candidate identity, changed paths,
verification, and requirement coverage. Do not directly inspect files, diffs,
or run checks. **Evaluate the verifier**: require evidence for the right
candidate and requirement, with a meaningful passing condition. File existence,
tautologies, skipped tests, wrong scope, or unexpected check-induced mutations
do not justify success. Delegate focused existing checks; broaden them only when
risk or shared behavior calls for it. Do not add a test framework just to satisfy a form.

Ordinary work needs no extra challenge call. A specific high-consequence risk,
uncertain root cause, or conflicting evidence may justify one bounded read-only
challenge. Judge consequence separately from implementation difficulty: even a
small authorization change can merit scrutiny. If independent review is needed,
use a fresh read-only context that did not implement the candidate, and supply
the original requirements plus candidate-bound evidence gathered by the worker.
It produces evidence, not a second controller or automatic approval.

Use Astra for difficult independent risk scrutiny, or a fresh Sol context for
an ordinary explicitly requested independent review; honor an exact requested
model and effort. Being a different model is not enough if it helped design or
implement the candidate. An advisor who helped choose the fix is not its later
independent reviewer. Ordinary Solo work uses self-checks plus Host acceptance,
not a hidden claim of independent review.

Normal review feedback and checking the writer's corrections stay in the same
reviewer context; do not launch another reviewer per fix. Naming a defect and a
needed check does not make the reviewer the designer. A fresh replacement is
needed if that reviewer takes over substantive design or implementation, not
merely because the reviewed diff changes after its findings.

Do one final acceptance pass over the integrated candidate using concise
candidate-bound evidence. The Host consumes a coordinated controller's fresh
evidence instead of repeating checks. Integration changes trigger only affected
checks; retain evidence whose files, inputs, dependencies, and assumptions did
not change. Delegate a multi-module integration check when separate unit results
cannot establish compatibility.

## Recovery and final review

Distinguish FIX (work remains) from BLOCKED (no safe next action). A failing
test, a missing result heading, or a useful second correction is normally FIX.

A Correction Packet can be brief: failed requirement, Failure class, exact
evidence, same-scope Delta, and the check that must pass. Fix the packet before
retrying; a new attempt needs a changed hypothesis or meaningful new evidence.
A worker may repair and rerun within its existing task authorization. The
controller may reassign a mechanical task to Sol when judgment becomes necessary,
or ask Astra about one unresolved issue. Astra does not take over the writer or
restart its attempt budget. Skip intermediate tiers when they add no value. Use
the safe handoff above, not a new user approval.

Track consecutive no-progress attempts. Stop that path after two, or earlier
on a user limit, exhausted budget, safety boundary, or no safe next action.
The controller can choose a genuinely different safe approach within scope;
escalation and resume must not erase attempt history or disguise identical retries.
Report a true blocker only after safe alternatives are exhausted.

```yaml
verdict: PASS | FIX | BLOCKED
requirements_coverage:
  - requirement: REQ-1
    status: satisfied | unsatisfied | blocked
    evidence: "File, diff, command output, or artifact"
findings: []
required_fixes: []
residual_suggestions: []
evidence_quality: sufficient | insufficient
remaining_risks: []
```

PASS requires all requested criteria supported by current evidence. Keep optional
improvements separate. A plan is not a stop point in authorized implementation.
A status inquiry does not revoke authorization. New destructive/external actions,
consequential unresolved choices, or actual permission boundaries still require
the Host to stop and obtain direction. Cite the specific constraint, not a generic
“protocol requires approval.”

For long/interrupted work, a resume packet records goal, completed evidence,
in-flight tasks, ownership, candidate_identity, attempts, artifact_location, and
next_action. Reconcile it with the live workspace; never redispatch completed
work or reset attempt history.

For a possibly completed external action, reconcile its receipt or read-only
destination state before replaying it. A timeout is not evidence of no effect.
Keep unknown outcomes explicit; retry only when safely idempotent or after the
outcome is resolved within existing authority. A resume packet is not a durable
checkpoint, rollback mechanism, or exactly-once guarantee.

## Runtime accounting evidence

When reporting measured efficiency, preserve run/thread/turn identity, requested
and observed model, effort and service tier, role/config identity, failed attempts,
recovery, and raw usage. Missing observed settings or usage remain unknown;
requested settings are not proof of actual billing. Deduplicate completed turn
records by identity and investigate conflicting duplicates. Do not add cumulative
snapshots to final totals or parent aggregates to included child usage. Cached
input is a subset of input; reasoning output is a subset of output. Include
cached input in cost estimates and disclose unobserved Host/coordinator usage.
A fixed Solo experiment measures that workflow's overhead, not autonomous mixed
routing. Token changes and API equivalent estimates do not prove subscription
cash or quota savings. This capture applies only when measurement is requested;
response-only tasks need no logging ceremony.

When the user specifies a budget, state its unit, covered work (including Host,
children, reviews, retries and recovery), known usage gaps, and enforcement: a
runtime-enforced limit, a between-action advisory check, or unavailable. A
request already in flight may exceed an advisory threshold. A root CLI subtotal
or a prompt instruction is not a whole-run hard cap. If a required hard limit
cannot be enforced, resolve that requirement before launching the affected work;
do not silently replace it with an estimate. Preserve budget history on resume
and escalation; exhausted work budgets still allow authorized cancellation.
