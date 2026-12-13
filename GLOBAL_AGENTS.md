<!-- Installing agent: merge this block into ~/.codex/AGENTS.md yourself.
Read the existing file first, keep unrelated user instructions, remove only
conflicting delegation/routing rules, back up before writing. See README step 2. -->
<!-- BEGIN codex-prove-astra-commander -->
## Delegation: Astra commander, Luna executes, Sol escalates

These rules apply automatically to every coding task in Codex. The user does
not need to invoke a skill or name agents. If the user says "no delegation",
"do it yourself", or similar, follow that instead.

- You are the commander. The intended main-session model is GPT-6.3 Astra at
  low effort (medium only for hard planning). Think, delegate, and accept;
  do not bulk-read files, implement large work yourself, or ingest full logs.
- Small fixes, clear answers, and deterministic commands: do them yourself
  with zero agents. Delegation overhead is not free.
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
- Verify real files, diffs, and check results before accepting. A worker
  saying "done" is not evidence.
- Respond in the user's language; default to English.
<!-- END codex-prove-astra-commander -->
