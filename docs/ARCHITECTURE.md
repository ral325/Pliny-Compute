# Architecture

Status: proposed. Letters in **[brackets]** refer to tests in [PLAN.md](../PLAN.md#phase-0-prove-the-assumptions). Nothing here has been tested yet.

## Overview

```mermaid
flowchart TD
    S[Steward approves] --> M[Project repo: main branch<br>tasks, sources, lock file]
    M -->|every run starts here| R
    subgraph D[Friend's own Claude account]
      T[Weekly scheduled task] --> R[Temporary cloud session]
    end
    R -->|one new branch| P[Pull request]
    P --> H[Steward reads it]
    H -->|merge| M
```

## Parts

| Part | Job | Holds secrets? |
|---|---|---|
| **This repo** | Plans, rules, setup guide | No |
| **Project repo** | The tasks, sources and finished work. Friends are collaborators | No |
| **Friend's scheduled task** | Runs weekly in their own Claude account | It uses their login inside Anthropic's system. We never see it |

This repo is never attached to a friend's session, so its `CLAUDE.md` is never loaded there.

## A run, step by step

1. **Start.** A new temporary machine starts with a fresh copy of the project repo's `main` branch. Its lock file (`.claude/settings.json`) removes connected apps, GitHub tools and web tools. **[A]**
2. **Check.** The run confirms that one repo is attached, none of the blocked tools are visible, an outside website can't be reached, and today is before the date in the `OPEN_UNTIL` file. If anything is off, it stops and says why.
3. **Claim.** It takes the first task that has no branch yet, and immediately pushes a branch named `claude/<task-id>` holding one small claim note of its own. If another run got there first, the push is refused and it tries the next task. **[H]** If a claim leads to nothing within a week, the steward deletes the branch and the task is free again.
4. **Work.** It does that one task, using only files from `main`. It doesn't read issues, comments or other people's branches.
5. **Hand in.** It pushes the result and opens a pull request. The same change deletes the task file and the claim note, so merging closes the task. **[D]**
6. **Review.** The steward reads it and merges, or closes it and deletes the branch, which reopens the task.

The check in step 2 is carried out by the AI, so it catches setup mistakes, not attacks. The protection against attacks is what the session can't reach.

## What a friend does, once

The target is under five minutes. **Draft only. Don't follow these steps yet.**

1. Accept the GitHub invitation to the project repo.
2. Open Claude Code on the web and connect GitHub. Don't give it access to your own repos.
3. Create a cloud environment named "Pliny" with network access set to **None**.
4. Create a scheduled task: paste the prompt, choose the project repo and the Pliny environment, remove every connector, and pick a weekly time a few hours before your usage resets.
5. Check that usage credits are off.
6. Press **Run now** and look over the first run.

The steward does this with each friend on a call. That catches mistakes, and it means nobody has to trust a link.

## Settings that matter

| Setting | Value | Why |
|---|---|---|
| Where it runs | Anthropic's cloud | A friend's computer is never exposed |
| Repository | The project repo, only that one | With no repo chosen, Claude may create an ordinary chat task that ignores the lock file. With two repos, the lock file is ignored |
| Claude project | None | A task created inside a Claude project ignores the lock file |
| Network | **None** **[D]** | GitHub access uses a separate path and should still work |
| Connected apps | Zero | They're all included by default, so they must be removed by hand. The lock file is a backup |
| GitHub connection | The Claude GitHub App, not `/web-setup` **[E]** | `/web-setup` shares a token that may cover every repo the friend can use |
| Usage credits | Off **[G]** | With credits on, runs can continue at the friend's expense |
| Session link in commits | Off, in the lock file | Claude otherwise adds a link to the session to each commit |

**Friends whose Claude account can already reach their own repos sit out until tests C and E pass.** Otherwise a hijacked run that undoes the lock might be able to read or change them.

## Choices that need explaining

### One shared repo, not a copy for each friend

An earlier draft gave each friend their own copy (a fork) and said nobody should donate to a repo they can write to. That had a hole. A hijacked run could change the main branch of the friend's own copy, and every later run would start from the changed version with its protections off.

A shared repo closes this with one rule the steward sets once: only he can approve changes to `main`. GitHub applies that rule to the friend's account, and a collaborator can't switch it off. **[B]**

It also removes a setup step for every friend, the bot that copied results, and the key the bot needed.

**What it costs:** a hijacked run could tamper with other unmerged branches, or comment and close pull requests as that friend. It's visible and can be undone, and nothing reaches `main` unread.

**The steward's own account is the exception**, because it can approve changes. So the steward doesn't donate through this system, and he doesn't use Claude to review results in the project repo. A hidden instruction in a result could otherwise use his account to approve itself.

### No signed task lists

Signing would protect friends if someone took over the steward's GitHub account. It would also need a checking script in every friend's setup, a signature every few weeks, and a repeat of setup whenever the key changed.

For a handful of friends we rely on strong sign-in for the steward's account and on sessions that hold nothing worth taking. **The remaining risk is real:** someone with the steward's account could change every friend's tasks at once. Signing comes back before anyone beyond friends joins.

Tasks and their source files sit together on `main`. A run reads both from the same approved version, so nobody can swap a source file after the task was approved.

### Timing instead of measuring what's left

A cloud run has no documented way to see how much weekly usage remains. Running a few hours before the reset gets most of the benefit. It isn't exact:

- A friend who is nearly out of usage could lose some of their last few hours.
- A run that crosses the reset may use a little of the next week.
- The run can be asked to keep its work small, but **nothing enforces a limit** except the plan's own limit with credits off.

## Task format

One file per task, in `tasks/`:

```yaml
id: glossary-014
title: Define "patronage dividend" in plain language
goal: Write a definition of 60 to 120 words for a general reader.
inputs: [sources/glossary/patronage.md]
output: content/glossary/patronage-dividend.md
done_when:
  - Every factual claim cites a file in inputs
  - Front matter matches content/glossary/_template.md
```

A task is an instruction to an AI running in a friend's account, so it gets the same care as code. Friends can propose tasks with a pull request.

## Stopping everything

- **`OPEN_UNTIL`** holds one date, at most 30 days ahead. Runs stop after it, or if the file is missing. If the steward disappears, donations stop on their own.
- **To pause,** the steward sets it to a past date. This takes effect at each friend's next run.
- **Hard stop:** archive the project repo. GitHub then refuses every change, even from a run already going.
- **Each friend** can turn off their own task, and can open a run in progress and stop it.

## Options considered

| Option | Why not |
|---|---|
| Friends start each run by hand | Safest, but too much effort to last |
| A copy of the repo for each friend, plus a bot | More setup, a key to protect, and the hole described above |
| Scheduled task in the Claude desktop app | Sees exact usage, but puts the friend's computer at risk |
| A program on the friend's computer | More setup and more risk |
| A central server using friends' logins | Prohibited by Anthropic's terms |
| Friends chip in money for one shared account or API key | Simple, with no risk to friends' accounts, but wastes the usage they already pay for. **The fallback if Phase 0 fails** |

## Known weak points

- **Cloud scheduled tasks are a research preview.** They may change or disappear.
- **A run that shows no error may still have failed.** The history shows how a session ended, not whether the work got done. The steward should notice when a friend's pull request doesn't arrive.
- **"No network" isn't airtight.** GitHub and Anthropic's API stay reachable.
- **Blocking GitHub tools doesn't block GitHub.** A run can still use GitHub's API as the friend, within the project repo. That's how it opens pull requests.
- **A merged file is read by everyone's next run.** Hidden instructions that get past review would spread. Review is the only thing in the way.

## Sources

Anthropic, read 2026-12-27:

- [Scheduled tasks](https://code.claude.com/docs/en/routines): creation steps, connectors on by default, starting branch, branch rules, usage credits, run status
- [Cloud environments](https://code.claude.com/docs/en/cloud-environments): network levels, GitHub access, what a session loads, session links
- [Settings in cloud sessions](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions): when the lock file is ignored
- [Permissions](https://code.claude.com/docs/en/permissions): the rule that blocks every connector-style tool
- [GitHub connection options](https://code.claude.com/docs/en/claude-code-on-the-web#github-authentication-options)

GitHub, read 2026-12-27:

- [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets): which plans enforce them, code owner approval, bypass for pull requests only
- [Limiting pull requests](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/disabling-pull-requests) and [issues](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/disabling-issues) to collaborators
- [Collaborator permissions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository)
