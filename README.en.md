[简体中文](README.md) · [English](README.en.md)

> **Fork: Astra 6.3 commander routing** (see [ASTRA_COMMANDER.md](ASTRA_COMMANDER.md)). Upstream v1.2.0 was Sol 6.1-first routing. This page describes this source version. Publication status, tag and CI are recorded in the [GitHub Release](https://github.com/yehyakin/codex-prove/releases/tag/v1.2.0). See the [version notes](docs/release/v1.2.0.md); the [historical preparation record](docs/release/sol61-readiness.md) retains the scope of earlier candidate checks.

Illustrations retain their dated candidate labels, not the current publication status.

<p align="center">
  <a href="https://github.com/yehyakin/codex-prove/releases"><img alt="Release" src="https://img.shields.io/github/v/release/yehyakin/codex-prove?style=flat-square"></a>
  <a href="https://github.com/yehyakin/codex-prove/actions/workflows/posix-validation.yml"><img alt="Linux / macOS CI" src="https://img.shields.io/github/actions/workflow/status/yehyakin/codex-prove/posix-validation.yml?branch=main&amp;label=Linux%20%2F%20macOS&amp;style=flat-square"></a>
  <a href="https://github.com/yehyakin/codex-prove/actions/workflows/windows-validation.yml"><img alt="Windows CI" src="https://img.shields.io/github/actions/workflow/status/yehyakin/codex-prove/windows-validation.yml?branch=main&amp;label=Windows&amp;style=flat-square"></a>
  <a href="LICENSE"><img alt="Apache-2.0 License" src="https://img.shields.io/github/license/yehyakin/codex-prove?style=flat-square"></a>
</p>

# Codex PROVE

**Let Astra 6.3 command. Let Sol and Luna do the work.**

PROVE is a model-routing skill for Codex. **Astra 6.3 is the orchestration-only commander: it plans, delegates every execution task, evaluates concise candidate-bound evidence, and responds. Luna executes by default; Sol runs only on escalation or explicit review.** Keep each cohesive task with one worker; split it only when separate work can make useful progress.

Every task requiring execution goes to a worker, including a one-line edit,
search, command, build, test, or verification. A feature can span several files
without needing a planning agent followed by an implementation agent. Describe
the goal and boundaries; Astra plans the handoff and evaluates the worker's
concise evidence. Say "no delegation" or "do it yourself" to explicitly opt out.

[Cost example](#cost-example) · [Routing](#how-work-is-routed) · [Install](#install) · [Usage](#usage) · [Before delivery](#before-delivery)

## Cost example

**One illustrative budget: 375 → 64.5 credits, or 82.8% less than all-Astra.** This calculation uses published rates and an assumed workload. It is not measured savings.

![Illustrative budget: all-Astra costs 375 credits; Sol 80% plus Luna 20% with extra overhead costs 64.5, or 82.8% less; not measured](docs/assets/readme/livecanvas/cost-budget/cost-budget-en.png)

Using **2026-10-01 Codex Standard** rates, assume **1M uncached input + 0.1M output tokens (including billed reasoning)** in total. Split both input and output **Sol 80% / Luna 20%**. Model costs are 60.75 credits; adding 3.75 credits for coordination gives 64.5. That overhead is **5% of the all-Sol cost**, not 5% of all-Astra. The 80/20 split is not a routing quota.

This example excludes additional Astra consultation, tool fees, human effort, and elapsed time. It does not establish equal quality, a lower subscription price, or more weekly usage. Caching, context, review, and rework change real costs. See the [cost notes](docs/costs.md#english) for sources, formulas, and historical examples, or [view the animation](docs/assets/readme/livecanvas/cost-budget/cost-budget-en.gif).

## How work is routed

Use only the roles needed for the task. A request needing no workspace action
or exploration can be answered from information already supplied.

![Sol 6.1 completes cohesive tasks, Astra advises on hard questions read-only, and Luna handles rule-based batches; not every task needs every model](docs/assets/readme/livecanvas/polish/routing-en.png)

| Role | What it does | Default effort |
| --- | --- | --- |
| GPT-6.3 Astra | Plans, routes, and evaluates concise candidate-bound evidence; no direct project reads, edits, or commands | low |
| GPT-6 Luna | Executes all assigned tasks, including small fixes, exploration, commands, tests, and verification | max |
| GPT-6.2 Sol | Takes over only after a Luna failure or blocker with evidence; read-only review on explicit request | medium / high |

Luna is always the first executor, even when a task looks complex. Astra is
the main-session commander; do not launch a duplicate controller when the main
session is already Astra 6.3.

| Task | Route |
| --- | --- |
| No workspace action or exploration | Astra answers from information already supplied |
| Any execution or project exploration, including a small edit or command | One Luna worker owns the task and checks it |
| Project analysis or review needing file evidence | Luna gathers and reports concise evidence first; Sol review follows only after a Luna failure or explicit request |
| Multiple independent execution scopes | Astra coordinates up to two workers with explicit file ownership |

Less context transfer and fewer unnecessary agents are design goals, not measured savings percentages. A [single-task, three-arm A/B case](docs/research/2026-10-02-three-arm-results.md#english-summary) passed the same 19/19 independent checks in all arms, with no delegation. PROVE's API-equivalent estimate was 13.86% lower and elapsed time 10.20% shorter than ordinary Codex, but 0.61% higher and 9.36% longer than the host-customized da34 arm. **One trial per arm does not establish general savings or mixed-model routing benefits.** The budget above is not this case's measured result. [View the routing animation](docs/assets/readme/livecanvas/polish/routing-en.gif)

## Install

You need Git, Python 3.11+, and Codex with custom-agent support. The defaults use the three models above; a task needs only the models it actually invokes. Check account availability and supported effort settings before installation.

These commands fetch `main`. To pin v1.2.0, first confirm that its [Release](https://github.com/yehyakin/codex-prove/releases/tag/v1.2.0) is published, then run `git checkout v1.2.0` in the clone before validation and installation. A complete Git checkout is required; source archives without Git metadata are not supported direct-install inputs. The old [v1.1.0](https://github.com/yehyakin/codex-prove/releases/tag/v1.1.0) routing and runtime records do not validate this version.

If an AI agent performs installation or update, assign validation, installer
commands, and verification to a Luna worker. The main session coordinates and
evaluates concise evidence.

### macOS / Linux

```sh
git clone https://github.com/m1nuzz/codex-prove.git
cd codex-prove
bash scripts/validate.sh
bash scripts/install.sh
```

### Windows

Windows PowerShell 5.1:

```powershell
git clone https://github.com/m1nuzz/codex-prove.git
Set-Location codex-prove
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/validate.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/install.ps1
```

For PowerShell 7, run these from the repository directory:

```powershell
pwsh -NoProfile -File scripts/validate.ps1
pwsh -NoProfile -File scripts/install.ps1
```

The installer backs up the previous version, leaves your existing `~/.codex/config.toml` alone, and doesn't touch unrelated agents. Open a new Codex session when it's done.

## Usage

Describe what you want as usual; automatic invocation works after setup. You
can also put `$codex-prove` before a task:

```text
$codex-prove Add an account settings page where users can change their name and avatar.
Use the existing login API and UI components. Leave payments alone and run the tests when done.
```

No form to fill out. No agent count to choose. Say what you want and what should stay untouched.

For that settings page, one Luna worker inspects the API, edits the page, and
runs tests. Split off a module only when it can progress independently. Astra
plans the task and evaluates concise evidence; it does not inspect files or run
commands itself.

If you only want to discuss a plan, say so:

```text
$codex-prove Look at this project's login setup and compare ways to improve it. Don't change any code yet.
```

**In this fork PROVE runs automatically** once the skill, agent profiles, and
the GLOBAL_AGENTS.md block in `~/.codex/AGENTS.md` are installed (see
README.md). Every task requiring execution, including a small fix or
verification, goes to Luna first; Sol is used only after a Luna failure or
blocker with evidence. Say "no delegation" or "do it yourself" to opt out for
one task. Replies follow the user's language, defaulting to English.

## Before delivery

**An agent saying “done” is not enough.** Luna reports changed paths,
candidate-bound verification, and requirement coverage. The main session
evaluates that concise evidence and delegates any missing checks or fixes. It
asks you only for new permissions or important unresolved choices; acceptance
does not require a separate controller when the main session is Astra 6.3.

![Before delivery, evaluate candidate-bound worker evidence for verification and requirement coverage; an agent's completion claim alone is not acceptance](docs/assets/readme/livecanvas/polish/evidence-en.png)

[View the acceptance animation](docs/assets/readme/livecanvas/polish/evidence-en.gif)

<details>
<summary>How does parallel work avoid write conflicts?</summary>

Each write scope has one active owner. Before a handoff, stop the old agent and
its mutating processes, have it report the current candidate and preserve
unrelated changes, then let the new owner continue. The main session evaluates
the report instead of inspecting the diff directly. Do not give the same scope
to a new agent while the old one can still write.

![One active owner per write scope; stop old writers, inspect and preserve changes, then activate the new owner](docs/assets/readme/livecanvas/polish/ownership-en.png)

These are workflow rules, not file locks or enforced isolation; they cannot prevent edits by an external editor or process. [View the handoff animation](docs/assets/readme/livecanvas/polish/ownership-en.gif) · [Full scheduling notes](.agents/skills/codex-prove/references/orchestration.md)

</details>

## What's new

This fork keeps the main session focused on planning and concise evidence while
workers handle execution.

- **Luna first.** Luna handles every execution task; Sol is an escalation after a Luna failure or blocker with evidence.
- **Keep cohesive work together.** One Luna worker plans within scope, implements, and checks a task. Parallelize only independent workstreams.
- **Astra coordinates.** The main session plans, delegates, evaluates concise evidence, and responds; it does not inspect files, run commands, or edit.
- **Less setup chatter.** When the launch record identifies the model, work can start without a separate round of agents introducing themselves.
- **Keep moving when it's safe.** Local edits and tests you've already authorized don't stop for approval just because a test fails or a heading is missing. New permissions and important unresolved choices still need your input.
- **Less unnecessary code.** Borrowing from Ponytail, check what the project and standard library already offer before adding dependencies or abstractions.

See the [version notes](docs/release/v1.2.0.md), [release preparation checklist](docs/release/sol61-release-checklist.md) and [latest peer research](docs/research/2026-10-02-competitive-orchestration.md) for changes, evidence and gaps. The [historical preparation record](docs/release/sol61-readiness.md), [v1.1.0 release notes](docs/release/v1.1.0.md), and [historical compatibility matrix](docs/release/runtime-surface-matrix.md) retain their original scope; they do not automatically cover this version.

## A few common questions

**Are more agents always faster?**

No. Independent tasks can run in parallel, but splitting work, passing context, and waiting for results take time too. PROVE only launches agents when they help, within your Codex session's thread limit.

**Where did Terra go?**

Terra is no longer the default execution model. The `prove-complex-worker` role ID stays, now selecting Sol 6.1. Role names do not bind the project to a model. An explicitly requested model is never silently replaced.

**Can I change the models?**

Yes. The profiles are in [`.codex/agents/`](.codex/agents/prove-controller.toml). Sol and Astra default to `high`; Luna uses `max`. Validation checks TOML, model identifier syntax, and effort values without locking models to the defaults. It cannot prove account availability. Check that first, then validate, reinstall, and inspect the actual role mapping in a new session. See the [model configuration notes](.agents/skills/codex-prove/references/runtime-notes.md).

**Does the old Sol Control command still work?**

Yes, `$sol-control` remains an explicit compatibility alias. The project is now called Codex PROVE, so a model upgrade doesn't need another rename. [Rename notes](CODEX_PROVE_V1_IMPLEMENTATION_REPORT.md)

**Installed, but the skill is missing or a model won't launch?**

Start a new session, check that installation succeeded, and make sure the model is available in your Codex. Pulling source alone doesn't update the installed copy, and existing sessions don't reload profiles automatically. If it's still broken, open an [issue](https://github.com/yehyakin/codex-prove/issues/new/choose) with your OS, Codex version, and the error, with private information removed.

## Update or uninstall

Run `git status --short` first and keep any changes you've made. Once the working tree is clean:

```sh
git switch main
git pull --ff-only origin main
```

Run the validation and installation commands for your OS again, then open a new session. The installer prints the backup location. If it finds manually changed local files, it stops instead of overwriting them.

<details>
<summary>Uninstall, or restore the last backup</summary>

macOS / Linux:

```sh
bash scripts/uninstall.sh
# To restore the last backup instead:
bash scripts/uninstall.sh --restore-latest
```

Windows PowerShell 5.1:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/uninstall.ps1
# Restore the last backup:
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/uninstall.ps1 -RestoreLatest
```

PowerShell 7:

```powershell
pwsh -NoProfile -File scripts/uninstall.ps1
# Restore the last backup:
pwsh -NoProfile -File scripts/uninstall.ps1 -RestoreLatest
```

Only files installed by this project are removed. Other skills and agents stay in place.

</details>

## Feedback and contributions

Maintained by [@yehyakin](https://github.com/yehyakin). We support macOS, Linux, and Windows, covering current `main` and the latest release; see [SUPPORT.md](SUPPORT.md) for details. This is a community project, not an official OpenAI product.

Issues, PRs, and honest feedback are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing. To see how it works internally, start with the [skill](.agents/skills/codex-prove/SKILL.md) and [scheduling notes](.agents/skills/codex-prove/references/orchestration.md).

For security issues, follow [SECURITY.md](SECURITY.md) and use [private vulnerability reporting](https://github.com/yehyakin/codex-prove/security/advisories/new). Keep tokens, private configuration, and private project code out of public issues.

## Inspiration and license

This project draws on [Ponytail](https://github.com/DietrichGebert/ponytail) for keeping implementations small, [Superpowers](https://github.com/obra/superpowers) for task splitting and review, and other community orchestration projects. Specific sources and attribution are in the [research notes](docs/research/2026-09-25-peer-orchestration.md) and [NOTICE](NOTICE).

Licensed under [Apache License 2.0](LICENSE).

**致谢 / Thanks**

Thank you to the [LINUX DO forum](https://linux.do/) community for its attention, feedback, and support.
