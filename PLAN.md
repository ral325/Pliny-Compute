# Plan

Last updated: 2026-12-27. Status: draft for the steward's approval. No code gets written until Phase 0 is approved.

## Goal

Let someone donate leftover AI usage to a project they care about, with one short setup and no ongoing effort, without putting their computer, accounts, data or money at risk.

### Priorities, in order

When two of these conflict, the higher one wins.

1. **Donor safety.** Taking part must not be a way to compromise a donor.
2. **Low friction.** Setup happens once. After that, nothing is required.
3. **Useful output.** Work is worth more than the time it takes to review.
4. **Fair control.** The community gains power over time, without weakening 1.

### Out of scope for now

- Anything that needs work outside GitHub
- Private repositories, personal data, or projects that need secrets
- Payments, tokens, rewards or resale of compute
- AI providers other than Claude (revisit after the pilot)
- Running donated work on donors' own computers

## Recommended design in brief

Each donor creates a **Claude Code cloud scheduled task in their own account**. It starts shortly before their weekly reset, runs in a temporary virtual machine hosted by Anthropic, has no connectors, no built-in GitHub tools and no general internet access, and pushes its result only to the donor's fork. A bot checks the result as plain data and opens a pull request. A person who is not the donor reviews it.

There is no server that holds donor credentials, because there are no donor credentials to hold. Details and rejected options are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Two issues that could change the plan

**1. Provider terms.** Anthropic's documentation says plan limits assume "ordinary, individual usage." It also bars third parties from routing requests through users' plan logins. This design has each person use their own account, Anthropic's own scheduler and unmodified Claude Code, which avoids the clearest prohibitions. That does not make it approved. Get a written answer before inviting anyone beyond the friends pilot.

**2. People may not want to donate.** Antipode is close to this design and works, but has had three donors in about a month. Token Commons combines scheduled runs with voting, and its published results all come from its author. So a hand-run pilot with friends comes before any building. See [docs/PILOT.md](docs/PILOT.md) and the [source review](docs/research/2026-12-27-source-review.md).

## Phase 0A: Find out if anyone cares

Run the two-week pilot in [docs/PILOT.md](docs/PILOT.md). It needs one goal, three to five friends and no code.

**Exit:** at least three people donate in both weeks. Otherwise, change the goal once or stop.

## Phase 0B: Prove the assumptions

The design relies on documented behavior, but documentation is not proof. Run these tests with a throwaway GitHub account and a throwaway public repo. Record each result in `docs/spikes/`.

| # | Question | If the answer is bad |
|---|---|---|
| S1 | With network access set to **None**, can a scheduled task still clone the donor's fork, fetch the public project and push to the fork? | Use **Limited** with a short domain list and re-review the risk |
| S2 | With GitHub tools blocked, can the session read or write any repo that isn't attached? Try public, private and organization repos, and repeat with the tools on. | Stop. The design depends on this. Antipode had to fix a gap here |
| S3 | What is the shortest setup path that can remove connectors, block GitHub tools and confirm both? See tests F1 to F5 in the [setup research](docs/research/2026-12-27-setup-friction.md). | Require Claude Code for setup and accept the extra step |
| S4 | What personal information is visible inside the session: environment variables, claude.ai skills, memory, email address? | Block it, or require donors to turn it off |
| S5 | **Likely answered: no.** Both projects say a cloud session can't see weekly usage. Confirm once. | Use timing, a fixed number of runs and a cost cap for each run |
| S6 | What happens when the limit is reached with usage credits off? And on? Token Commons says a cloud run can't tell which it is. | Depends on D7 |
| S7 | Do web search and web fetch still work at **None**? Can they be turned off? | Treat web content as hostile input |
| S8 | Can the session change settings on the fork, enable GitHub Actions, or push workflow files? Compare both ways of connecting GitHub. | Allow only the safer connection method |
| S9 | Can the verifier in the setup script be changed or skipped by repo content? | Move verification to the intake step and treat every run as unverified |
| S10 | Do agent files such as `CLAUDE.md` load from attached repos before the verifier runs? | Expected yes. Confirm that the damage stays contained |

Also in Phase 0:

- [x] Read the source of Antipode and Token Commons
- [ ] Talk to both maintainers, then confirm decision D1
- [ ] Send Anthropic a description of the design and ask whether it is allowed
- [ ] Find a second person who will review security-sensitive changes
- [ ] Create a GitHub organization, turn on required two-factor authentication, and set the repo rules in [SECURITY.md](SECURITY.md)

**Exit:** S1 to S10 are recorded, S2 passes, and the steward has approved the architecture in writing.

## Phase 1: One project, one donor

Build the smallest version that works from start to finish:

- Signed task list and verifier
- Donor setup guide
- Intake checks and the pull request bot
- One **text-only** project, such as documentation or a glossary, whose sources are already in its repo

Then attack it. Run every red-team test in [SECURITY.md](SECURITY.md#red-team-tests).

**Exit:** ten tasks complete without manual fixes, every red-team test is contained, and the pause switch has been tested.

## Phase 2: Friends pilot

Three to five invited people, one or two projects, four weekly cycles. The repos are public because cloud sessions and free rulesets work best that way, but only people on the donor list have results accepted.

Measure:

| Measure | Target |
|---|---|
| Setup time, first attempt, no help | Under 5 minutes |
| Donors still active after four cycles | At least 60% |
| Results merged | At least 50% |
| Median human review time per result | Under 10 minutes |
| Donors who hit a limit they wanted for themselves | 0 |
| Security incidents affecting a donor | 0 |

**Stop or rethink if** there is any donor compromise, if review takes longer than doing the work would, or if fewer than three people stay active.

## Phase 3: Browse page

A static GitHub Pages site generated from the project list: what each project does, its risk level, tasks waiting, recent results, and a **Donate** button that leads to the setup steps. No accounts, cookies, analytics or third-party scripts.

**Exit:** a person who has never used the terminal can finish setup unaided.

## Phase 4: Open to the public

All of these must be true first:

- [ ] Written answer from Anthropic, or a design change that makes the question moot
- [ ] Independent security review by someone who did not build it
- [ ] At least two people who can pause the system, and a tested incident plan
- [ ] Limits on new projects, new donors and results per person
- [ ] Governance Stage 1 is running ([docs/GOVERNANCE.md](docs/GOVERNANCE.md))

## What makes a good project

**Required:** public GitHub repo, open license, a named maintainer who reviews within a week, work that splits into small tasks, and results a reviewer can check quickly.

**Not accepted:** anything that needs secrets or personal data, targets or profiles people, is offensive security work, mass-generates outreach or reviews, campaigns for a candidate or party, or gives individual medical, legal or financial advice. Also nothing that belongs to a donor's or maintainer's employer.

**Start with text.** A bad paragraph is an error. A bad script can be an attack. Code projects come after the pilot and need stronger review.

**Mind the network limit.** With general internet access off, tasks can only use what is in the repo. Research projects need a maintainer to add vetted sources first.

## Decisions for the steward

| # | Decision | Recommendation |
|---|---|---|
| D1 | Contribute, fork or build? | Build something small and borrow their patterns. Confirm after talking to both maintainers |
| D2 | Name | Pliny Compute, after Pliny the Younger. Chosen 2026-12-27; the README explains the name |
| D3 | License | Apache-2.0 for code, CC BY 4.0 for text |
| D4 | First project | Text-only, sources in the repo, maintained by someone other than the steward if possible |
| D5 | Second security reviewer | Needed before Phase 1 ends |
| D6 | Default donation size | One run per week, with an option for three |
| D7 | A cloud run can't check that paid overage is off. Accept a check at setup plus a cap on each run? | Yes for the friends pilot, and say so plainly. Decide again before opening to the public |

## First issues to open

**Now**

1. Pick the pilot goal with friends
2. Write the first five pilot tasks and set up the public test repo
3. Ask Anthropic about the design
4. Contact the maintainers of Antipode and Token Commons

**During the pilot**

5. Set up the organization, two-factor authentication and rulesets
6. Find a second security reviewer
7. Read the source of AgentFund and Good First Token

**Only if the pilot passes**

8. Run S2, the repo isolation test
9. Run S1 and S7, the network tests
10. Run S3 and S4, the setup and privacy tests
11. Run S5 and S6, the usage and billing tests
12. Run S8 to S10, the fork and verifier tests
