# Source review: Antipode and Token Commons

> **Kept as a record.** It was written when the project was aimed at the public. Correction: Antipode blocks two groups of tools, not one. Besides the built-in GitHub tools, its [`preflight.py`](https://github.com/eliorpom-cmd/antipode/blob/main/plugins/antipode/scripts/preflight.py) blocks the ones named `mcp__claude-code-remote__*`. In a Claude cloud session we checked, that group could add repos and create scheduled tasks.

Read on 2026-12-27. Antipode at commit `fdd9082`, Token Commons at `4ed9078`. We read the documentation, donor instructions and key scripts, not every line. Nothing was installed or run.

## Summary

- **Neither has a community to join.** Antipode has had three donors. Token Commons' published results all come from its author.
- **Both are worth learning from.** They made opposite choices on the hardest question: where donated work should run.
- **Recommendation:** build something small, borrow their patterns, and talk to both maintainers. Don't fork either one yet.

## Who uses them

**Antipode**, from its own `stats.json`, about a month after launch:

| Measure | Value |
|---|---|
| Requests posted | 29 |
| Results delivered / merged | 13 / 12 |
| Donors | 3 |
| Share of donated tokens from the top donor | 88% |
| Share of donated tokens that went to the creator's projects | 75% |

**Token Commons:** all six result folders, the only lease and the only listed member belong to the author. The README says it is still being tested.

**What this means:** nobody has shown yet that people will keep donating. We should test that before building.

## The main design choice: cloud or local

A cloud session can't see the donor's weekly usage, or whether paid overage is on. A local session can. Each project gave up something.

| | Antipode | Token Commons |
|---|---|---|
| Runs in | Anthropic's cloud | The donor's desktop app |
| Donor's computer exposed | No | Yes, limited by instructions and the app's permission mode |
| Knows how much usage is left | Only at the start, from a local script | Yes, before and after each step |
| Can check paid overage | Not found in what we read | Yes, refuses to run if it's on |
| Hands-off | No, donor starts each one | Yes |
| Needs the computer on | At the start | Throughout |

**Our choice:** donor safety is first, so stay in the cloud and accept less exact timing. The cost is that a cloud run can't confirm paid overage is off. The current plan asks friends to keep usage credits off.

## What to borrow from Antipode

1. **Block the built-in GitHub tools, not only connectors.** Before version 0.4.0, a hidden instruction could have used those tools to read a donor's other repositories, including private ones the Claude GitHub App could reach. The maintainer reports no sign that it was used. Our first draft missed this.
2. **Create the task from Claude Code, then read it back.** It sets `clear_mcp_connections` and `disallowed_tools`, checks that both were saved, and cancels if not. Its notes say auto mode refuses to create the task.
3. **Cap each run by cost.** The session counts its own tokens and stops at 90% of a set amount. This works without seeing weekly usage.
4. **Check the fork's default branch for agent files.** Outside reports found gaps involving linked `.claude` folders and settings on the fork's default branch. Both were fixed.
5. **Report through the last commit message.** The session needs no other way to talk to the project.
6. **Give the bot no access to projects.** It writes only to its own copies.

## What to borrow from Token Commons

1. **A plain-language proposal before anything is set up.** It lists the risks and requires a clear yes.
2. **Instructions fixed at joining.** Nothing fetched later can change them.
3. **A watched first run.**
4. **A pacing rule** that stops at 85% of the five-hour window and 90% of the week, and holds back what the donor might still use.
5. **Hostile-input tests** for its result checker, such as broken files, links and paths outside the folder.
6. **Never run submitted code** in the checks.
7. **A second result from a different contributor** before a task counts as confirmed.
8. **No ranking of contributors.**

## What to do differently

- Keep the donor flow much shorter. Antipode's donation instructions have eleven steps.
- Don't rely on instructions alone to keep an agent inside a folder. Token Commons says openly that some limits aren't enforced.
- Get outside human review. Antipode says it hasn't had a human third-party audit yet.
- Settle the terms question early. Token Commons lists it as open and plans to ask the providers. Antipode argues that its use is allowed, but says Anthropic hasn't endorsed it.

## Limits of this review

- We didn't test any security claim.
- We didn't read the open issues or the full advisories.
- Usage numbers are the projects' own.

## Sources

- Antipode: `SECURITY.md`, `CHANGELOG.md`, `AGENTS.md`, `stats.json`, the `give` skill, donor prompt, setup and review notes, `preflight.py` (part), workflows (part)
- Token Commons: `DESIGN.md`, `README.md`, `site/join.txt`, `site/run.txt`, `client/pace.py` (part), `tests/test_hostile.py` (part), results, members and leases
