# How far can setup friction be reduced?

> **Kept as a record. The recommendation below is out of date.** The current design is in [ARCHITECTURE.md](../ARCHITECTURE.md). A review later the same day found these problems:
>
> - **The deny rule lived in each donor's own copy of the project.** A hijacked run could change that copy's main branch, so every later run would start without the rule. Tests F1 and F2 didn't look for this.
> - **The three-step setup left out** turning the network off, removing connectors and checking usage credits.
> - **The rule can be skipped without warning:** if no repo is chosen, if a second one is added, or if the task is created inside a Claude project.
> - **Other tools matter too.** Claude can have tools that add repos to a session and create scheduled tasks. The rule's pattern should cover them, but that needs testing.

Research on 2026-12-27. Based on Anthropic's documentation, other projects' source code and public security write-ups. **We haven't tested any of this yet.** The tests are at the end.

## Short answer

- **Hands-off donation with nothing installed looks possible.** A donor should need only a browser, a paid Claude plan and a GitHub account.
- **About three approvals can't be removed:** copy the project, connect GitHub, and turn on the schedule. We shouldn't try. They are the donor's consent.
- **"You need Claude Code to set up safely" is probably wrong.** We said this earlier. One settings file in the project may do the same job.
- **True one-click scheduling isn't documented for Claude.** There may be a version with fewer steps.

## Which limits are real?

| Limit | Real? | Why, and what to do |
|---|---|---|
| Must install Claude Code | **Probably not** | A deny rule in the repo can block connectors and built-in GitHub tools. See below |
| Must remove connectors by hand | **Probably not** | Same rule. Setup can still ask donors to check |
| Must keep a computer on | **No** | Cloud scheduled tasks run without it |
| Must set up a custom cloud environment | **Partly** | Needed to turn the network fully off. Optional for text-only tasks if we accept the default domain list |
| Can't share a ready-made schedule | **Mostly real** | We found no documented link that pre-fills a scheduled task. ChatGPT does have links for sharing one |
| Needs a GitHub account | **Real for this design** | Other routes avoid it, but need a server or lose scheduling |
| Donor must approve access and the schedule | **Real, and good** | This is consent |
| Can't see leftover usage from the cloud | **Real** | Use timing and small fixed runs |
| Can't check paid overage from the cloud | **Real** | Check at setup and cap each run |
| Can't pool logins centrally | **Real** | Anthropic's terms prohibit it |

## The most useful finding

Claude Code reads permission rules from a project's `.claude/settings.json` in cloud sessions. This rule covers every connector tool. By its name pattern, it should also cover the built-in GitHub tools:

```json
{ "permissions": { "deny": ["mcp__*"] } }
```

If it works in a scheduled run, donors don't have to block anything themselves, because the protection arrives with the fork.

**Conditions and catches**

- It applies only when the session has **exactly one repo attached.** Our design attached two, which would have silently switched it off.
- With one repo attached, the run must fetch the current task list from the public project itself. Anonymous fetches of public repos worked in the cloud workspace used for this research, but that isn't proof for donors' sessions.
- A hijacked agent might try to edit the file during a run, and Claude Code reloads settings when they change. `.claude` is a protected folder, but in auto mode a classifier decides. **This must be tested.**
- The setting called `disableClaudeAiConnectors` sounds right but **doesn't affect connectors in cloud sessions**, according to the docs.

Antipode's method, blocking tools when the task is created, may be stronger, because the block isn't stored in a file the agent can reach. Its cost is that donors need Claude Code.

## Routes compared

| Route | Donor's steps | Hands-off | Installs | Main security cost |
|---|---|---|---|---|
| **A. Cloud schedule, set up in the browser** | About 3 approvals and a short form | Yes | None | Relies on the deny rule; donor makes the schedule by hand |
| **B. Link that opens Claude with a setup message** | Same approvals, less typing | Yes | None | Trains people to run messages from links |
| **C. Plugin or installer** | Several commands | Yes | Claude Code, often GitHub CLI and Python or Node | Our code on the donor's computer |
| **D. Connector plus a chat schedule** | Add connector, send a message, approve | Yes | None | We run a server; the task runs in the donor's normal Claude account, near their other connectors |
| **E. Shared Claude-powered page** | Open, allow, click | No | None | Smallest reach: the page can only ask for text |

**Route E is the safest but may not work for us.** It uses each viewer's own plan and gives the model no access to files or accounts. However, Anthropic's help page says the parts that use Claude may not work for people who only have the link, or for invited editors. People outside the owner's organization also can't save results unless they are editors, and editors can change the page itself.

**Route D needs no GitHub account.** That makes it the best fallback for non-technical donors. It also turns us into a target: a compromised server could send bad tasks to everyone at once.

## How other projects handle it

| Project | Setup | Notable choice |
|---|---|---|
| Tokens of Appreciation | One terminal command; needs Node and a signed-in GitHub CLI | Checks hourly on the donor's computer. Has an off-by-default option that reads the donor's stored Claude login to look up usage |
| Tokens for Good | Sign up, copy an API key, run one command | Creates a cloud schedule. Its instructions are frozen at setup; an earlier version fetched them at run time |
| Antipode | Install a plugin, then run a command for each donation | Strongest checks we read; not hands-off |
| Token Commons | Paste a message into the desktop app and answer questions | Nothing installed; needs the computer on |
| AgentFund | About five commands | Container on the donor's computer |
| SpareTokens | Add a connector, then ask Claude to do tasks | No sign-in or GitHub account; not scheduled |
| Good First Token | Sign in with GitHub, connect an agent | Stores an encrypted GitHub token for each donor |

No project we read is hands-off, cloud-based and free of installs all at once. Tokens for Good comes closest.

## Where less friction means less safety

| Removing this | Saves | Costs |
|---|---|---|
| Reading what will run | A minute | The donor can't spot a fake. Keep it |
| The network-off step | One form | A hijacked run could reach the default list, which includes large cloud hosts. Tolerable only if the session holds nothing private |
| Limiting the GitHub App to selected repos | A few clicks | Relies on one layer instead of two |
| The first watched run | A few minutes | Problems show up unattended |
| Asking about paid overage | One question | Possible real charges. Keep it |

**Links are a risk of their own.** In 2026, researchers showed that links which pre-fill Claude's message box could carry instructions the user couldn't see. A separate flaw made Claude Desktop send such messages automatically. The reports say both were fixed. If we teach donors to click such links, a fake "donate to Pliny" link becomes a good trap. If we use them:

- Keep the message short and fully readable
- Publish the exact text on one official page
- Never ask donors to run a message from email or social media
- Never have a link do more than fill in text

## Recommendation

**Aim for route A, and test B as an upgrade.** The target setup is:

1. Press **Donate** on a project, which opens GitHub's copy page
2. Connect GitHub to Claude, the first time only
3. Paste one short message into a new scheduled task, choose the fork, enter the weekly reset time and press **Create**

After that, the donor does nothing.

Keep D as the fallback for people without GitHub. Avoid C unless the deny rule fails.

## Tests

Use a throwaway account. These need one small settings file and no program code.

| # | Test | Decides |
|---|---|---|
| F1 | Does the deny rule remove connectors and GitHub tools in a **scheduled** run? | Whether Claude Code is needed |
| F2 | Can the agent undo the rule by editing or replacing the file mid-run? | Whether the rule can be trusted |
| F3 | With only the fork attached, can a run fetch the public project's latest tasks? | One repo or two |
| F4 | How long does a new person take on route A, in a desktop browser and on a phone? | Whether it's under five minutes |
| F5 | Can a pre-filled Claude session create the schedule after one approval? | Whether route B works |

**Run F1 and F2 first.** If either fails, route A loses its main advantage.

## Sources

Anthropic: [scheduled tasks](https://code.claude.com/docs/en/web-scheduled-tasks.md), [settings in cloud sessions](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions), [permissions](https://code.claude.com/docs/en/permissions.md), [connectors](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code), [pre-filled sessions](https://code.claude.com/docs/en/web-quickstart.md), [desktop links](https://support.claude.com/en/articles/14729294), [chat schedules](https://claude.com/docs/cowork/scheduled-tasks.md), [sharing artifacts](https://support.claude.com/en/articles/9547008-publish-and-share-artifacts)

Others: [ChatGPT scheduled tasks](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt), [hidden instructions in Claude links](https://www.oasis.security/blog/claude-ai-prompt-injection-data-exfiltration-vulnerability), [the desktop link flaw](https://hackread.com/promptfiction-flaw-auto-prompts-claude-desktop/)

Source code read in part: Tokens of Appreciation `31292f3`, Tokens for Good `0f69bd0`, Good First Token `d9a57e4`, AgentFund `fdae49a`, SpareTokens `223eb7b`. Antipode and Token Commons are covered in the [earlier review](2026-12-27-source-review.md).
