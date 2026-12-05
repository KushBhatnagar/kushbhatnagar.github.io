---
title: "One company's problem, everyone's problem: two years of outages and the Fireworks breach"
date: 2026-11-13
draft: false
ShowToc: true
categories: ["research-notes"]
tags: ["cloud outages", "data breaches", "ai security"]
url: /research-notes/outages-and-fireworks-breach-one-failure-many-victims/
summary: "Two years of giant tech outages and a breach that exposed Notion users' AI chats share one lesson: you depend on companies you can't see."
description: "Are the big cloud outages connected? Two years of failures, the Fireworks AI breach that exposed Notion AI chats, and why one company's problem becomes yours."
source: "Microsoft races to address outage affecting users around the world"
source_url: https://www.washingtonpost.com/technology/2026/11/13/microsoft-races-address-outage-affecting-users-around-world/
researched: 2026-11-13
digest: "/tech-digest/2026-11-12/"
anthropic_disclosure: false
---

{{< research-label >}}

**Original stories:** [Microsoft races to address outage affecting users around the world](https://www.washingtonpost.com/technology/2026/11/13/microsoft-races-address-outage-affecting-users-around-world/) · The Washington Post · 13 Nov 2026, and [Fireworks AI security breach impacts Notion and their customers](https://www.notion.com/help/security-incident-involving-a-third-party-ai-vendor) · Notion · 12 Nov 2026 · ▲ 165 on [Hacker News](https://news.ycombinator.com/item?id=50437106)
**Research:** three research notes combined · 24 sources

This note has three parts: two years of giant outages, the Fireworks breach that exposed Notion users' AI chats, and what the two have in common. The comparison in Part 3 adds no new facts; it is the writer's reading, not a published finding.

## The single point
You depend on companies you never chose and often cannot see, and when one of them fails, the failure travels down the chain to you.

- **The outages:** The big outages were not caused by each other or by hackers, but most of them broke in the same way: one of a handful of giant companies made a small routine change, and it spread to everyone at once.
- **The breach:** Hackers broke into a cloud company, used it to reach an AI company called Fireworks, and came away with chat transcripts that some Notion users had typed into Notion's AI assistant.

## Part 1: Two years of giant tech outages

This is a cross-event explainer, not a single news story. It starts from the Microsoft 365 outage that began on 12 Nov 2026 and looks back at the major outages since mid-2024.

### What happened
The major outages, oldest first. CrowdStrike (July 2024) is a little outside the two-year window but is the reference point everyone uses.

| When | Who | What went wrong | How long |
|---|---|---|---|
| 19 Jul 2024 | CrowdStrike (security software on Windows PCs) | A routine content update had an undetected error and crashed about 8.5 million Windows machines | The bad update went out for 78 minutes; repairs took days |
| 12 Jun 2025 | Google Cloud | A policy change with blank fields hit new code that had no error handling, and the service crashed in every region | About 7.5 hours on Google's status page |
| 19–20 Oct 2025 | Amazon Web Services (AWS), Virginia region | Two automated programs that manage internet addresses clashed and wiped the address record for a core database | About 14.5 hours |
| 29 Oct 2025 | Microsoft Azure | An "unintentional configuration change" in its global traffic service, per coverage of Microsoft's account | About 9 hours |
| 18 Nov 2025 | Cloudflare | A database permission change doubled the size of a settings file, which crashed the software that reads it | About 5 hours 45 minutes |
| 7–8 May 2026 | AWS, Virginia region | A cooling failure in one data-center hall | About 21.5 hours to mostly recover |
| 20 Oct 2026 | Google Cloud, London | A "power event" in one zone. Revolut confirmed it was hit | Hours (full report pending) |
| 12 Nov 2026 onward | Microsoft 365 (Outlook, Teams, Copilot) | Servers lost capacity when the process that sets up secure connections was overwhelmed. No root cause yet | Into a second day as of 13 Nov |

Other 2026 incidents reported by an outage tracker, not checked against the providers' own reports:
- Azure, West US, 7–8 Feb: a transformer failure, then a fault that stopped the generators taking over.
- AWS in the UAE and Bahrain, from 1–2 March: physical damage to the facilities, still listed as open in late October. A second tracker links it to drone activity.
- Google Cloud in the Netherlands, 15–16 July: a brief voltage drop, a failed backup unit, then a cooling failure.

On the Microsoft outage specifically:
- It began at 16:17 UTC on 12 Nov (21:47 in India) and reached 74 countries in about an hour, going by Downdetector reports.
- Microsoft said servers it brought back "can become unresponsive again once they receive traffic."
- Microsoft is reverting a recent network change that lined up with the start of the trouble. It has not said that change was the cause.

### Is there a link?
**No direct link.** These were different companies and different faults, months apart. Nothing in any published report says one outage caused another.

**One real exception.** On 12 June 2025, Google Cloud's failure also took down parts of Cloudflare, because a Cloudflare storage service depended on Google Cloud. Coverage called it a three-step chain: Google, then Cloudflare, then the apps that rely on Cloudflare. So the giants do lean on each other in places.

**But there are shared patterns.** These are the writer's reading across the reports (not a published finding), backed where noted by one tracker's numbers:

- **None was an attack.** Cloudflare said outright that its outage was not caused "directly or indirectly" by a cyberattack. A Microsoft executive reportedly said there was "no indication" of one this week. AWS, Google and CrowdStrike all described internal faults.
- **Most started with the company's own routine work.** CrowdStrike pushed an update "as part of regular operations." Cloudflare changed a database permission. Google wrote a policy change. AWS's own automation tripped over itself. One tracker of 62 major outages since 2020 found 55% began with a change, a software bug or automation acting on bad input.
- **Small mistakes travel everywhere, fast.** The systems that let these companies update the whole world in minutes also spread a mistake in minutes. Cloudflare's bad file was re-sent across its network every five minutes. Google's bad policy reached every region at once.
- **Recovery takes far longer than the fault.** AWS fixed the original address problem in under three hours, yet customers were affected for more than fourteen. Its own report says one system fell into "congestive collapse" with "no established operational recovery procedure." Microsoft is seeing the same thing now: repaired servers fall over again when the waiting traffic rushes back.
- **The same few names keep appearing.** Every outage in the table belongs to Microsoft, Amazon, Google, Cloudflare or CrowdStrike.

**A second pattern in 2026.** The tracker says the most common cause shifted this year from bad changes to power and cooling failures, which made up 7 of 18 major outages. The AWS cooling failure in May and Google's London power event fit this. These are the slow ones: the tracker's typical power or cooling outage lasted about 22 hours, against about 5 hours for a bad change. The tracker does not explain the shift, and these sources don't either.

### The background you need
- Over the past fifteen years, most companies stopped running their own computers and began renting them from a few very large providers. This is cheaper and usually more reliable.
- The trade-off is that millions of businesses now share the same few foundations.
- Regulators have started to treat these providers like critical infrastructure. In July 2026 the UK placed AWS, Google Cloud, Microsoft and Oracle under direct oversight by its financial regulators, according to trade-press reports.
- The providers publish detailed reports after big failures, called post-mortems. These are the most reliable source on causes, though they are the company's own account.

## Part 2: The Fireworks AI breach and Notion's AI chats

### What happened
The break-in went through three companies in a row:

1. **An unnamed cloud provider.** On 23 Oct 2026, a cloud company that hosted some of Fireworks AI's research machines had a security incident. Fireworks has not named it.
2. **Fireworks AI.** On 24 Oct, the attackers used that foothold to reach Fireworks' development machines and ran what Fireworks calls "an unauthorized workload." Fireworks says it detected this the same day.
3. **Notion.** Notion paid Fireworks to run AI models for it. Some Notion customer data was sitting in Fireworks' systems and was in what the attackers reached.

What the attackers got from Fireworks, by its own 9 Nov update:
- Billing details for customers: addresses, invoices, payment history and balances. Fireworks says it does not store card numbers.
- For "a limited set of accounts": stored secrets (such as passwords for other services), datasets, and incomplete AI model files.

What was exposed from Notion, by its own advisory:
- Transcripts of chats with Notion AI that were being used for a feature called Insights. Insights shows a company's administrators how their staff use AI.
- Notion says fewer than 1% of its workspaces were affected.
- Notion says the chats were "unattributable" for the vast majority of affected workspaces. They were not labelled with who wrote them or which company they came from.
- Some chats contained passwords and access keys that users had pasted in. Notion found its own keys among them and cancelled those on 11 Nov. It reported other companies' keys to those companies on 12 Nov.

How Notion found out, in its own timeline:
- **2 Nov:** Fireworks told Notion a small set of data had been accessed, and that it was only made-up test data.
- **3 Nov:** Notion disconnected from Fireworks.
- **4 Nov:** Notion deleted all its data from Fireworks' systems.
- **6 Nov:** Fireworks said real customer data may have been accessed after all.
- **8 Nov:** Fireworks confirmed the final set of affected data.
- **9 Nov:** Notion contacted affected customers.

This was Fireworks' second incident in a month. On 6 Oct it found that someone had used internal Fireworks credentials to read secrets in some customer accounts. At the time it said it had found no evidence that customer models or datasets were accessed.

### The background you need
- **Notion** makes a popular note-taking and team workspace app with a built-in AI assistant.
- **Fireworks AI** is not a consumer brand. It rents out computing power and software so other companies can run AI models without owning the hardware. TechCrunch says it claims tens of thousands of customers, among them the coding tool Cursor and the legal-AI firm Harvey. Neither is reported to have confirmed being affected.
- Notion used Fireworks for two jobs: sorting chats into categories for the Insights feature, and running some freely available AI models inside its product.
- Fireworks links the attackers to a group that steals access to AI models and resells it, a scheme known as "LLMJacking." That suggests the chat transcripts may not have been the main target.
- Fireworks has brought in Palo Alto Networks' Unit 42 team to investigate and has told law enforcement.

## Part 3: What the two have in common

### The same shape, twice
Both stories are chains. Each link trusted the one before it.

**The outage chain (Microsoft 365, 12–13 Nov 2026)**
- Something went wrong inside Microsoft's own systems. The root cause is not yet confirmed.
- Outlook, Teams and Copilot stopped working in 74 countries within about an hour, going by Downdetector reports.
- Companies and some government offices could not work, though nothing of theirs was broken.

**The breach chain (Fireworks AI, Oct–Nov 2026)**
- An unnamed cloud provider was broken into on 23 Oct.
- The attackers used it to reach Fireworks AI the next day.
- Notion's customer data was stored at Fireworks, so Notion AI chat transcripts were exposed.
- Notion's users found out on 9 Nov. Most had never heard of Fireworks.

In both, the person hurt at the end did nothing wrong and had no say in the link that broke.

The evidence that this is a pattern runs through Part 1: the same five companies behind every major outage, the giants depending on each other (Google Cloud taking down parts of Cloudflare), CrowdStrike's 78-minute update crashing millions of machines, backups that sit on the same provider, and UK regulators placing the biggest providers under oversight. The breach adds one more point:

- **The chain can be longer than anyone at the end knows.** The Fireworks breach started one level further back than Fireworks itself, at its cloud provider.

### One way to picture it
Think of a row of shops that all get electricity through one transformer on the street. Each shop can lock its own door and keep its own accounts in order, but if the transformer fails, every shop goes dark together.

Where the picture stops working: you can see a transformer. These dependencies are mostly invisible. A Notion user has no way to see Fireworks, and Fireworks' customers could not see its cloud provider.

### Where the two stories differ
The link is real, but the two are not the same kind of event. A fair comparison should say so.

| | Outages | Fireworks breach |
|---|---|---|
| What was lost | Access. Services stopped working | Privacy. Data was copied by outsiders |
| Cause | Mostly accidents: the provider's own change, automation, or power and cooling failure | A deliberate attack |
| How you find out | At once. Your email stops | Late. Notion's users were told 16 days after the break-in |
| Can it be undone | Yes. Service comes back | No. Exposed data stays exposed |
| Scale | Tens of millions of people | Under 1% of Notion workspaces, by Notion's count |

So an outage is loud, wide and temporary. A breach through a supplier is quiet, narrower and permanent.

## Why it matters to ordinary people
- When one of these companies stumbles, people cannot send email, pay by card, check in for a flight or reach a hospital system, even if their own employer did nothing wrong.
- Backup plans often sit on the same company. One insurance commentary this week pointed out that "switch to Teams if Outlook fails" is no backup when both run on Microsoft.
- Most of the cost is not insured. For CrowdStrike, the insurer-modelling firm Parametrix estimated $5.4 billion in direct losses to large US companies, with only 10–20% covered. For every $100 lost, companies could expect $10–20 back.
- Nobody has measured the effect on workers. There is no published count of lost working hours for any of these outages.
- You can be exposed by a company you never chose. Notion's users signed up for Notion. Most would not know that Fireworks, or the cloud provider behind Fireworks, was involved at all.
- Anything typed into an AI chat can end up stored somewhere else. If you pasted a password or an access key into Notion AI, Notion's advice is to change it.
- "Not labelled with your name" is not the same as anonymous. A chat that mentions your company, your project or your colleagues can identify you from its content alone.
- If Notion has not contacted your workspace, it says no action is needed for now. Affected workspaces can review their exposed data inside Notion.
- Your employer's reliability and your privacy both rest on companies whose names you may never see.
- A company saying "our systems were not breached" or "the fault was not ours" can be true and still leave you affected.
- Useful questions to ask of any service you rely on: who else handles my data, and what still works if they stop?

## Key terms, simply explained
- **Cloud provider:** a company that rents out computers, storage and software over the internet. It is like a business renting space in a huge shared kitchen instead of building its own. If the kitchen's gas supply fails, every restaurant using it stops cooking. The analogy stops working in one way: cloud providers have many kitchens in many cities, and the worst outages happen when something they all share fails.
- **Configuration change:** an adjustment to a system's settings, not a new program. These are made many times a day and are normally harmless.
- **DNS:** the internet's phone book. It turns a name like a website address into the number computers use to find each other. In the AWS outage, the phone-book entry for a key database went blank.
- **Region and zone:** a region is a provider's cluster of data centers in one area, such as Virginia or London. A zone is one part of that cluster.
- **Cascade:** a failure in one system that knocks over others which depend on it.
- **Post-mortem:** the provider's written account of what failed, why, and what it will change.
- **Single point of failure:** one part that, if it breaks, takes everything else down with it.
- **Vendor (or third party):** a company that another company hires to do part of its work. Notion is your vendor; Fireworks is Notion's vendor.
- **Supply-chain breach:** an attack that reaches a company through one of its suppliers. Think of a restaurant with a good lock on its own door, whose food is tampered with at the wholesaler's warehouse. Here the chain had an extra link: the wholesaler's own storage landlord was the one broken into first.
- **Inference provider:** a company that runs AI models for others and returns the answers. Fireworks is one.
- **Zero data retention (ZDR):** a promise that a provider processes your data and does not keep it afterwards.
- **API key:** a long secret code that lets one piece of software log in to another. It works like a password, so anyone holding it can act as you.
- **Model weights:** the file of numbers that makes up a trained AI model. For a company that has trained its own model, this is valuable property.
- **Dataset:** a stored collection of data, here used for training models or processing many items in one batch.
- **Open-weight model:** an AI model whose weights are published for anyone to download and run.

## What's confirmed vs. what's claimed

### The outages
- ✅ Confirmed: the causes of the CrowdStrike, AWS (Oct 2025), Cloudflare (Nov 2025) and Google Cloud (June 2025) outages. Each comes from the company's own published report.
- ✅ Confirmed: the Microsoft 365 outage began on 12 Nov 2026, hit Outlook, Teams and Copilot worldwide, and was not fully fixed on 13 Nov.
- 🗣️ Claimed: Microsoft says there is no sign of an attack. That is its own assessment, reported second-hand.
- 🗣️ Claimed: the 55% figure and the 2026 shift to power and cooling come from Control Plane, a company that sells cloud software. It says 50 of its 62 entries rest on official post-mortems, but it chose which outages count as "major."
- 🗣️ Claimed: the $5.4 billion CrowdStrike loss is a model estimate by Parametrix covering large US companies only. Loss estimates for the AWS outage range from tens of millions (insured losses) to $500–650 million (US company losses), depending on who is counting and what.
- 🗣️ Claimed: a tracker says the London outage involved one power feed down for maintenance, a fault on the other, and a generator controller that was set up wrongly. Google's status page says only "power event."
- ❓ Unclear: the root cause of the Microsoft outage. The network change is a suspect, not a finding.
- ❓ Unclear: whether HSBC and Lloyds problems on 20 Oct were caused by the Google outage. Only Revolut confirmed it.
- ❓ Unclear: whether outages are truly becoming more frequent. The tracker counts 16 in 2025 and 18 so far in 2026, against 7 in 2024, but warns its counts are "a floor, not a precise trend." The Uptime Institute, which surveys data-center operators, says outages per site have fallen for five years running while getting more expensive.
- ❓ Unclear: the cost of the Cloudflare, Google and Microsoft outages. No published estimate was found.

### The Fireworks breach
- ✅ Confirmed: Fireworks was breached twice, on 6 Oct and 24 Oct 2026. Both come from its own bulletins.
- ✅ Confirmed: Notion AI chat transcripts were in the exposed data, and some contained passwords and keys. This is from Notion's advisory.
- ✅ Confirmed: Fireworks' first statement was wrong on scope. In October it said it had found no access to customer models or datasets. On 9 Nov it said datasets and incomplete models were affected for some accounts.
- 🗣️ Claimed: "fewer than 1% of workspaces." This is Notion's figure and has not been independently checked. BleepingComputer wrote it as under 1% of users and TechCrunch as around 1% of customers, which are not the same thing.
- 🗣️ Claimed: the chats are "unattributable." This is Notion's description. One Hacker News commenter who says their organisation was affected reported that Notion could tie the chats to named members in their case.
- 🗣️ Claimed: the attackers are a financially motivated group reselling AI access. This is Fireworks' assessment. Fireworks has not named the group.
- 🗣️ Claimed: a person familiar with the matter told Bloomberg that tens of thousands of files were taken, some with customer data. Fireworks' bulletin does not give a figure. This was seen only through search summaries of the report.
- ❓ Unclear: why stored transcripts existed at all. Notion says Fireworks had "contractually committed to zero data retention" for its data. Fireworks says its zero-retention products were not affected, and that the breach hit stored datasets. Hacker News commenters guess that Notion uploaded chats as a stored dataset for batch processing, which would sit outside the no-retention promise. Neither company has explained this.
- ❓ Unclear: which cloud provider was breached first, and how.
- ❓ Unclear: how many Fireworks customers were affected in total, and which ones besides Notion.
- ❓ Unclear: one date. Notion's advisory says it deleted its data from Fireworks on 4 Nov. BleepingComputer and TechCrunch say 3 Nov.

### The comparison
- ✅ Solid: the facts of each chain, taken from the companies' own reports (Notion, Fireworks, AWS, Cloudflare, CrowdStrike, Google).
- ✅ Solid: none of the major outages with a published cause was an attack, and the Fireworks incident was one.
- 🗣️ Interpretation (the writer's, not a published finding): that these are two faces of one problem. No study found makes this exact comparison.
- ❓ Open: whether the answer is to spread across more providers. Some argue big providers are still safer than running your own systems, and that using several adds cost and new ways to fail.

## Different views

### On cloud concentration
- **Concentration is the problem.** Critics, including some competition scholars, argue that too much of the economy sits on too few providers, and that regulators should push for more diversity or tougher resilience rules.
- **Concentration also protects.** Others point out that big providers defend against everyday attacks and hardware failures far better than most companies could alone. A firm running its own servers would likely have more outages, just smaller and less visible.
- **Spread across providers.** Control Plane and many consultants recommend using more than one provider. Note that Control Plane sells a product for doing this.
- **That is harder than it sounds.** Running on two providers costs more and adds complexity, which is itself a source of failure. The June 2025 chain also shows that providers can depend on each other behind the scenes.

### On the breach
- **Notion's position:** this "was not a breach of our systems." It cut off the vendor within a day of the first warning, deleted its data, switched off the Insights feature, and gave affected customers the exposed data to review. One affected commenter on Hacker News called getting the raw data with the first notice rare.
- **Critics of Notion:** commenters on Hacker News called the "unattributable" wording misleading and the response "a huge cop-out," since customers trusted Notion with the data, not Fireworks. Some administrators said the tool for checking which staff were affected was hard to use.
- **Critics of Fireworks:** it first told Notion the data was only test data, and told the public no datasets were touched. Both turned out to be wrong. Two commenters said they were affected and had received little or no direct notice from Fireworks. These are individual accounts that couldn't be verified.
- **On the advice to change passwords:** some say anything pasted into an AI chat should always be treated as exposed. Others say this shifts blame to users, and that companies should block secrets from reaching AI tools in the first place.

## What to watch next
- Microsoft's post-incident report, which should name the root cause and say whether the network change was responsible.
- Google's full report on the London power event.
- Any loss estimates for the Microsoft outage from Parametrix or CyberCube, which usually appear within a week or two.
- Whether UK regulators use their new powers over Microsoft after this outage.
- Whether power and cooling failures keep rising in 2027, and whether anyone explains why.
- Whether Fireworks names the cloud provider and publishes a full account from the Unit 42 investigation.
- Whether other Fireworks customers disclose that they were affected.
- Whether Notion or Fireworks explains how stored chats squared with the zero-retention commitment.
- Whether Notion brings back the Insights feature, and with which provider.
- Whether regulators or customers take action. Data-protection rules in several countries require prompt notice of breaches.

## Sources
1. [Microsoft races to address outage affecting users around the world](https://www.washingtonpost.com/technology/2026/11/13/microsoft-races-address-outage-affecting-users-around-world/) — The Washington Post, 13 Nov 2026. Scope and status of the Microsoft outage.
2. [Live updates: Microsoft scrambles to fix major outage](https://www.nbcnews.com/tech/tech-news/live-blog/microsoft-outage-outlook-teams-updates-fix-rcna609118) — NBC News, 13 Nov 2026. Microsoft's statements on servers failing again under traffic.
3. [Microsoft 365 Outage Disrupts Outlook, Exchange Online and Teams](https://www.securityweek.com/microsoft-365-outage-disrupts-outlook-exchange-online-and-teams/) — SecurityWeek, Nov 2026. Affected services and timeline.
4. [Microsoft 365 Outage Investigation: Secure Connection Overload and Network Rollback](https://windowsforum.com/news/microsoft-365-outage-investigation-secure-connection-overload-and-network-rollback.452133/) — WindowsForum, Nov 2026. The suspected network change and the caution that it is not a confirmed cause.
5. [Microsoft email, Teams goes out globally puts cloud concentration risk back on brokers' radar](https://www.insurancebusinessmag.com/asia/news/breaking-news/microsoft-email-teams-goes-out-globally-puts-cloud-concentration-risk-back-on-brokers-radar-597216.aspx) — Insurance Business, Nov 2026. The point about backups on the same provider.
6. [Falcon Content Update Preliminary Post Incident Report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/) — CrowdStrike, 24 Jul 2024. Primary account of the cause and the 78-minute window.
7. [CrowdStrike outage cost Fortune 500 companies $5.4B](https://www.cybersecuritydive.com/news/crowdstrike-cost-fortune-500-losses-cyber-insurance/722396/) — Cybersecurity Dive, Jul 2024. Parametrix loss and insurance estimates.
8. [Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia Region](https://aws.amazon.com/message/101925/) — AWS, Oct 2025. Primary account of the cause and the slow recovery.
9. [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/) — Cloudflare, Nov 2025. Primary account, including the statement that it was not an attack.
10. [Google Cloud incident report, 12 June 2025](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW) — Google Cloud, Jun 2025. Cause and duration, read through search summaries, not in full.
11. [The top internet outages of 2025](https://www.thousandeyes.com/blog/the-top-internet-outages-of-2025-analyses-and-takeaways) — Cisco ThousandEyes, 2025. The Azure Front Door outage and the Google-to-Cloudflare chain.
12. [Google Cloud's London zones takes a nap](https://www.theregister.com/paas-and-iaas/2026/10/20/google-clouds-london-zones-takes-a-nap-multiple-services-disrupted/5304084) — The Register, 20 Oct 2026. Start time and affected services in London.
13. [Google Cloud outage hits Revolut, Lloyds and HSBC](https://cybernews.com/tech/google-cloud-outage-revolut-hsbc-lloyds/) — Cybernews, Oct 2026. Which firms confirmed they were affected.
14. [The 2026 Cloud Outage Report: What 62 Major Outages Reveal](https://controlplane.com/blog/post/cloud-outage-report-2026) — Control Plane (vendor), 26 Oct 2026. Cause breakdown, durations and year-by-year counts.
15. [Uptime Announces Annual Outage Analysis Report 2026](https://www.businesswire.com/news/home/20260513289344/en/Uptime-Announces-Annual-Outage-Analysis-Report-2026) — Uptime Institute, May 2026. Outages per site falling, costs rising.
16. [UK Puts AWS, Azure, Google Cloud, and Oracle Under Direct Financial Oversight](https://www.techrepublic.com/article/news-cloud-oversight-banks-emea-uk/) — TechRepublic, Jul 2026. The UK critical-third-party designation.
17. [Fireworks AI incident (security advisory)](https://www.notion.com/security/advisories/security-incident-involving-a-third-party-ai-vendor) — Notion, 12 Nov 2026. Primary account: timeline, what was exposed, the under-1% figure, steps taken.
18. [Update on October 2026 security incident](https://fireworks.ai/security/bulletins/october-2026-security-incident-update) — Fireworks AI, 9 Nov 2026. Primary account of the second breach, what was taken, and the suspected attackers.
19. [Fireworks October 2026 security incident](https://fireworks.ai/security/bulletins/october-2026-security-incident) — Fireworks AI, 9–10 Oct 2026. The first breach and the original statement that no datasets were accessed.
20. [Notion says Fireworks breach exposed customer AI chat transcripts](https://www.bleepingcomputer.com/news/security/notion-says-fireworks-breach-exposed-customer-ai-chat-transcripts/) — BleepingComputer, 11 Nov 2026. The zero-retention commitment and what Insights does.
21. [Cyberattack on Fireworks AI allowed hackers to access Notion customers' chat transcripts](https://techcrunch.com/2026/11/12/cyberattack-on-fireworks-ai-allowed-hackers-to-access-notion-customers-chat-transcripts/) — TechCrunch, 12 Nov 2026. Fireworks' other customers and the "second breach in as many months" framing.
22. [Fireworks AI Confirms Wider Breach Affecting Customer Datasets, Model Weights and Notion AI Chats](https://thehackernews.com/2026/11/fireworks-ai-breach-widens-to-expose.html) — The Hacker News, Nov 2026. How Fireworks' disclosure widened. Read through search summaries.
23. [Nvidia-Backed Fireworks AI Notifies Customers of Its Second Hack in Weeks](https://www.claimsjournal.com/news/national/2026/11/10/341221.htm) — Claims Journal (Bloomberg report), 10 Nov 2026. The "tens of thousands of files" claim. Read through search summaries.
24. [Hacker News discussion](https://news.ycombinator.com/item?id=50437106) — Nov 2026. Criticism of both companies and accounts from people who say they were affected.
