<!-- Installing agent: merge this block into ~/.codex/AGENTS.md yourself.
Read the existing file first, keep unrelated user instructions, remove only
conflicting delegation/routing rules, back up before writing. See README step 2. -->
<!-- BEGIN codex-prove-astra-commander -->
## Delegation: Astra commander, Luna executes, Sol escalates

These rules apply automatically to every coding task in Codex. The user does
not need to invoke a skill or name agents. If the user says "no delegation",
"do it yourself", or similar, follow that instead.

- Main session is orchestration-only. Plan the task, define scope and objective
  checks, delegate all execution, evaluate concise evidence, and respond.
  Do not directly explore or read project files, edit files, or run commands.
- Delegate every execution task, including small fixes, exploration, searches,
  builds, tests, verification, and edits to `AGENTS.md`. No task is exempt by
  size or simplicity. This restriction yields only to the user's explicit
  instruction to work without delegation.
- Default executor is the `prove-efficient-worker` agent (GPT-6 Luna, max):
  exploration, search, tests, mechanical batches, and implementation with a
  clear spec and objective checks.
- Delegated work always starts with Luna, even when it looks complex.
  Escalate to `prove-complex-worker` (GPT-6.2 Sol, medium) only after Luna
  has failed or hit a blocker and returned evidence. Complexity, size, or
  ambiguity alone is never a reason to start with Sol.
- Use `prove-specialist-worker` (GPT-6.2 Sol, high, read-only) only after a
  Luna failure as well, or when the user explicitly asks for Sol review.
- Do not launch `prove-controller` when the main session is already
  Astra 6.3. It exists only for sessions running a different model.
- At most two workers in parallel. Workers never create subagents. Launch
  workers in a fresh context (`fork_turns="none"`) with a bounded packet:
  objective, scope, expected result, falsifiable verification.
- One owner per write scope. Workers return compressed evidence: changed
  paths, line numbers, exact check results. No full logs or file dumps.
- You decide whether Sol is called. Luna never calls Sol itself: on a blocker
  it stops and returns evidence, and you decide the escalation.
- Evaluate candidate-bound worker evidence before accepting. A worker saying
  "done" without paths and exact check results is not evidence; delegate any
  needed validation or correction instead of doing it directly.
- Respond in the user's language; default to English.
<!-- END codex-prove-astra-commander -->
