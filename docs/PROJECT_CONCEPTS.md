# Project concepts

Updated 2026-12-29. Ideas for what the group's donated usage could work on. **Nothing here has been chosen.** Friends pick the goal together in [issue #1](https://github.com/ral325/Pliny-Compute/issues/1).

These came from quick web scans on 2026-12-29, mostly search summaries. "We didn't find one" doesn't mean none exists. Check the sources before relying on them.

## What makes a good first goal

- Real people need it, and we can say who.
- Nothing good already covers it.
- It's text, splits into small tasks, and uses sources we can put in a public repo.
- Someone in the group can tell whether the work is right.

**Code tasks are out of scope at first** ([PLAN.md](../PLAN.md#out-of-scope)). Ideas that need code are still listed, with the parts that could start as text.

## At a glance

Numbers match the entries below.

| Fit with the current plan | Ideas |
|---|---|
| **Fits now.** Text only | 1, 5, 9, 11, 15, 16, 19, 22, 24, 30, 31 |
| **Fits in part, or with conditions.** The main doubt says why | 2, 3, 6, 8, 10, 12, 13, 17, 20, 25, 32 |
| **Not yet.** Needs code, large data, hands-on testing or other people's records | 4, 7, 14, 18, 21, 23, 26, 27, 28, 29 |

**Claude's suggestion, not a decision:** start with 30 (proven but unused: heat), with 1 (the resilience kit) as the place its findings end up. It's text, it gives regular runs something new to read, and people could use it directly.

## Ideas in detail

### 1. Neighborhood resilience kit

A free, printable, translatable plan that helps a block or apartment building look after itself in the days after a disaster. Regular runs could then keep it current and help with more languages.

- **Why:** Washington State [discontinued its Map Your Neighborhood workbooks](https://mil.wa.gov/MYN) in 2021. Portland [replaced them](https://volunteerpdx.net/index.php/Community_Education_Curricula), citing copyright, poor home printing, dated ideas and little beyond English.
- **Main doubt:** Los Angeles already offers [free neighborhood workshops and guides](https://ready.lacity.gov/), including one for apartment buildings. We'd need to show what's missing.
- **Watch for:** Safety steps must come from official sources. A fluent speaker must check every translation.
- **First step:** Compare the Los Angeles and Portland materials page by page.

### 2. Neighborhood radio mesh

A "mesh in a box" for sending short texts between neighbors when phones and internet are down. It would use low-cost LoRa radios (long range, low power) and existing [Meshtastic](https://meshtastic.org) software.

- **What we'd make:** a parts list, a basic antenna guide, a setup guide for beginners, printed message cards, and a plain list of limits. Later, an offline checker for unsafe settings.
- **Why:** the default channel uses a [publicly known key](https://d-central.tech/meshtastic-encryption/), so a radio with stock settings isn't private.
- **Main doubt:** Guides already exist, and a settings checker might too. We haven't looked closely.
- **Watch for:** Outsiders can still see traffic patterns, and a transmitter can be located. People must test the radios. Real keys and radio locations never go in a public repo.
- **First step:** Review existing beginner guides and look for a settings checker.

This could be the communications chapter of concept 1.

### 3. Private links between distant meshes

A small gateway that joins two radio networks over Tor or I2P, which hide where internet traffic comes from. It would use [Reticulum](https://reticulum.network/manual/Reticulum%20Manual.pdf), a different network system from Meshtastic.

- **Why:** Messages could stay encrypted between distant groups without either site learning the other's internet address. A [Chicago network](https://reticulum.world/) already offers Tor and I2P entry points next to its radio mesh.
- **Main doubt:** It's harder to set up, and [one person develops Reticulum](https://oeradio.at/en/reticulum-and-rnode-getting-started-encrypted-lora-mesh-join-in/).
- **Watch for:** This is not full anonymity. Radios can be located, a small network is a small crowd, and timing can link two ends. Web browsing over these radios is mostly impractical.
- **First step:** Write a one-page explanation of what it does and doesn't protect.

### 4. Offline dead drop box

A small plug-in Wi-Fi device with no internet connection. People leave locked files on it for someone else to collect later.

- **Why:** [PirateBox](https://en.wikipedia.org/wiki/PirateBox) did a version of this on TP-Link routers and closed in 2019. Our version would store only files that were encrypted before they reached the box, and delete them after a set time.
- **Main doubt:** [Butter Box](https://likebutter.app/) already offers offline sharing and encrypted chat on a Raspberry Pi. Adding to it may beat starting over.
- **Watch for:** A tampered box could serve a fake web page, so files should be locked in a separate trusted app. Start with a known group and an access code, because open drops attract malware and illegal files. Only place one where you have permission.
- **First step:** Try Butter Box and list what it lacks.

This is mainly a code project, so it has to wait until the plan allows code tasks.

### 5. Group decision playbook

Meeting formats, templates and chat norms that help unions, tenant groups and mutual aid groups make decisions together.

- **Why:** In a [study of 17 US union members](https://arxiv.org/pdf/2606.20375), nearly all said deciding things was harder online.
- **Main doubt:** The same study is wary of technical fixes. Organizers would need to help shape it.
- **First step:** Ask two or three organizers what goes wrong in their groups.

### 6. Worker co-op starter kit

Plain-language guides and templates for starting and running a worker-owned business.

- **Why:** One [profit-sharing template](https://institute.coop/resources/patronage-calculation-template) we found describes itself as simplified.
- **Main doubt:** Good guides already exist, and mistakes have legal and tax consequences. We'd need an expert reviewer.
- **First step:** List what existing co-op guides leave out.

### 7. Local landlord lookup

A way for Los Angeles tenants to see who owns their building and what else that owner holds.

- **Why:** Tenant group SAJE says [little public data is collected](https://www.saje.net/what-we-do/campaigns/who-owns-la/) on who owns rentals there.
- **Main doubt:** SAJE already runs a tool called OWN-IT!. This would also need code and outside data, and a mistake could wrongly accuse someone.
- **First step:** None unless SAJE or another tenant group asks for help.

### 8. City hall watch

A regular plain-language digest of what one Los Angeles council committee is about to decide, who it affects, and how to comment before the vote.

- **Why:** New documents keep arriving and few people have time to read them, which suits regular donated usage. Each claim can be checked against the source.
- **Main doubt:** Others already do much of this. [LA Council Watch](https://lacouncilwatch.org/) has AI summaries of council files by committee, [The Common](https://thecommonnews.com/newsletters/los-angeles) offers a weekly digest, and the city opened its own [tracking site with email alerts](https://statescoop.com/los-angeles-launches-website-to-make-city-council-proceedings-easier-to-follow/) in October 2026. We'd need a narrower gap, such as how to comment in time.
- **Watch for:** Runs have no internet access, so someone must add documents by hand. Collecting them automatically would need code and its own security review. Keep the wording neutral, and don't use it for anything urgent.
- **First step:** Follow the existing services for two weeks and note what they miss.

## More ideas

Shorter entries. All need a proper look before anyone votes on them.

### Communication and privacy

| # | Idea | Why | Main doubt |
|---|---|---|---|
| 9 | **"Who are you protecting against?"** A plain guide to which privacy tool fits which risk | Encryption hides what you say, but not always who you talk to, or when. People often expect more than a tool can give | [EFF](https://ssd.eff.org/) already covers much of this |
| 10 | **Combined neighborhood network.** Bluetooth nearby, radio between buildings, and phones or drop boxes that carry messages the rest of the way | Each covers a gap the others leave, and it can work with no internet. Joins ideas 2 and 4 | Only design notes fit now. The rest is code and hardware |

### Work and money

| # | Idea | Why | Main doubt |
|---|---|---|---|
| 11 | **Los Angeles union contract guide.** Explain and compare city workers' contracts | The city posts them as [separate documents with many amendments](https://cao.lacity.gov/content/MOUs/MOU.cfm). New York has [a searchable site](https://vitalcity-nyc.github.io/nyc-labor-contracts/methodology.html); we didn't find one here | Unions may already do this. It must quote the contract and send people to their union rep |
| 12 | **Worker buyout kits.** Trade-by-trade guides for workers taking over a business when the owner retires | In 2022, about [92% of small business exits were closures](https://olin.washu.edu/docs/research/silver-tsunami-ownership-transitions.pdf), not sales or handovers | Each deal is slow and personal. Needs legal review. Overlaps with 6 |
| 13 | **What injury reports say.** Sort employers' written accounts of workplace injuries by cause and industry | [OSHA publishes them](https://www.osha.gov/itadata), with case details starting from 2023 | Reports may contain personal details, so check before copying any. They show only what employers reported |
| 14 | **Retirement plan costs.** Show workers what their plan reports paying | [Millions of filings](https://www.form5500.org/tools/plan-lookup/) are public | Number work, which needs code. Some lookup sites exist |
| 15 | **Why alternative economies failed.** A comparable record of time banks, local currencies and co-ops | The lessons are scattered. One study found [coordinator burnout](https://www.ijccr.net/article/download/9299/9049/25273) ends many time banks | Many sources are copyrighted and can't be copied here |

### Local government

| # | Idea | Why | Main doubt |
|---|---|---|---|
| 16 | **Tenant rules tracker.** Explain what changed when rent and eviction rules are updated | Rules change often and are hard to read | We haven't checked who does this. Mistakes could hurt someone |
| 17 | **Utility rate watch.** Explain requests to raise power and gas prices, and how to object | Few people weigh in. One gas case drew [about 27 online comments](https://docs.cpuc.ca.gov/PublishedDocs/Efile/G000/M608/K773/608773973.PDF) | Long technical filings. Consumer groups already work on this |
| 18 | **City card spending review.** Check Los Angeles purchasing-card records for problems | The City Controller invited the public to dig into [the data](https://pcard.lacontroller.app/) in December 2026 | It names city workers, and our results are public. Leads should go privately to the Controller. A plain guide to the card rules would fit the plan |

### Knowledge and invention

| # | Idea | Why | Main doubt |
|---|---|---|---|
| 19 | **Forgotten inventions.** Turn useful expired patents into plain guides for homes and communities | Anyone can use an expired patent. The AI tools we found [rank them by commercial value](https://patenteer.io/) | Many never worked or leave out details. No pressure vessels, ammonia or fire at first |
| 20 | **Books nobody has translated** | [About 90% of Renaissance Latin](https://www.internetarchive.eu/2026/06/17/most-of-the-renaissance-has-never-been-read-source-library-is-opening-it/) has no modern translation. Source Library already lets people [lend their own Claude](https://github.com/Embassy-of-the-Free-Mind/sourcelibrary-v2/issues/6418) | Needs readers of the original language. Their notes stress having a person present, so read why |
| 21 | **Machine-checked math and physics** | Software checks each proof, which cuts review work. [Prove2Me](https://neurips.cc/virtual/2026/loc/atlanta/168467) takes help from anyone with an AI agent | It's code, and far from everyday use |
| 22 | **NASA's lessons learned.** Connect [public reports](https://llis.nasa.gov/) on what went wrong across missions | Shows which mistakes repeat, and what fixed them | Helps ordinary people least directly |
| 23 | **Finishing open-source machines** | Open Source Ecology's 50-machine set is [about a third done](https://wiki.opensourceecology.org/wiki/Open_Source_Ecology) | The missing part may be building and testing |

### Very ambitious

| # | Idea | Why | Main doubt |
|---|---|---|---|
| 24 | **Shadow city.** A full, costed plan for running Los Angeles as if residents owned it, updated each year | Makes a different way of running things concrete enough to argue with | Enormous. We haven't looked for earlier attempts |
| 25 | **Source code for the supermarket.** Open, tested recipes for everyday products | Any town or co-op could make its own. We found nothing that covers a whole store | People must test every recipe. Start with soap, not sunscreen |
| 26 | **Civilization, but tested.** Instructions for rebuilding technology, where a step counts only once someone has done it | [Maps of technology](https://github.com/pwyhack/tt) exist. Tested steps are rarer | Thousands of people and many years |

### Large public data

| # | Idea | Why | Main doubt |
|---|---|---|---|
| 27 | **Audits of public money.** Find repeat problems at cities, schools and nonprofits | One count found [35% of 2024 findings were repeats](https://www.grantguard.ai/audit-ready/common-single-audit-findings) | Large data. Reading a few by hand could fit now |
| 28 | **Health insurers' prices, or ocean sound recordings** | Public, huge and hard to use | Needs special software. Companies already work on the prices |
| 29 | **Space data:** SETI signals, Moon temperature maps, or NASA missions that were never built | Much of it is public. [Second Listen](https://github.com/BitQuilt/second-listen) already uses volunteers' AI on SETI data | Mostly needs code. Second Listen runs on volunteers' computers, which our rules don't allow. The unbuilt missions are text, but we haven't checked who covers them |

### Science for everyone

#### 30. Proven but unused: heat

A regular review of research on keeping homes and people cool or warm cheaply. Each entry says what was found, whether anyone has repeated it, who could use it, what it costs, why it isn't used, and what an ordinary person or building could do now.

- **Why:** This began as a review of all new science. New results are the least reliable, and AI is [poor at forecasting real impact](https://arxiv.org/html/2605.07208.pdf). Older, repeated findings that people overlook are a safer bet.
- **Main doubt:** We haven't checked who else does this. Someone in the group must be able to judge the work.
- **Watch for:** Use only papers whose license allows reposting. Avoid medical advice.
- **First step:** Look for similar projects, then write three sample entries.

If heat isn't the right field, the same format works for another one.

### Open research question

#### 32. Proving someone is a person, using only a map of who knows whom

Can a network of connections show that each account is a different real person, with no ID, face scan or central authority? This is called proof of personhood.

- **Why:** It would allow fair online voting and sharing without handing over personal data.
- **What's known:** A pure version looks impossible. An attacker can build a fake network with the same shape as the real one, and [no reputation system that treats everyone alike can resist fakes](https://www.researchgate.net/publication/228367243_Sybilproof_reputation_mechanisms). Known methods start from someone you trust, and work only while the attacker has [few links to honest people](https://www.cs.cornell.edu/lorenzo/papers/Alvisi13SoK.pdf).
- **The question worth asking:** What is the least you have to add? The current lead: small groups check themselves, groups check each other, and each group's total influence is capped so that adding fakes gains nothing.
- **Main doubt:** Researchers have worked on this for about 20 years. [BrightID](https://forum.brightid.org/t/aura-a-new-verification-for-brightid/393) tried it in practice and found that attackers talk honest users into connecting with them.
- **Watch for:** AI can write convincing proofs that are wrong. Give each run one narrow question, and have a separate run try to break the answer. Never use real people's connections as test data. Reading and mapping papers fits now; simulations and machine-checked proofs need code.
- **Done so far:** [A research summary](research/2026-12-29-proof-of-personhood.md) of what's proven, what already exists, and what looks open.
- **First step:** Read the closest earlier work it lists, then plan a small simulation.

### A different way to choose

#### 31. Friends' request board

Instead of one fixed goal, friends post things they'd like done, vote, and the donated runs work through the winners. Any idea on this page could be a post.

- **How it could work:** Requests are GitHub issues, and votes are thumbs-ups, one per person. Someone rewrites the winner as small tasks and a second person approves them. When the work is done, whoever asked says if it helped.
- **Why:** Every task starts with a real person who wants it. It needs no new software.
- **Main doubt:** Posting is easy and finishing is hard. The public [World Issue Tracker](https://worldissuetracker.com/stream) has a similar aim, but when we looked, nearly all its newest posts came from AI agents or automatic imports, with almost no replies. A small group that knows each other may do better.
- **Watch for:** Runs must never read the issues, because a post could carry hidden instructions. A person always writes the task. The board could be a private repo, but finished work in the project repo is public, so nobody should post anything personal.
- **Would need:** A change to [PLAN.md](../PLAN.md), which now says one shared goal at a time.
- **First step:** Ask three friends to each post one request, and see if any would make a good task.

## Set aside

| Idea | Why not |
|---|---|
| A new secure chat app | Signal is already strong, and a mistake could put people at real risk. Too much for a small group reviewing AI-written code |
| Bluetooth alone as a network | It breaks wherever there's a gap between people, and [apps already exist](https://en.wikipedia.org/wiki/BitChat) |
| A second global internet | Long-distance links cost too much. A local network that works during outages is realistic (idea 10) |
| Layoff tracking | A [free national tracker](https://boingboing.net/2026/05/29/site-tracks-significant-u-s-layoffs.html) with open code exists |
| Food pantry listings | Staying accurate takes constant phone calls |
| A repair manual library | [iFixit](https://www.ifixit.com/biomed) and others cover it well |
| Letting donated runs search the open web for ideas | Any page can carry hidden instructions. A person can do the searching in an ordinary chat instead |

## Adding an idea

Say what it is, why it matters and the main doubt. If the group likes it, add what to watch for and a first step. Leave out personal details, because this repo is public.
