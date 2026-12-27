# Governance

The project starts with one steward who decides everything. This document says how that changes, so that handing over control doesn't depend on the steward's mood.

## Principles

1. **Votes decide what is worth doing. They never decide what is safe.** Every project passes the same safety review, however popular it is.
2. **Donors direct their own compute.** No vote can move a donor to another project. They choose, and they can leave.
3. **One person, one vote.** Compute, money and output never buy extra votes, or the wealthiest donors would run everything.
4. **Power comes with a written limit.** Every role has a scope, a term and a way to be removed.
5. **Decisions are public.** This includes the reasons for a rejection.

## Stages

Each stage needs its conditions met and a public announcement.

### Stage 0: Steward

The steward approves projects, signs task lists and publishes reasons. Anyone can propose or object.

### Stage 1: Advisory votes

*Starts when:* 10 people have had work merged or reviewed, over at least 8 weeks.

- Members rank proposals that have already passed the safety review.
- The steward normally follows the result, and explains any exception in public.

### Stage 2: Binding votes

*Starts when:* there are 25 active members, 3 trained security reviewers and 3 months without a serious incident.

- Members' votes decide which projects are added, paused or retired.
- The steward keeps only the safety veto described below.

### Stage 3: Elected council

*Starts when:* there are 50 active members and Stage 2 has run for 6 months.

- Members elect a council of five with staggered one-year terms.
- A separate security team handles reviews, signing and pausing. Nobody serves on both.
- Signing requires two of three key holders.
- The steward becomes an ordinary member.

The numbers are starting guesses. Review them after the pilot.

## Who can vote

A person becomes a member after **three accepted contributions over at least 30 days**. Donated results, reviews, task writing, documentation and security reports all count equally. People without a paid AI plan can therefore earn a vote.

Membership lapses after six months without activity and returns with the next contribution.

This slows down fake accounts but doesn't stop a patient attacker. Until something better exists, binding votes also need an existing member to vouch for each new one, and a cap on how many people one member can vouch for.

## How a project gets approved

1. **Proposal:** goal, maintainer, license, five sample tasks, how results are checked, and any conflicts of interest.
2. **Eligibility check** against the rules in [PLAN.md](../PLAN.md#what-makes-a-good-project).
3. **Safety review.** Pass, fail or fix. Reasons are published.
4. **Vote**, from Stage 1 onward. Ranked choice, open for seven days.
5. **Trial:** four weeks with a small task limit.
6. **Renewal** every six months. Inactive projects are retired automatically.

## The safety veto

Someone must be able to say no quickly, but a veto can also become a way to keep control. So it is narrow:

- It can block or pause. It can't approve a project, choose a winner or redirect compute.
- It must cite a specific risk and be published within 72 hours. Details of an unfixed flaw can be held back until it is fixed.
- Anyone can appeal. Someone who wasn't involved in the original decision hears it.
- A pause lasts 14 days unless a second security reviewer confirms it.

## Governance inside each project

Projects may run themselves as they like, with four minimum rules:

- Name who can approve tasks and merge work
- Publish how decisions are made
- Never let someone approve their own contribution
- Offer a way to appeal to the wider project

Projects can also adopt the voting rules here.

## Changing the rules

- Ordinary changes: a simple majority with at least a quarter of members voting
- Changes to this document's principles: two thirds in favor, with a 14-day wait
- Changes to the unbending rules in [SECURITY.md](../SECURITY.md#rules-that-dont-bend): the process in that file, plus two thirds in favor from Stage 2 onward

## Problems we haven't solved

- **Verifying that one account is one person** without collecting identity documents
- **Low turnout**, which lets a small organized group win
- **Reviewer burnout**, since reviewers may run out before compute does
- **Conflicts of interest** when a member's own project is on the ballot. Starting rule: disclose it, and don't review it
- **Legal responsibility.** Someone may be liable for what the project does. Get legal advice before Stage 2 or before handling any money

One idea to test is choosing some reviewers by lottery from willing members. It spreads the work and is harder to capture than an election.
