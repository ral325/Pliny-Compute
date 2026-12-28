# What the documentation and two similar projects tell us before Phase 0

Research on 2026-12-28. **Nothing here has been tested.** It changes no rule or setting. Proposed changes are at the end.

## Short answer

1. **Expect test C to fail.** Claude Code reloads its settings when the file changes, so a run that edits the lock file could switch it off partway through. Plan the second lock now.
2. **The lock also disappears if a second repo is added during a run.** Blocking the tools that add repos matters more than we wrote.
3. **No GitHub setting tells a person's approval from their Claude's.** The cheapest real fix is one reviewer who doesn't donate.
4. **Test D looks good.** GitHub should work with the network set to None, but only through some commands.
5. **Runs can stall or fail without anyone noticing.** Both projects hit this.

## What the documentation says about each test

| Test | Documentation says | Expect |
|---|---|---|
| **A** Lock file removes tools | A `mcp__*` deny rule is documented and covers connectors. The repo's deny rules load in a cloud run only with exactly one repo and outside a Claude project [1][2][3] | Likely pass. It isn't stated for the built-in GitHub tools in a *scheduled* run |
| **B** Run weakens the next | Anthropic's proxy does **not** limit which branch a run pushes to. It says to use GitHub rules, and a rule your account can bypass won't stop a run [1][4] | The ruleset and its empty bypass list are the whole defense |
| **C** Run undoes the lock | Permission edits apply to a running session [2]. In auto mode, an AI classifier decides whether a run may write to `.claude` [5] | **Likely fail**, or pass only by the classifier's judgment |
| **D** Network set to None | GitHub uses a separate path that works at every level. `gh pr` commands are refused; `gh api` works [1] | Likely pass, if the prompt says to use `gh api` |
| **E** Reaching other repos | GitHub's API is limited to repos attached to the run. With the Claude GitHub App, a session can be given any public repo, plus private repos where the app is installed [1][6] | Depends on blocking the tools that attach repos |
| **F** Personal information | Skills turned on in claude.ai load automatically [1]. The setting that stops this is ignored in a repo's file, and its description mentions only terminal sessions [2][7] | Friends may have to turn skills off themselves |
| **G** Usage limit | With credits off, new runs are refused until the reset [4] | The page doesn't cover a run already going when the limit or reset arrives |
| **H** Two runs, one task | Not covered | Test it |

**A second lock for test C.** A cloud environment can run a setup script before Claude starts [1]. It could write the same deny rules to the user-level settings file, and deny rules from both files add up [3]. The catch: the documentation doesn't confirm this file is read in a scheduled run, a hijacked run might edit it too, and it adds a paste to setup. The stronger option is blocking tools in the task itself, as Antipode does. The web form's documentation shows no field for that.

### Other things we didn't know

- **Runs can hang.** After three blocked actions in a row, or 20 in total, auto mode goes back to asking permission [5]. Nobody is there to answer. The setting that refuses instead of asking works only at user or managed level, not from the repo [7].
- **"Succeeded" means the session ended normally,** not that the work was done [4].
- **A task turns itself off** if GitHub stays disconnected for 72 hours. It can also turn off if its model needs usage credits [4].
- **None isn't sealed.** Anthropic's API stays reachable. Since mid-December, most calls using another organization's key are blocked at None. A friend's account setting, "Allow API keys and sign-ins from any organization," would remove that protection [1].
- **Auto mode's default rules block merging a pull request that no human approved** [5]. That helps, but it's an AI's judgment, not a boundary.
- **Runs can't delete branches with `git`** [1]. That shrinks the "tampering with other branches" risk. Overwriting a branch may still be possible.
- **Start a few minutes past the hour.** Runs set for exactly on the hour can start late [4].

## The approval gap

A run acts as the friend, so it may be able to approve someone else's pull request. GitHub attributes an app's actions to the user [8]. Comments made this way carry an app badge. **Reviews apparently don't,** according to another project's reading of the documentation [9], so a fake approval may look real.

| Option | Closes the gap? | Cost |
|---|---|---|
| **One reviewer who doesn't donate,** set as the only required code owner | **Yes,** if they never connect Claude to GitHub | Every result waits for that person |
| Separate GitHub account for each friend's Claude | Yes, if that account can't approve | Another account and more setup for everyone |
| Two approvals for each result | Partly. It takes two hijacked runs | Double the review time, and at least three people |
| Several code owners who also donate | Barely | Little |
| Required review by a team | No. It isn't available on personal repos [10], and a team member's run still counts | An organization |

These outcomes are our reasoning from the rules, not test results.

**Recommendation:** keep accepting the risk through Phase 0, and record in test B whether a run can approve. If it can, ask whether one friend would rather review than donate.

## Lessons from Antipode

Its security page, changelog and code changes describe two rounds of fixes. The maintainer reports no sign that either problem was used [11].

| What went wrong | What it means for us |
|---|---|
| Runs kept the built-in GitHub tools, which could reach a donor's private repos (fixed in 0.4.0) | Already in our plan (test A) |
| `.claude` could be a **link** or a submodule, hiding its real contents from reviewers (0.5.3) | **New.** Reject any result containing a link or submodule, and add a hostile test |
| Its check compared only changes, so it missed files the reviewed branch had deleted (0.5.3) | Less relevant, because our runs start from a protected `main` |
| Config that can start programs can call any other file (0.5.4) | Keep hooks and `.mcp.json` out of the project repo entirely |
| Setup problems surfaced only after a task was claimed, locking it for 45 minutes (0.5.7) | Our run already checks before claiming. Keep that order |

It also **reads the task back after creating it** and stops if a connector is still attached. We should do the same on the setup call.

**Donors:** its own statistics show three people have delivered work, and one of them did 11 of the 13 results. No donation is recorded between November 29 and December 7.

## Lessons from Tokens for Good

This is the closest match to our design: a cloud schedule in each donor's account. Its history shows what broke [12].

| What went wrong | What it means for us |
|---|---|
| Runs fetched their instructions from a website, which set off prompt-injection warnings. Instructions are now fixed in the prompt | Keep the rules in the pasted prompt. Have it say plainly that the job is one file in `tasks/` |
| Fixed prompts go stale, and each donor has to replace theirs | **New.** Keep the prompt short and numbered, and have runs stop if theirs is out of date |
| Permission questions stalled unattended runs | Matches the hang described above |
| Report text pasted into a command broke on apostrophes, and could have run as a command | **New.** Write pull request text to a file and send the file |
| Organizations with no evidence kept returning to the queue until "nothing found" became a valid result | **New.** Let a run hand in "the sources don't support this" |
| Wrong numbers cited to real sources were called the most common remaining error in April | Ask for the exact quote beside each claim. It also makes review faster |
| A format mismatch gave every real report a score of zero, unnoticed | Follow the first real result all the way to merge |
| Runs that went quiet too long were cut off; its prompt allows one job per run and stops after two failures | Copy both limits |

**Donors:** its site claims 27 contributors and 1,336 nonprofits researched. We couldn't find out why anyone stopped. The one detailed account we found is positive and reports no failures, but its author is a friend of the maintainer [13]. He doubted he had really done anything himself, which suggests **showing friends what their run produced.** Early users were also confused about whether their computer had to stay on, and one was alarmed when the agent opened a browser.

## Proposed changes

Not made here. Those to `SECURITY.md`, the prompt or setup need a High review.

1. **Test A:** also try adding a repo mid-run, and record whether the lock survives.
2. **Test B:** record whether a run can approve, and what that approval looks like on GitHub.
3. **Test C:** test the second lock at the same time, since we expect to need it.
4. **Test D:** use `gh api`, not `gh pr`.
5. **Test G:** include a run that hits repeated blocks, and see whether it hangs.
6. **Hostile tests:** add a linked `.claude` folder, a submodule, and text with apostrophes and command characters.
7. **Review rule:** reject links and submodules.
8. **Setup call:** reopen the saved task to confirm it has no connectors, and check the API-key setting is off.
9. **Task format:** exact quotes beside claims, and "not supported by the sources" as a valid result.
10. **Prompt:** a version number, one task per run, and stop after two failures.

## What we couldn't check

- **Antipode's full advisories and both projects' issues.** GitHub's pages weren't available to us. The lessons come from their code, commit messages and security pages, so donor complaints filed as issues are missing.
- **Parts of two long Anthropic pages** (permission modes and the settings reference), which we read only in part.
- **GitHub's rules page** was a stored copy from October 30.
- The scheduled tasks feature is a research preview and may change.

## Sources

1. Anthropic, [Cloud environments](https://code.claude.com/docs/en/cloud-environments.md)
2. Anthropic, [Settings](https://code.claude.com/docs/en/settings.md)
3. Anthropic, [Permissions](https://code.claude.com/docs/en/permissions.md)
4. Anthropic, [Scheduled tasks](https://code.claude.com/docs/en/web-scheduled-tasks.md)
5. Anthropic, [Permission modes](https://code.claude.com/docs/en/permission-modes.md)
6. Anthropic, [Claude Code in the cloud](https://code.claude.com/docs/en/claude-code-on-the-web.md)
7. Anthropic, [Settings reference](https://code.claude.com/docs/en/settings-reference.md)
8. GitHub, [Apps acting for a user](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user)
9. Good Ground Collective, [note on review badges](https://github.com/Good-Ground-Collective/dash/pull/652). A search excerpt from another project, not GitHub itself
10. GitHub, [Rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
11. [Antipode](https://github.com/eliorpom-cmd/antipode) at `5795eb2`: `SECURITY.md`, `CHANGELOG.md`, `stats.json` and its history, `preflight.py`, the `give` skill, commits `4bcd2f4`, `8cf8d3c`, `7433eaf`
12. [Tokens for Good](https://github.com/Tokens-for-Good/tokens-for-good) at `0f69bd0`: `SECURITY.md`, `README.md`, `platform.js`, the schedule skill, commits `4e5d2b2`, `79d10c5`, `aeffdbf`, `b76c370`, `08555b2`, `333cf02`, `e571d31`, `cb3f76d`, `d3f51f2`. Contributor counts are from [its site](https://tokensforgood.ai/)
13. Dave Kiss, [My spare Claude tokens research charities while I sleep](https://davekiss.com/blog/generosity-is-a-friction-problem/)
