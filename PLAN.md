# Plan

Last updated: 2026-12-27. Status: draft. No code gets written until the steward approves Phase 0.

## Goal

Let a group of friends put their leftover weekly Claude usage toward one shared goal, automatically, without putting anyone's computer, accounts, data or money at risk.

**This is the end state for now.** We are not building toward a public service. That changes only when the steward says so.

### Priorities, in order

When two of these conflict, the higher one wins.

1. **Safety.** Taking part must not be a way to compromise a friend.
2. **Low friction, a close second.** Setup happens once and takes minutes. After that, the only job is an occasional short review. If it takes effort, people won't keep it on.
3. **Useful output.** A result is worth more than the time it takes to review.
4. **A shared say.** Everyone who gives helps choose the goal.

### Out of scope

- Anyone the steward hasn't invited
- Running donated work on a friend's computer
- Code tasks, at first. A bad paragraph is an error; a bad script can be an attack
- Work that needs secrets, personal data or websites outside the repo
- Payments, rewards, or AI providers other than Claude

## The design in brief

Each friend creates a **weekly cloud scheduled task in their own Claude account**. It starts shortly before their usage resets and runs on a temporary machine hosted by Anthropic, with no connected apps and no internet access. It takes one task from a **shared project repo**, does it, and opens a pull request.

Every change to that repo's `main` branch needs approval from a second person, and every run starts from `main`. So a run can't put its own work there, or change what later runs see.

There is no server, bot, signing key or stored credential. Details are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## How we decide things

- **Friends choose the goal together.** One person, one vote. Giving more usage doesn't buy extra votes.
- **The steward has the final say on safety** and gives reasons for saying no.
- **Two people for every change to the shared project.** Anyone in the group can approve someone else's work. Nobody can approve their own, including the steward.
- **The steward is the only reviewer of this planning repo** until he says otherwise.
- **Nobody's usage moves to a new goal without their agreement.** Anyone can switch off at any time, for any reason.

## Phase 0: Prove the assumptions

The design relies on documented behavior, but documentation isn't proof. These tests need a settings file and a prompt, not a program.

**Test setup:** the steward creates a throwaway public repo with the [project repo settings](SECURITY.md#project-repo-settings), and runs the tests from his regular account. An owner has the most power, so this is the hardest case. A friend joins as a collaborator to give approvals. The steward also makes two harmless "canary" repos that his Claude account can reach, one private and one public, so a leak or a stray change would be easy to see.

| # | Question | If the answer is bad |
|---|---|---|
| A | In a scheduled run, does the lock file on `main` remove connected apps, built-in GitHub tools, and the tools that add repos or create schedules? | Create tasks from Claude Code, which can block tools in the task itself. Costs an install |
| B | Can run 1 weaken run 2? On the owner's account, have it try to push to `main`, approve or merge its own pull request, and change the repo's rules or settings. Also record whether it can approve someone else's. | **Stop**, and connect Claude to a separate GitHub account instead |
| C | Can a run undo the lock partway through by editing its own copy of the file? | Add a second lock in the friend's environment, and test again |
| D | With network access set to **None**, can a run still clone, push a branch and open a pull request? Are outside sites, web search and web fetch blocked? | Allow a short list of sites and review the risk again |
| E | Can a run read the private canary repo, or change either one, even after undoing the lock? | Only friends whose Claude account can't reach their own repos may join |
| F | What personal information can a run see: skills, memory, email address, account IDs? | Tell friends, or find a way to block it |
| G | With usage credits off, does a run stop at the limit without a charge? What happens to a run still going when the week resets? | Rethink the schedule |
| H | Do two runs that start together take different tasks? | Assign tasks by name |

**Run A and B first.** They decide whether the design works at all.

**Exit:** B passes, every other test passes or its fallback is in place, the results are recorded in `docs/tests/`, and the steward has approved the design.

## Phase 1: The first friend

- Set up the project repo with the settings in [SECURITY.md](SECURITY.md#project-repo-settings)
- Write the run prompt, the lock file, five tasks and a one-page setup guide
- Run the hostile-content tests in [SECURITY.md](SECURITY.md#hostile-content-tests)
- Set up one friend together, on a call

**Exit:** four runs finish with no help, every hostile test is contained, and pausing has been tried.

## Phase 2: The group

Three to five friends, one goal, four weeks.

| Measure | Target |
|---|---|
| Setup time, on a call | Under 5 minutes |
| Effort from each friend after setup | At most one short review a week |
| Friends still switched on after four weeks, who say they want to stay | At least 3 |
| Results merged | At least half |
| Review time per result | Under 10 minutes |
| Unexpected charges or safety incidents | 0 |

**Stop or rethink if** anyone is compromised, if reviewing takes longer than doing the work, or if fewer than three friends want to stay.

If it works, keep going. There is no Phase 3.

## Decisions

**Settled**

- Friends only, automated, one shared goal at a time
- Everyone uses their regular GitHub account, including the steward, and every change to the project needs a second person's approval
- The steward is the only reviewer of this planning repo until he says otherwise
- The project repo is public, for convenience at this size. The cost is that anything a run writes can be seen and copied by anyone
- We don't wait for an answer from Anthropic at this size. Friends are told it hasn't been confirmed
- The name

**Settled when this draft is merged**

- One shared project repo instead of a copy for each friend
- No signed task lists while it's only friends

The reasons and costs of both are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#choices-that-need-explaining).

**Open**

| # | Decision | Recommendation |
|---|---|---|
| 1 | The first goal | Something text-only that the group would read or use. Friends choose |
| 2 | Tasks per run | One. Five friends at ten minutes each is already about 50 minutes of review a week |
