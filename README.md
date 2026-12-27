# Pliny Compute

People donate the AI usage they would otherwise lose at the end of their usage period. Community projects on GitHub put it to work.

**Status: planning. Nothing here is ready to use, and nobody should donate compute yet.**

## The idea

1. A donor browses a short list of approved projects and picks one.
2. They do a one-time setup in their own Claude account.
3. Near the end of each weekly usage period, a scheduled cloud session does one small, pre-approved task.
4. The result goes to a copy of the project that the donor owns. Automated checks run, and a person reviews it before anything is merged.

## What donors are promised

These are design requirements. The project does not launch until each one has been tested.

- **Your computer is not involved.** Donated work never runs on it.
- **Your login stays yours.** We never ask for, see or store a password, token or API key.
- **It can't reach your other work.** The session has no connectors and no access to your private repositories.
- **It shouldn't cost you money.** Setup checks that paid overage is off, and every run has a cap. A cloud session can't recheck the overage setting later, so this promise depends on you leaving it off.
- **You can stop at any time.** One switch in your own Claude account turns it off.

No system can promise zero risk. [SECURITY.md](SECURITY.md) says what could still go wrong and how the damage is contained.

## Why "Pliny"?

The project is named after Pliny the Younger, a Roman lawyer and writer who gave generously to his hometown of Comum, now Como in Italy. He paid for a library and set up a fund to support local children.

When the town needed a teacher, he offered to cover only a third of the cost. He wanted the parents to pay the rest and choose the teacher themselves, because people take more care with something they have a stake in.

That is the idea here: people give what they can spare, and the community has a say in how it's used.

The name has no connection to "Pliny the Liberator," the online persona known for AI jailbreaks.

## Read next

| File | What it covers |
|---|---|
| [PLAN.md](PLAN.md) | Goals, phases, tests to run first, open decisions |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How it works, and the options that were rejected |
| [SECURITY.md](SECURITY.md) | Threat model, rules, and the review every change goes through |
| [docs/PRIOR_ART.md](docs/PRIOR_ART.md) | What similar projects built and what to borrow |
| [docs/PILOT.md](docs/PILOT.md) | A two-week test with friends that needs no code |
| [Setup research](docs/research/2026-12-27-setup-friction.md) | How simple setup can get, and what that costs in safety |
| [Source review](docs/research/2026-12-27-source-review.md) | What we learned from two similar projects' code |
| [docs/GOVERNANCE.md](docs/GOVERNANCE.md) | How control moves from one steward to the community |
| [CLAUDE.md](CLAUDE.md) | Rules for AI agents that help build this repo |

This is an independent project. It is not affiliated with or endorsed by Anthropic or GitHub.
