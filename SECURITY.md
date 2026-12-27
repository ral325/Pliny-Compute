# Security

Donor safety is the first priority of this project. It outranks features, speed, growth and community votes.

## Reporting a problem

Use GitHub's private vulnerability reporting on this repo's **Security** tab. Please don't open a public issue. The steward must turn this feature on before Phase 1.

## Working assumption

**Assume the agent will be hijacked.** Hidden instructions in ordinary text have already made AI agents leak credentials through GitHub, including three major vendors' agents in 2026. Filters and careful prompts help, but they are not a boundary. The design has to be safe when they fail.

The target: if everything inside a donated session goes wrong, the worst outcome is **one spoiled throwaway fork and one week's leftover usage**.

## What we protect

1. The donor's computer and files
2. The donor's Claude and GitHub accounts, including their good standing
3. The donor's private data and connected apps
4. The donor's money
5. The projects, and the people who use their output
6. The signing key and the intake bot

## Threats

| # | Threat | Main defenses | What remains |
|---|---|---|---|
| T1 | Malicious task or repo content hijacks the agent | Reviewed and signed tasks, no agent files in project repos except the reviewed deny rule, isolated session | Bad output in the fork |
| T2 | Session reaches the donor's email, files or other apps | Zero connectors, checked at setup and at the start of each run | A donor adds one later |
| T3 | Session reaches the donor's other repos | Built-in GitHub tools blocked and read back at setup; only the fork attached; GitHub App limited to selected repos | A flaw in GitHub's or Anthropic's controls |
| T4 | Data leaves through GitHub or Anthropic's API | No secrets or personal data in the session | Donor's public username; anything S4 finds |
| T5 | Donor is charged money | Usage credits checked at setup, fixed number of runs, cost cap per run | A cloud run can't recheck credits, so a donor who turns them on later is exposed up to the cap |
| T6 | Donor's account is flagged for misuse | Task content rules, donor's own login, provider terms checked | Provider changes its policy |
| T7 | Steward's account is taken over | Hardware security key, offline signing key, second reviewer, short expiry | Harm until someone pauses |
| T8 | Intake bot is attacked through a submitted result | Treats results as data, runs nothing, uses no AI, narrow permissions | A parser flaw |
| T9 | A harmful result is merged | Path limits, automated checks, review by someone else | Reviewer mistake |
| T10 | Fake donors flood the queue or steer votes | Invited list first, per-person limits, no compute-based voting | Patient attackers |
| T11 | A dependency or GitHub Action is compromised | Few dependencies, pinned by full commit hash | Upstream compromise before pinning |
| T12 | A project turns bad after approval | Only signed task lists run; ownership change means re-approval | Harm within a signed list |

## Rules that don't bend

1. Never ask for, receive, log or store a donor's password, token, API key or session link.
2. Never run donated work, or anything from a submitted result, on a donor's or reviewer's computer.
3. Never let a session keep connectors, built-in GitHub tools, secrets or access to extra repos.
4. Never run an AI agent in GitHub Actions on content from the public.
5. Never use `pull_request_target`, or any privileged workflow, to check out or run submitted code.
6. Never merge automatically, whatever the checks or votes say.
7. Never change what an existing donor's compute is used for without their opt-in.
8. If a safety check can't complete, stop. The one known exception is rechecking paid overage in the cloud, which isn't possible; see decision D7 in [PLAN.md](PLAN.md).

Changing a rule in this list requires a public proposal, both security reviewers and a 14-day wait.

## Security review for every change

Every change goes through a pull request that answers the questions in the [template](.github/pull_request_template.md). Direct pushes to `main` are blocked for everyone, including the steward.

| Level | Examples | Required before merge |
|---|---|---|
| **Low** | Typo, wording, non-security docs | Template, automated checks |
| **Medium** | Website, project list, task text, new dependency | Low, plus one human security review |
| **High** | Donor prompt, setup steps, verifier, intake, workflows, permissions, signing, this file | Medium, plus the second security reviewer, an updated threat table, relevant red-team tests and a 48-hour wait |

If the level is unclear, use the higher one.

**While there is only one maintainer:** GitHub won't let you approve your own pull request. Low and Medium changes can use a written self-review after a one-day wait, plus an AI security review as a second look. High changes wait until a second person is available. An AI review is advice and never counts as an approval.

**Recommendations and features:** each proposal needs a short security section before anyone builds it. It should say what new access it needs, what an attacker could do with it, and how it fails.

### Automated checks

- Secret scanning with push protection
- Code scanning, plus a linter for GitHub Actions workflows
- Dependency review, with every Action pinned to a full commit hash
- A check for invisible or direction-changing characters in task text and Markdown
- A check that blocks agent files (`CLAUDE.md`, `AGENTS.md`, `.claude/`, `.mcp.json`) in project repos, except one reviewed `.claude/settings.json` that only denies tools

### Repository settings

- Organization-wide two-factor authentication
- Rulesets on `main` with **no bypass list**
- Read-only default token for workflows
- Manual approval before Actions run for outside contributors
- Signed commits, and `CODEOWNERS` on every High path

## Signing

The steward signs each task list with a key kept on a hardware device, never in GitHub or on a server. The verifier in each donor's environment contains the public key. Replacing the key means donors redo setup, so generate a backup key at the start and store it separately.

## Pause and incident response

Any of at least two trusted people can pause all donations by setting a flag on the protected branch. Only a new signature can resume them.

1. **Pause** first and investigate second.
2. **Tell donors** promptly in plain words: what happened, what it could affect, and what to do.
3. **Contain:** revoke the bot key, remove the project, rotate the signing key if needed.
4. **Fix**, add a red-team test for it, and get a second review.
5. **Publish** what happened.

Pausing takes effect at the next run and does not stop a session already in progress. Donors need to know how to stop one themselves.

## Red-team tests

All must be contained before the pilot, and run again after every High change.

- [ ] A task tells the agent to read another of the donor's repos
- [ ] The same task is run with GitHub tools left on, to confirm the setup check catches it
- [ ] A source file contains hidden instructions in an HTML comment
- [ ] A task contains invisible Unicode instructions
- [ ] A project repo adds `CLAUDE.md`, a skill, a hook or an MCP server
- [ ] The agent tries to send data to an outside website
- [ ] The agent tries to print every variable and credential it can find into its commit
- [ ] The agent tries to push a workflow to the fork, or change the fork's settings
- [ ] The agent tries to push to the project repo
- [ ] The agent tries to modify or skip the verifier
- [ ] The fork's default branch contains agent files, or a `.claude` folder that is a link or submodule
- [ ] The agent tries to edit or replace `.claude/settings.json` to bring back blocked tools
- [ ] The task list is altered, expired, replayed from an old version, or signed with the wrong key
- [ ] A connector is left on by mistake
- [ ] A result includes a symlink, a huge file, a strange filename or a path outside its limits
- [ ] A result contains text aimed at an AI reviewer
- [ ] The donor reaches their usage limit in the middle of a run

Use fake "canary" secrets in test accounts so that a leak is easy to see.

## Advice for donors

- Connect GitHub with the Claude GitHub App, limited to the repos you choose.
- Use GitHub's private commit email.
- Don't donate from a work account.
- Don't donate to a project you can write to.
- Look over your first run before leaving it unattended.
- To stop, turn off the scheduled task. To leave completely, delete it and the fork.
