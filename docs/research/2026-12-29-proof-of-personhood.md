# Proof of personhood from a social graph: what the research says

Background for idea 32 in [PROJECT_CONCEPTS.md](../PROJECT_CONCEPTS.md). Written by Claude on 2026-12-29.

**How far to trust this:** it is not every paper on the subject. Most were read as abstracts or excerpts, a few in large part, and some not at all. The [reading list](#what-was-read) says which. "Not found" does not mean "new".

## Short answer

- **A map of who knows whom can't prove that each account is a different person.** With a trusted starting point, it can limit how much damage fake accounts do.
- **Most parts of our idea already exist separately.** We did not find all of them combined and tested as one system.
- **The biggest problem isn't math.** Real people can be paid to run accounts for someone else, and no map can show that.

## Words used here

- **Fake account:** one of several accounts run by the same person. Papers call this a Sybil.
- **Bad link:** a connection between an honest person and a fake account. Papers call this an attack edge.
- **Seed:** a person or group you trust before you start.

## What is known

**Without a seed, it fails.** Cheng and Friedman proved that [no scoring rule that treats everyone alike can resist fakes](https://www.researchgate.net/publication/228367243_Sybilproof_reputation_mechanisms). An attacker can copy the shape of the honest network. Their proof is about reputation scores, which is close to personhood but not identical.

**With a seed, damage can be limited.** Trust can work like water in pipes: it can be passed on but not created. What reaches the fakes is then capped by the bad links, however many fakes there are. In tests, one voting system held fakes to [about one vote per bad link](https://www.usenix.org/legacy/event/nsdi09/tech/full_papers/tran/tran.pdf).

**That relies on bad links being rare.** With [unlimited bad links, no method works](https://www.cs.cornell.edu/lorenzo/papers/Alvisi13SoK.pdf).

**Renting people beats it.** In Idena, a network built on regular live tests, 23 groups (under 0.6% of the total) [controlled at least 40% of accounts and 48% of rewards](https://stanford-jblp.pubpub.org/pub/compressed-to-0-proof-personhood/release/5) by May 2022.

## Our ideas against the research

| Idea | Closest existing work | What's left |
|---|---|---|
| Use only the graph | Ruled out without a seed | Nothing, in the strict form |
| Vouching costs the voucher | Trust-as-flow systems, and [credit networks](https://arxiv.org/abs/1007.0515) | A reason to vouch that can't be farmed. We found no solution |
| Small groups that check themselves | [Encointer](https://arxiv.org/pdf/1912.12141): random groups of 3 to 12 meet at the same moment worldwide. Its security is argued, not proved | Using existing friend groups instead of random ones |
| Groups check each other | Ford's [secret witness lottery](https://arxiv.org/pdf/2011.02412), where random people are sent to observe another location's event | Checking members rather than events |
| Joining checked groups together | [Grassroots Federation](https://arxiv.org/html/2505.02208v4) assumes communities can verify each other, and leaves how to later work | This looks like the most open part |

## Does it help if groups are mostly real or mostly fake?

The idea: a group of friends is probably nearly all real, and an attacker's group is probably nearly all fake. Half-and-half groups should be rare.

**If that's true, it helps in two ways.**

1. **Judging a group takes only a few checks.** For a group of 100, check 5 random members and go with the majority:

   | Share of the group that is fake | Chance the group is rejected |
   |---|---|
   | 5% | 0.06% |
   | 10% | 0.7% |
   | 30% | 16% |
   | 50% | 50% |
   | 90% | 99.3% |

   This is our own arithmetic. It assumes the checker is never fooled.
2. **Trusted groups can be the seed** that the theory says you need. A whole group is harder to fool than one person.

Others have used the same idea. [SybilExposer](https://www.semanticscholar.org/paper/SybilExposer:-An-effective-scheme-to-detect-Sybil-Misra-Tayeen/6f820ce1a6afccd287eb1a0d2e703e6dd7b12a3b) ranks whole communities by how likely they are to be fake.

**Reasons to doubt it**

- **Attackers will adapt.** Half-and-half is rare by accident, but it's the smart move once groups are judged by majority. At 30% fake, a group passes about 84% of the time.
- **Real data points the other way.** A study of the Renren social network found that fake accounts [mostly did not cluster together, and blended in with normal users](https://www.semanticscholar.org/paper/Uncovering-social-network-sybils-in-the-wild-Yang-Wilson/82a82e11f23b908385ca214b6dd94906e078ecb4). That network had no group checks, so it may not carry over.
- **Tight groups can hide fakes.** Networks with strong communities are [more open to attack](https://research.google/pubs/an-analysis-of-social-network-based-sybil-defenses/), because a fake group looks like one more community.
- **A rented group passes.** Every member is real, but one person controls them all.
- **One person can belong to several real groups.** Only checking all groups at the same moment catches that.

**What follows from this:** use group checks to decide who gets in, and capped influence to limit what a passing group can do. If a group's total influence is fixed, adding 30 fakes dilutes the real members and gains the group nothing. That protects the network from the group. It does not protect honest members from the others in their own group.

## A first test

This needs code, so it waits until the plan allows it. Use made-up or already public networks, never friends' real connections.

- **Model:** groups of about 100, a few trusted ones, and capped influence flowing between groups.
- **Attacks:** all-fake groups, 30% fake groups, rented groups, one person in several groups, and groups that vouch for each other in a ring.
- **Measure:** the share of influence held by fakes, the share of honest people wrongly shut out, and the attacker's cost.
- **Give up if:** groups do no better than running the same method on individuals, or if keeping fakes under 5% of influence shuts out more than 20% of loosely connected honest people. These limits are a starting guess.

## Questions still open

1. Does working with groups beat working with individuals, for the same number of honest people let in?
2. What share of fakes should an attacker hide in a group, and does capped influence remove the gain?
3. What gives honest people a reason to vouch without creating something to farm?
4. Is there any check a rented person can't pass?

## What was read

| Work | How much |
|---|---|
| Ford 2020; Idena study; Alvisi et al. 2013 survey; Shahaf et al. on [mutual sureties](https://arxiv.org/abs/1904.09630); Cheng and Friedman 2006 on PageRank | Large parts |
| Cheng and Friedman 2005; SumUp; SybilLimit; Viswanath et al. 2010; Poupko et al. on [community growth](https://arxiv.org/abs/1901.00752); credit networks | Abstract or excerpts |
| Encointer; Grassroots Federation | An AI summary of the paper that answered specific questions, not the text itself |
| SybilExposer; the Renren study; [A Cryptographic Framework for Proof of Personhood](https://eprint.iacr.org/2026/333); [De-SyRIS](https://eprint.iacr.org/2026/1723) | Abstract or summary only |
| Douceur 2002; Levien on [trust metrics](http://www.levien.com/thesis/compact.pdf); SybilRank; research on rewarding honest reports when people collude | Not read, or only a search excerpt |

**Read next:** Levien, because it is the closest ancestor of capped influence, then the full community growth paper.
