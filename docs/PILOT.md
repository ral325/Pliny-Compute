# Hand-run pilot

**Question:** will friends donate spare usage to a shared goal more than once?

Similar projects work but have very few donors. If motivation is the problem, automation won't fix it. This test needs no code.

## Setup

- 3 to 5 friends who already pay for Claude
- One shared goal that the group picks together
- One small **public** test repo with text only, sources included, and no agent files
- Two weeks

This planning repo stays private and is never attached to a donor's session.

## Each week

1. The steward posts three to five small tasks as issues.
2. Near the end of their usage week, each friend opens a cloud session and pastes in one task.
3. The friend watches the run.
4. Someone else reviews the result.

## Safety for each run

- Use a cloud session, never a local one.
- Attach only the friend's fork of the test repo.
- Turn off every connector.
- Limit the Claude GitHub App to that fork.
- Set network access to **None**. If that breaks the run, stop and record it.
- Check that usage credits are off.
- Don't use a work account.

A hand-started session may still have the built-in GitHub tools. That is why limiting the app to one fork matters here, and why the steward must write every task.

## What to record

- Who donated in week 1, and who came back in week 2
- Minutes to set up, and minutes to review
- Where people got stuck
- Whether the result was worth keeping
- In their own words, why they did or didn't come back

## Decide

| Result | Next step |
|---|---|
| At least 3 people donate in both weeks | Build Phase 1 |
| People want to but find it annoying | Build Phase 1, and focus on setup |
| People lose interest in the goal | Change the goal and run it once more |
| Few people donate even once | Stop. Little was spent finding out |
