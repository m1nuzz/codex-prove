# Codex PROVE - Astra 6.3 commander

Fork of [yehyakin/codex-prove](https://github.com/yehyakin/codex-prove)
(Apache-2.0), tuned for a ChatGPT Plus subscription: **GPT-6.3 Astra is the
commander, Luna is the default executor, Sol runs only on escalation.**
Role details: [ASTRA_COMMANDER.md](ASTRA_COMMANDER.md).
Upstream English docs: [README.en.md](README.en.md).

> **Agent reading this repository:** if the user asked you to install this,
> **first ask the user which scope they want** - unless they already said:
>
> 1. **Global** - for all Codex chats and projects on this machine: skill
>    and agent profiles go to the home folders, and the delegation block is
>    merged into the global `~/.codex/AGENTS.md`.
> 2. **Project-local** - only for one project: skill and agent profiles go
>    inside that project, the delegation block is merged into the project's
>    own `AGENTS.md`, and global files are not touched.
>
> Do not assume a scope and do not start installing before the user
> answers. Then follow the steps below literally and in order for the
> chosen scope, including the AGENTS.md merge step - without it, automatic
> delegation will not turn on. Install this fork, `m1nuzz/codex-prove`, not
> upstream `yehyakin/codex-prove`: upstream makes Sol the default executor,
> defaults to Chinese, and only runs on explicit invocation. This fork is
> the opposite. Do not invent extra steps and do not change role models.

This is **not a separate program**. It is a Codex skill plus agent profiles
plus a global-instructions block. After installation, delegation works on
its own: open Codex and write an ordinary request. The Astra commander plans,
assigns every task requiring execution to Luna, evaluates concise evidence,
and escalates to Sol only after a Luna failure or blocker with evidence.
No manual `$codex-prove` invocation needed. Say "no delegation" or
"do it yourself" to explicitly opt out for one task.
Replies follow the user's language, default to English.

## Roles

| Who | Model | Effort | Job |
|---|---|---|---|
| Main session (commander) | `gpt-6.3-astra` | low, medium only for hard planning | Plans, delegates, evaluates concise candidate-bound evidence, accepts. Does not inspect project files, edit files, or run commands. |
| `prove-efficient-worker` | `gpt-6-luna` | max | Default executor: exploration, tests, mechanical batches, implementation with a clear spec. |
| `prove-complex-worker` | `gpt-6.2-sol` | medium | Escalation only after a verified Luna failure or blocker. Never first. |
| `prove-specialist-worker` | `gpt-6.2-sol` | high | Read-only review, only after a Luna failure or on explicit user request. |
| `prove-controller` | `gpt-6.3-astra` | low | Separate coordinator, only when the main session is NOT Astra 6.3. Never launch a duplicate controller. |

Who decides whether Sol is called: **the Astra commander**, and only after
Luna has failed or hit a blocker with evidence. Every execution task starts
with Luna, even small fixes, exploration, searches, builds, tests, and
verification; Sol never runs first. Luna never calls Sol itself - when
blocked, it stops and returns evidence to the commander, who decides the
escalation. An explicit user instruction overrides these rules.

## Requirements

- Git and Python 3.11+.
- Codex with custom-agent support. Astra 6.3 in Codex CLI needs CLI
  0.177.1 or newer - check `codex --version` and update Codex first if older.
- An account with access to `gpt-6.3-astra`, `gpt-6.2-sol`, and
  `gpt-6-luna`. A task only needs the models it actually invokes.

## Install

**Scope first.** If the user has not already chosen, ask before installing:
global (all Codex chats and projects on this machine) or project-local
(only one project, global files untouched). Wait for the answer; never
assume. The steps below are the global variant. For project-local, use the
project-local variant after step 2 instead.

A complete git checkout is required. A ZIP archive without `.git` will not
be accepted by the installer.

### Step 1: skill and agent profiles

Assign the validation, installation, and any follow-up commands to a Luna
worker. The main session coordinates and evaluates the worker's concise evidence.

Windows (PowerShell):

```powershell
git clone https://github.com/m1nuzz/codex-prove.git
Set-Location codex-prove
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/validate.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/install.ps1
```

PowerShell 7 instead:

```powershell
pwsh -NoProfile -File scripts/validate.ps1
pwsh -NoProfile -File scripts/install.ps1
```

macOS / Linux:

```sh
git clone https://github.com/m1nuzz/codex-prove.git
cd codex-prove
bash scripts/validate.sh
bash scripts/install.sh
```

The installer backs up the previous version and does not touch your
`~/.codex/config.toml` or unrelated agents. If validation fails, stop and
show the user the error; do not run install on top of it.

### Step 2: enable automatic delegation (mandatory, agent merges)

The skill and profiles alone will not make Codex delegate in every session.
That takes a global-instructions block, which Codex reads always in every
project. The installer deliberately does **not** write the global file.
Merging it is the installing agent's responsibility, assigned to a Luna
worker. The main session plans the merge and evaluates the worker's concise
evidence; it does not inspect or edit the global file itself:

1. Read the existing `~/.codex/AGENTS.md` **in full** before writing
   anything (on Windows: `%USERPROFILE%\.codex\AGENTS.md`). If it does
   not exist, create it with the contents of
   [GLOBAL_AGENTS.md](GLOBAL_AGENTS.md) and skip to verification.
2. Back the existing file up next to itself (for example `AGENTS.md.bak`).
3. Decide yourself what to remove and what to keep:
   - **Keep** every instruction unrelated to model routing or delegation.
     The user's own rules are not yours to delete.
   - **Remove or replace** only what conflicts with this setup: an older
     `codex-prove-astra-commander` block, previous delegation or
     model-routing rules, Sol-first or Sol-as-default-executor rules,
      explicit-only skill invocation rules, duplicate commander blocks, and
      anything allowing the main session to directly explore, inspect files,
      edit, run commands, or choose zero-agent execution instead of delegating.
      Keep Astra as orchestration-only, Luna as the first executor, and Sol
      only on escalation.
   - If a conflict is ambiguous - it might be a deliberate user rule rather
     than a leftover - ask the user instead of deleting silently.
4. The worker writes and verifies the merged file: kept instructions unchanged,
   conflicting parts removed, and exactly one current block from
   GLOBAL_AGENTS.md between its BEGIN/END markers. Never overwrite the whole
   file with GLOBAL_AGENTS.md and never leave two delegation blocks behind.
5. Report the merge to the user in a few lines: what you removed, what you
   added, and that everything else was kept. Mention the backup path.

### Project-local variant (only when the user chose one project)

Do not run the installer scripts - they install globally. Instead, from a
clone of this fork, a Luna worker copies into the target project:

1. `.agents/skills/codex-prove/` -> `<project>/.agents/skills/codex-prove/`
   and `.agents/skills/sol-control/` -> `<project>/.agents/skills/sol-control/`
2. `.codex/agents/prove-*.toml` -> `<project>/.codex/agents/`
3. Merge the GLOBAL_AGENTS.md block into `<project>/AGENTS.md` with exactly
   the same judgment as step 2 above: read the existing file in full,
   back it up, keep unrelated user instructions, remove only conflicting
   delegation/routing rules, ask on ambiguity, report the merge. Create
   `<project>/AGENTS.md` with the block if it does not exist.
4. Touch nothing global: no `~/.codex/AGENTS.md`, no home skill or agent
   folders.
5. Verify the copied profile models and exactly one
   `codex-prove-astra-commander` block in `<project>/AGENTS.md`, then tell
   the user to restart Codex or open a new session **in that project** and
   select GPT-6.3 Astra, low effort. Delegation then works only in that
   project; other chats are unchanged.

## Verify after installation

1. Open a **new** Codex session. Profiles and instructions are not picked
   up in an old session.
2. Ask the Luna worker to verify the profile models, installed skill metadata,
   and exactly one current `codex-prove-astra-commander` block in
   `~/.codex/AGENTS.md`. Require checked paths and concise results. Without the
   global block there is no automatic delegation.
3. If profile models differ (for example Sol 6.1 or Astra high), the upstream
   version was installed. Assign a Luna worker to reinstall from this fork.

## Final report to the user (mandatory)

When installation and verification are done, the installing agent must end
with a message to the user that says, in plain words:

- Installation is complete, including the global AGENTS.md merge and what
  was removed, added, and kept there.
- **Restart the Codex desktop app (ChatGPT/Codex), or at minimum open a
  brand-new session.** The current session will not pick up the new agent
  profiles, the skill, or the global instructions, so delegation will not
  work in it.
- In the new session, select **GPT-6.3 Astra, low effort** as the main
  model, then just write ordinary requests - delegation is automatic,
  nothing needs to be invoked.

Do not finish the installation without this message. A user who keeps
typing in the old session will conclude the setup does not work.

## Usage

1. In the main Codex session, select **GPT-6.3 Astra, low effort**.
   Medium only when the task needs hard planning.
2. Just write an ordinary request; nothing to invoke:

```text
Add an account settings page where users can change their name and avatar.
Use the existing login API and UI components. Leave payments alone and
run the tests when done.
```

3. Astra delegates every task requiring execution to Luna, including small
   fixes and verification. Sol runs only after Luna fails or hits a blocker
   with evidence. At most two workers in parallel; workers never create
   subagents.
4. Opt out for one task: say "no delegation" or "do it yourself".
   Opt out entirely: remove the `codex-prove-astra-commander` block from
   `~/.codex/AGENTS.md`.

## Update

```sh
cd codex-prove
git pull
```

Then run validation and installation for your OS again. If GLOBAL_AGENTS.md
changed, have a Luna worker re-merge it per step 2, verify its markers, and
open a new Codex session.

## Common mistakes

- **Installed upstream instead of the fork.** Signs: Sol is the default
  executor, replies default to Chinese, nothing happens without an explicit
  `$codex-prove`. Fix: reinstall from `m1nuzz/codex-prove`.
- **Main session is not Astra 6.3.** Then there is no commander: select
  Astra 6.3 / low in the main session before writing the request.
- **Duplicate controller launched.** If the main session is already
  Astra 6.3, `prove-controller` must not be launched separately.
- **Sol runs on every task.** It should not: Luna always runs first, Sol
  only after a Luna failure. Check the profiles from the verification
  section and the global AGENTS.md block.
- **Old session after installation.** Profiles, skill, and global
  instructions only load in a new Codex session.
- **Delegation does not turn on by itself.** Check the
  `codex-prove-astra-commander` block in `~/.codex/AGENTS.md` and
  `allow_implicit_invocation: true` in the skill's openai.yaml, then open
  a new session.

## License and upstream

Apache-2.0, see [LICENSE](LICENSE). Original:
[yehyakin/codex-prove](https://github.com/yehyakin/codex-prove).
Fork changes are listed in [ASTRA_COMMANDER.md](ASTRA_COMMANDER.md).
