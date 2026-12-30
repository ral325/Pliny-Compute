# Pliny Compute

A small group of friends pools the Claude usage they would otherwise lose each week and puts it toward one shared goal.

**Status: planning. Nothing here is ready to use, so please don't set anything up yet.**

## How it works

1. We pick a goal together and break it into small writing tasks.
2. Each friend sets up one scheduled task in their own Claude account. This happens once.
3. Near the end of their usage week, the task runs in Anthropic's cloud, does one piece of work and opens a pull request.
4. Someone else in the group reads the result and approves it before it is added.

After setup, the only job is approving a short result now and then.

## Who it's for

Friends the steward has invited. There is no public sign-up or donate page, and we aren't planning one. [If it grows](docs/IF_IT_GROWS.md) lists what would have to change first.

## What friends are promised

These are requirements. Nobody joins until each one has been tested.

- **Your computer is not involved.** Donated work never runs on it.
- **Your login stays yours.** We never ask for, see or store a password, token or API key.
- **It can't reach your email, files or private repositories.** The session has no connected apps and works with one shared repo.
- **It can't charge you**, as long as paid usage credits stay off in your Claude settings. We can't check that setting for you.
- **You can stop at any time.** One switch in your own Claude account turns it off.

## What to know before joining

- **The shared repo is public.** Anyone can see your GitHub username and everything your runs write there. If something private slipped in, deleting it later might not be enough.
- **The session can see the skills you've turned on in Claude.** If one contains something private, turn it off or don't join.
- **We haven't asked Anthropic whether this use is fine.** If they objected, the risk would fall on your account.
- **No system has zero risk.** [SECURITY.md](SECURITY.md) says what could still go wrong.

## Why "Pliny"?

The project is named after Pliny the Younger, a Roman lawyer and writer who gave generously to his hometown of Comum, now Como in Italy. He paid for a library and set up a fund to support local children.

When the town needed a teacher, he offered to cover only a third of the cost. He wanted the parents to pay the rest and choose the teacher themselves, because people take more care with something they have a stake in.

That is the idea here: people give what they can spare, and everyone who gives has a say in how it's used.

The name has no connection to "Pliny the Liberator," the online persona known for AI jailbreaks.

## Read next

| File | What it covers |
|---|---|
| [PLAN.md](PLAN.md) | Goals, phases, tests to run first, open decisions |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How it works, and why it's built this way |
| [SECURITY.md](SECURITY.md) | What could go wrong, the rules, and how changes are reviewed |
| [docs/IF_IT_GROWS.md](docs/IF_IT_GROWS.md) | What must change before anyone beyond friends joins |
| [docs/PROJECT_CONCEPTS.md](docs/PROJECT_CONCEPTS.md) | Ideas for what the group could work on. None chosen yet |
| [docs/PRIOR_ART.md](docs/PRIOR_ART.md) | What similar projects built and what to borrow |
| [docs/research/](docs/research/) | Notes behind the design, kept as a record |
| [CLAUDE.md](CLAUDE.md) | Rules for AI agents that help build this repo |

This is an independent project. It is not affiliated with or endorsed by Anthropic or GitHub.
