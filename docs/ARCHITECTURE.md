# Architecture

Status: proposed. Items marked **[test]** depend on a Phase 0 test in [PLAN.md](../PLAN.md).

## Overview

```mermaid
flowchart TD
    S[Steward reviews and signs task list] --> P[Project repo, protected]
    P -->|read only| R
    subgraph D[Donor's own Claude account]
      T[Weekly scheduled task] --> R[Temporary cloud session]
    end
    R -->|push one branch| F[Donor's fork]
    F -->|read as data| I[Intake checks]
    I -->|bot opens pull request| H[Human review]
    H -->|merge| P
```

## Parts

| Part | Job | Holds secrets? |
|---|---|---|
| **Hub repo** (this one) | Project list, rules, verifier, intake code, website | No |
| **Project repos** | The actual work, plus a signed task list | No |
| **Donor's scheduled task** | Runs one task near the weekly reset | Uses the donor's own login, inside Anthropic's system |
| **Donor's fork** | Receives the result | No |
| **Intake bot** | Checks results and opens pull requests | One narrow GitHub App key |

The hub is never attached to a donor's session, so its `CLAUDE.md` is never loaded there.

## A donated run, step by step

1. **Start.** The donor's schedule fires. A new virtual machine starts with only the donor's fork attached. The run fetches the latest signed task list from the public project. **[test F3]**
2. **Verify.** The saved prompt first runs a small verifier. The donor's cloud environment installed it from a setup script, so it does not come from the project. It checks the task list's signature, expiry date and pause flag. Any failure ends the run. **[test S9]**
3. **Choose.** The task is picked by a fixed formula from the donor's name, the week and the open tasks. No claim server is needed. Two donors may sometimes do the same task, which is acceptable at this size and useful for comparing results.
4. **Work.** The agent does that one task within its listed paths and size limits.
5. **Push.** It pushes one branch, `claude/pliny-<task-id>`, to the donor's fork, and stops.
6. **Intake.** A scheduled job reads the branches of donors on the approved list. It never runs anything from them. It rejects results that touch paths outside the task, exceed size limits, contain secrets, or add agent settings, workflows, hooks, symlinks or binary files.
7. **Pull request.** The bot copies the change to its own branch and opens a pull request that names the donor and task. Antipode found that GitHub refused pull requests made directly from some donors' forks, so copying is the safer default.
8. **Review.** Someone other than the donor reviews and merges it.

## Donor environment

| Setting | Value | Why |
|---|---|---|
| Location | Anthropic-hosted cloud session | The donor's computer is never exposed |
| Network | **None** **[test S1]** | GitHub access uses a separate proxy and should still work |
| Connectors | **Zero** | All connected apps are included by default, so setup must remove them and check |
| Built-in GitHub tools | Blocked **[test S2]** | Antipode found they could reach a donor's other repos. The session needs only `git` |
| Repositories | The fork, nothing else | Limits what `git` can reach. The repo's own blocking rule works only with one repo attached |
| GitHub connection | Claude GitHub App limited to selected repos, not `/web-setup` **[test S8]** | `/web-setup` sends a token that may cover every repo the donor can use |
| Secrets and variables | None | Nothing to steal |
| Usage credits | Off, checked at setup | With credits on, runs can continue at the donor's expense. A cloud run can't check this itself |
| Cost cap | Set for every run | The session counts its own tokens and stops early |
| Actions on the fork | Off | Prevents pushed workflows from running |

**Nobody donates to a repo they can write to.** The GitHub proxy does not limit which branches a push can update, so a maintainer's session could change the real project. This applies to the steward most of all.

## Donating only what is left over

Claude Code gives a local status line script the percentage of weekly usage consumed and the reset time. The documentation does not describe a way for a cloud scheduled task to read them. The weekly reset is at a fixed time for each account, so timing alone gets most of the benefit.

**Start with timing:**

- The donor enters their weekly reset time, shown in their usage settings.
- Runs start in the last few hours before it, at a time the donor is unlikely to be working.
- The donor picks a fixed number of runs. Default: one.

This is close to "leftover only" but not exact. A donor who is nearly out of usage could lose their last few hours, and a run also counts against the current five-hour window. Setup must say so plainly.

**The trade-off:** Token Commons gets exact numbers by running in the donor's desktop app, which puts the donor's computer back in play. We put safety first and accept less exact timing.

**Possible later:** a small local reader that only decides whether to start a cloud run. It adds setup steps and puts our code on the donor's machine, so it needs a strong reason.

## Task format

```yaml
id: glossary-014
title: Define "patronage dividend" in plain language
goal: Write a definition of 60 to 120 words for a general reader.
inputs: [sources/glossary/patronage.md]
allowed_paths: [content/glossary/patronage-dividend.md]
max_files: 1
max_added_lines: 40
done_when:
  - Every factual claim cites a file in inputs
  - Front matter matches content/glossary/_template.md
replicas: 1
risk: text
```

Task text is an instruction to an agent running in someone else's account, so it gets the same review as code. A task list expires after 30 days. If the steward disappears, donations stop on their own.

## Options considered

| Option | Setup | Donor risk | Verdict |
|---|---|---|---|
| **A. Donor's cloud scheduled task** | Low | Lowest | **Recommended** |
| B. Plugin that starts cloud sessions | Medium | Low, but adds local code | Fallback if A can't be set up safely; Antipode works this way |
| B2. Scheduled task in the donor's desktop app | Medium | Medium; relies on app permissions and instructions | Rejected for now; best usage data; Token Commons works this way |
| C. Sandboxed worker on the donor's computer | High | Medium; a container escape reaches a real machine | Rejected for now; AgentFund works this way |
| D. Agent runs directly on the donor's computer | Low | High | Never |
| E. Central server using donors' logins | Lowest | High, and prohibited by Anthropic's terms | Never |
| F. Donors give an API key or money to a central runner | Low | Medium; keys must be stored | Possible later for people without a plan |

## Known weak points

- **Cloud scheduled tasks are a research preview.** Behavior and limits may change. Keep the design portable to option B.
- **Blocking tools without Claude Code is unproven.** A deny rule in the fork may do it, which would allow browser-only setup. See the [setup research](research/2026-12-27-setup-friction.md) and tests F1 and F2.
- **Agent files load early.** A `CLAUDE.md` in an attached repo may be read before the verifier runs. Project repos therefore ban agent files, except one reviewed settings file that only denies tools, setup checks the fork's default branch for them (including linked folders), and everything else assumes the agent could be hijacked.
- **"No network" is not airtight.** GitHub and Anthropic's API remain reachable. The defense is that the session holds nothing worth taking.
- **The donor's settings are theirs.** We cannot enforce them. The run should check what it can and stop if something looks wrong.

## Sources

Anthropic documentation, read 2026-12-27:

- [Scheduled tasks](https://code.claude.com/docs/en/web-scheduled-tasks.md)
- [Cloud environments](https://code.claude.com/docs/en/cloud-environments.md)
- [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md)
- [Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance.md)
- [Status line](https://code.claude.com/docs/en/statusline)
