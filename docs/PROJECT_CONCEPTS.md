# Project concepts

Updated 2026-12-29. Ideas for what the group's donated usage could work on. **Nothing here has been chosen.** Friends pick the goal together in [issue #1](https://github.com/ral325/Pliny-Compute/issues/1).

These came from a quick web scan, mostly search summaries. Check the sources before relying on them.

## What makes a good first goal

- Real people need it, and we can say who.
- Nothing good already covers it.
- It's text, splits into small tasks, and uses sources we can put in a public repo.
- Someone in the group can tell whether the work is right.

**Code tasks are out of scope at first** ([PLAN.md](../PLAN.md#out-of-scope)). Ideas that need code are still listed, with the parts that could start as text.

## At a glance

| # | Concept | Fits the current plan? |
|---|---|---|
| 1 | Neighborhood resilience kit | Yes |
| 2 | Neighborhood radio mesh | Guides yes, settings checker no |
| 3 | Private links between distant meshes | Guides only |
| 4 | Offline dead drop box | Design notes only |
| 5 | Group decision playbook | Yes |
| 6 | Worker co-op starter kit | Yes, if we find an expert reviewer |
| 7 | Local landlord lookup | No |
| 8 | City hall watch | Yes, if people add the documents by hand |

## Concepts

### 1. Neighborhood resilience kit

A free, printable, translatable plan that helps a block or apartment building look after itself in the days after a disaster.

- **Why:** Washington State [discontinued its Map Your Neighborhood workbooks](https://mil.wa.gov/MYN) in 2021. Portland [replaced them](https://volunteerpdx.net/index.php/Community_Education_Curricula), citing copyright, poor home printing, dated ideas and little beyond English.
- **Main doubt:** Los Angeles already offers [free neighborhood workshops and guides](https://ready.lacity.gov/), including one for apartment buildings. We'd need to show what's missing.
- **Watch for:** Safety steps must come from official sources.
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

## Set aside

**A new secure chat app.** Signal is already strong, and a mistake could put people at real risk. That's too much for a small group reviewing AI-written code.

## Adding an idea

Copy the format above: what it is, why, the main doubt, what to watch for, and the first step. Leave out personal details, because this repo is public.
