# Astra 6.3 commander fork

Fork of [yehyakin/codex-prove](https://github.com/yehyakin/codex-prove)
(Apache-2.0), patched so GPT-6.3 Astra is the orchestration-only commander.
The main session plans, delegates every execution task, evaluates concise
worker evidence, and responds. It does not inspect project files, edit files,
or run commands.

## Roles

| Role | Model | Effort | Job |
|---|---|---|---|
| Host / commander | `gpt-6.3-astra` | low (medium only for hard planning) | Plan, route, arbitrate, evaluate concise candidate-bound evidence, final acceptance. No direct project reads, edits, or commands. |
| `prove-controller` | `gpt-6.3-astra` | low | Separate read-only coordinator, only when the Host is not already Astra 6.3. Never launch a duplicate controller. |
| `prove-complex-worker` | `gpt-6.2-sol` | medium | Escalation only after a verified Luna failure or blocker. Never first. |
| `prove-specialist-worker` | `gpt-6.2-sol` | high | Read-only review only after a Luna failure or on explicit user request. Advises, never approves. |
| `prove-efficient-worker` | `gpt-6-luna` | max | Default executor: bounded tasks with a clear spec and objective checks. |

## Rules that protect the Plus allowance

- Every execution task is delegated, including small fixes, exploration,
  searches, builds, tests, and verification. Only a request needing no
  execution may be answered directly from supplied context.
- Luna always first: Sol is roughly 20x Luna's credit cost, so Sol runs
  only after Luna fails or hits a blocker with evidence - never first,
  however complex the task looks.
- At most two workers in parallel. Workers never create subagents.
- Workers return compressed evidence: paths, line numbers, check results.
  No full logs or file dumps into the commander context.
- One owner per write scope; overlapping writes are serialized.
- No Fast mode, no persistent/ultra effort on the commander.
- Role instructions default to English; replies follow the user's language.

## What changed vs upstream

- `prove-controller`: `gpt-6.1-sol`/high -> `gpt-6.3-astra`/low, commander
  discipline (thin context, max two parallel workers) added to instructions.
- `prove-specialist-worker`: `gpt-6-astra`/high -> `gpt-6.2-sol`/high.
- Skill and runtime notes: Astra 6.3 Host is the commander, Sol/Luna execute.
- Role instructions default to English instead of Chinese; replies follow
  the user's language.
- v2: Luna is the default executor; `prove-complex-worker` became the
  Sol 6.2/medium escalation worker instead of the default Sol 6.1/high
  Solo executor.

Automatic mode: the skill allows implicit invocation and GLOBAL_AGENTS.md
holds the always-on delegation block for `~/.codex/AGENTS.md`. After
installing both, select Astra 6.3 at low effort for the main Codex session
and write ordinary requests - no `$codex-prove` invocation needed. Say
"no delegation" or "do it yourself" to explicitly opt out for one task.
