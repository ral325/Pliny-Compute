# Prior art

Updated 2026-12-27. Antipode and Token Commons are based on their source; see the [source review](research/2026-12-27-source-review.md). The rest come from public pages, some of them stored copies from November. Confirm details before relying on them.

## What others built

| Project | How work runs | Hands-off? | Safety approach | Checking results |
|---|---|---|---|---|
| [Antipode](https://github.com/eliorpom-cmd/antipode) | Temporary cloud session in the donor's account | Not described; donor runs a command | No connectors or GitHub tools; pushes only to donor's copy; work starts from the reviewed commit; one security flag stops a request | Two donor agents review each request; the repo owner merges |
| [Token Commons](https://github.com/SkyeNygaard/token-commons) | Scheduled task in the donor's desktop app | Yes | Fixed instructions, pacing rule, never runs submitted code; some limits rely on instructions alone | Automatic checks, a second contributor's result, then a person |
| [AgentFund](https://github.com/Ghvstcode/agentfund) | Container on the donor's computer | Scheduled time windows | Signed task lists, network limited to the model provider, git credentials kept outside the container | Project tests, then a human merge |
| [Good First Token](https://github.com/meanwhileso/goodfirsttoken) | Donor's own agent, through a plugin | No; donor picks an issue | Strips invisible characters from issue text; admins approve projects | Donor or maintainer reviews the pull request |
| [Tokens of Appreciation](https://github.com/Gillinghammer/toa) | Skill in the donor's agent | Yes, before the weekly reset | Curated project list | Separate agent reviews before a pull request |
| [Tokens for Good](https://github.com/Tokens-for-Good/tokens-for-good) | Donor's agent, through a central server | Optional schedule | Not reviewed yet | Two independent researchers, a validator, then a person |
| [Solve@Home](https://solveathome.org/) | Donor's agent | Not reviewed yet | Runs code written by other models, so one directory advises a spare machine | Other agents review |

## What to borrow

1. **Run in the cloud, not on the donor's computer** (Antipode). This removes the worst risk and most of the setup.
2. **Sign the task list and pin what was reviewed** (AgentFund, Antipode). A compromised website or changed repo then can't swap in new instructions.
3. **Keep credentials out of the place where the agent works** (AgentFund).
4. **Have a bot open pull requests** (Antipode). The donor's session needs no access to the project.
5. **Start near the weekly reset** (Tokens of Appreciation).
6. **Treat hidden text as an attack** (Good First Token). Its audit found that invisible characters in issues were reaching donors' agents.
7. **Run important tasks twice, independently** (Tokens for Good).
8. **Write the success criteria before the work** (Token Commons).

## What to avoid

- Leaving the built-in GitHub tools on in a donated session
- Installing a worker or background program on donors' computers
- Ranking people by tokens spent, which rewards waste
- Opening pull requests on projects that didn't ask for them
- Letting an AI reviewer be the final check
- Building for a crowd first. Public numbers suggest these projects are still small, with roughly 20 to 30 contributors at the largest ones that publish a count

## Lessons from GitHub attacks

In 2026, researchers showed that instructions placed in pull request titles, issues and comments could make AI agents in GitHub Actions expose credentials. Agents from Anthropic, Google and GitHub were affected. See [Microsoft's write-up](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/) and the [Cloud Security Alliance note](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-github-actions-security-20260503-csa-st/).

Our response is to run no AI in GitHub Actions on public content, and to treat every submission as data.

## Still to review

For each project, read the source and `SECURITY.md`, then record the answers here.

- [ ] What exactly runs, where, and with which permissions?
- [ ] What does a donor have to install or approve?
- [ ] How is remaining usage measured?
- [ ] How are tasks approved, changed and withdrawn?
- [ ] What incidents or security fixes are in its issue history?
- [ ] What did donors complain about?
- [ ] Is the license compatible, and is the maintainer open to collaboration?

Done: Antipode, Token Commons. Next: AgentFund, Good First Token, Tokens for Good.

## Contribute, fork or build?

| Choose | If |
|---|---|
| **Contribute** | Antipode or Token Commons would accept hands-off scheduling, broader projects and this security model |
| **Fork** | The code is sound, but the goals or governance differ |
| **Build** | The simplest design needs so little code that reusing theirs adds more risk than it saves |

**Current leaning: build something small and borrow patterns.** Neither project has a community to join yet. Talk to both maintainers before deciding. They have already met problems this plan can only guess at.
