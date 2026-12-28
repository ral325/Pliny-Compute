# If it grows

**This is parked.** The project is for friends until the steward says otherwise. Nothing here is being built.

The friends-only design leans on people knowing each other. These are the things that would have to change first.

## Before inviting anyone the steward doesn't know

- [ ] **A second security reviewer.** One person can't catch his own mistakes.
- [ ] **Approvals only a person can give.** Each donor's Claude would need its own GitHub account, separate from the one that approves changes.
- [ ] **Signed task lists.** They protect everyone if the steward's account is taken over. The signature must cover the exact version of the source files and the project's name, and a run must be able to reject an old list.
- [ ] **No shared write access.** Strangers would need their own copies of the repo. Each copy's `main` branch must be locked, or one hijacked run can weaken every later one.
- [ ] **Tools blocked in the task itself**, not only in a file the AI can edit.
- [ ] **A trustworthy setup page.** Signing doesn't help a new person who gets the wrong key from a fake or hijacked page.
- [ ] **A written answer from Anthropic.** [Plan limits](https://code.claude.com/docs/en/legal-and-compliance) assume "ordinary, individual usage," and the [consumer terms](https://www.anthropic.com/legal/consumer-terms) bar making your account available to anyone else.
- [ ] **An outside security review** by someone who didn't build it.
- [ ] **Enough reviewers.** People's time to review runs out long before compute does.

## Sharing control

An earlier draft had a full plan for membership, elections and a council. The parts worth keeping:

- Votes decide what is worth doing. They never decide what is safe.
- One person, one vote. Compute, money and output never buy extra votes.
- Every role has a scope, a term and a way to be removed.
- Never let someone approve their own contribution.

Problems to fix before using the rest of it:

- **Refusing to sign is a hidden veto.** It needs the same published reason and deadline as an open one.
- **Blocks never expired**, although pauses did.
- **The steward influenced who counted as a "trained" reviewer**, so he could have delayed the handover forever.
- **Four people could have passed a change** in a group of 25.
- **The stages could deadlock.** Opening up needed 10 contributors, but the pilot was capped at five.

## Where the old plan is

The public version of the design, governance and pilot is in this repo's history at commit [`35d2323`](https://github.com/ral325/Pliny-Compute/tree/35d2323697cdfaff2082942cce3008165362b227c540240aca92b90df8ace455). Don't build from it without fixing the problems above.
