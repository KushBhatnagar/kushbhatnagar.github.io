---
title: "Why Nvidia and SpaceX want to put data centres in space"
date: 2026-12-05
draft: false
ShowToc: true
categories: ["research-notes"]
tags: ["ai infrastructure", "data centres", "space"]
url: /research-notes/data-centres-in-space-nvidia-spacex/
summary: "Nvidia and SpaceX plan to put AI computers on satellites. What's confirmed, what's claimed, and why skeptics doubt it."
description: "Data centres in space, explained: Nvidia and SpaceX's Kyber Galaxy plan, why orbit appeals for AI, and the cooling, cost and debris problems skeptics raise."
source: "Nvidia partners with SpaceX to launch datacenters into space"
source_url: https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880
researched: 2026-12-05
digest: /tech-digest/2026-12-03/
anthropic_disclosure: true
---

{{< research-label >}}

**Original story:** [Nvidia partners with SpaceX to launch datacenters into space](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) · The Next Platform (Jeff Burt) · 2 Dec 2026 · ▲ 545 on [Hacker News](https://news.ycombinator.com/item?id=50730556) (1,564 comments) · 20 sources

**How to read the marks:** ✅ the source was read in full · ⚠️ seen only through search summaries, so check
before quoting · 🗣️ claimed · ❓ unclear.

## In one line
Nvidia and SpaceX plan to put AI computers on satellites, where sunlight is plentiful and no neighbours can object, but nobody has shown it can work cheaply or at a large scale.

## What happened
- **The announcement ✅:** on 1–2 December 2026, Nvidia unveiled a computer system called Kyber Galaxy, designed with SpaceX [1].
  - **Hardware:** a rack, or cabinet of computer equipment, with 72 Nvidia Rubin GPUs (the chips that run AI) and 32 Vera CPUs (general-purpose processors).
  - **Size:** about one-third the size of Nvidia's standard rack, with the same amount of computing power packed in.
  - **Launch:** due in 2027 on SpaceX's solar-powered "Starmind" satellites.
- **The new platform ✅:** Nvidia also launched a "Space Computing" platform, which combines the hardware, software and AI models [1][2].
- **The reason Nvidia gave ✅:** Nvidia's Ian Buck described the appeal as "unlimited solar power and unlimited room to scale" [1].
- **Uses, as described by Nvidia ✅:**
  - **AI for Earth:** extra AI capacity for customers on the ground.
  - **Satellite data:** processing satellite data where it's collected, so results arrive in "minutes instead of hours". Examples include wildfires, climate monitoring and emergency response [1][2].
- **Division of work ✅:** Nvidia's own page says partners supply the spacecraft, solar panels, cooling, communications and launch. Nvidia supplies the computing systems [2].
- **Regulator approval ✅:** a month earlier, the US communications regulator, the Federal Communications Commission (FCC), approved SpaceX's plan for up to one million AI data-centre satellites. The first launch deadline is 2033, and the full deadline is 2040 [1].
- **A correction to [Digital Dhaba's 3 Dec issue](/tech-digest/2026-12-03/) ✅:** the issue says the plan was "pitched as relief from local opposition to terrestrial datacenters". The source article mentions growing local opposition as background, but doesn't quote Nvidia or SpaceX giving that reason [1].

## Why it matters to ordinary people
- **Rising costs:** AI needs a lot of electricity. In many places, people worry new data centres will raise power bills and use local water and land.
- **Shared costs:** moving computers to orbit shifts some costs to shared spaces. They include crowded orbits and a brighter night sky for astronomers [17].
- **Faster disaster data:** satellite images processed in orbit could reach emergency teams faster [1].
- **Risk for investors:** many people now hold shares in companies betting on this idea, including SpaceX. SpaceX itself has warned that it may not pay off [9].

## The background you need
- **Local opposition to data centres is growing ⚠️:**
  - **Biggest quarter on record:** Data Center Watch, a project run by an AI company, counted about **$130 billion** of US projects blocked or delayed in January–March 2026. That was the largest total for a single quarter in its records [15].
  - **Trackers disagree:** other trackers count differently, so totals vary [15].
- **SpaceX and xAI ⚠️:** in early February 2026, SpaceX took over xAI, Elon Musk's AI company. Coverage linked the deal to plans for AI in space [11].
- **SpaceX's investor warning ⚠️:** in April, Reuters reported that SpaceX's pre-listing filing said orbital AI computing uses "unproven technologies" and "may not achieve commercial viability" [9]. Its later public filing reportedly said it needs far more AI chips than are available [10].
- **SpaceX's stock market listing ⚠️:** SpaceX listed its shares in June. One summary says it raised about $75 billion, but reports give different valuations [12].
- **Starcloud ⚠️:** this startup has run an Nvidia H100 chip on a satellite since November 2025. It says it trained a small AI model there, which is the company's own claim [16].
- **Google's Project Suncatcher:**
  - **The plan ✅:** in November 2025, Google described a research project to put its own AI chips on solar-powered satellites, with two test satellites built with Planet [3].
  - **Launch date ⚠️:** The Next Platform says a prototype launched in October 2026 [1], but that couldn't be confirmed with Google.
- **Others in the race ✅:** Microsoft, Amazon and Blue Origin are also exploring orbital computing, according to The Next Platform [1].

## Key terms, simply explained
- **Data centre:** a building full of computers that run websites and AI. It's like a power-hungry factory for computing.
- **GPU:** the chip that does most AI work.
- **Rack:** a cabinet of computer equipment in a data centre.
- **Orbit:** the path a satellite takes around Earth.
  - **Sun-synchronous orbit:** an orbit that follows the line where day turns to night, so satellites stay in almost constant sunlight [3].
- **Radiative cooling:** getting rid of heat by giving it off from large panels, called radiators. In space, this is the only way to cool, because there's no air to carry heat away.
- **Launch cost:** the price of sending one kilogram into orbit. It decides whether any of this is affordable.

## What's confirmed vs. what's claimed
- ✅ **Confirmed:**
  - Nvidia announced Kyber Galaxy and its Space Computing platform, with launch planned for 2027 [1][2].
  - The FCC approved SpaceX's satellite plan, with a first launch deadline of 2033 [1].
  - Google has published its own research and cost estimate [3].
- 🗣️ **Claimed:**
  - Nvidia says space offers "unlimited" solar power and room to grow [1].
  - Google says a solar panel can be up to 8 times more productive in the right orbit than on Earth [3].
  - Starcloud says it trained a small AI model in orbit [16].
- ❓ **Unclear:**
  - **Prototype:** whether Google's test satellite has launched [1][3].
  - **Revenue:** whether SpaceX will ever earn money from orbital computing. Its own filings say it may not [9].
  - **Anthropic's deal:** whether Anthropic's reported deal with SpaceX includes orbital capacity. Reports suggest it's for a ground-based data centre in Memphis, with only interest in orbit [13][14].
    - One source claims it does cover orbital capacity, but couldn't be checked.

## Different views
- **Supporters:**
  - **Power:** sunlight in orbit is almost constant, so panels produce power nearly all the time [3].
  - **Opposition:** there are no zoning fights or local objections.
  - **Satellite data:** processing it in orbit saves time [1].
  - **Physics:** Google concludes the idea isn't ruled out by "fundamental physics or insurmountable economic barriers" [3].
- **Skeptics:**
  - **Cooling:** a vacuum keeps heat in, so large radiators are needed. Google lists heat management as an unsolved challenge [3]. The US Government Accountability Office (GAO) reportedly calls cooling at this scale unproven ⚠️ [17][18].
  - **Cost:** the Boston Consulting Group (BCG) says orbital data centres will cost up to 3 times more than ones on Earth, falling to about 1.5 times over a decade. It says they should complement Earth-based ones, not replace them [1].
  - **Wood Mackenzie ⚠️:** this energy research firm estimates a 1-gigawatt orbital facility would cost about $170 billion. That's more than three times a ground-based equivalent [17].
  - **Repairs and upgrades:** broken parts in orbit can't easily be fixed. *Writer's note (not from a source):* AI chips usually become outdated within a few years.
  - **Debris and astronomy ⚠️:** critics say up to a million satellites would add collision risk and interfere with astronomy [17][19].
  - **Disclosure:** SpaceX's own filing told investors the plan may not be commercially viable [9].

## What to watch next
- **Google:** whether its test satellites run AI chips successfully, and what it reports [3].
- **2027 launches:** whether Kyber Galaxy and the first Starmind satellites launch as planned in 2027 [1].
- **Launch prices:** Google's estimate needs prices to fall below $200 per kg by the mid-2030s [3].
- **Customers:** whether any company signs a public contract for computing capacity in orbit, not just interest.
- **Opposition and rules:** whether local opposition keeps growing, and whether satellite approvals face more debris and astronomy rules.

## Sources
1. [Nvidia partners with SpaceX to launch datacenters into space](https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880) — Jeff Burt, The Next Platform, 2 Dec 2026. ✅ Read. Covers the announcement, hardware, timeline, reasons, uses, FCC approval, BCG and GAO points, and other companies in the race.
2. [Space Computing: On-Orbit AI & Accelerated Computing](https://www.nvidia.com/en-us/edge-computing/space-computing/) — Nvidia, Dec 2026. ✅ Read. Covers the platform's uses, partners and who supplies what.
3. [Exploring a space-based, scalable AI infrastructure system design](https://research.google/blog/exploring-a-space-based-scalable-ai-infrastructure-system-design/) — Travis Beals, Google Research, 4 Nov 2025. ✅ Read. Covers the solar power gain, $200/kg threshold, prototype plan and challenges Google lists.
4. [Google launches TPU-equipped satellites in 2027](https://siliconangle.com/2025/11/04/google-launch-tpu-equipped-satellites-2027/) — SiliconANGLE, 4 Nov 2025. ⚠️ Search summary. Gives today's launch price of about $1,500 per kg.
5. [Nvidia and SpaceX collaborate on orbital data center compute platform](https://www.datacenterdynamics.com/en/news/nvidia-and-spacex-collaborate-on-orbital-data-center-compute-platform-dubbed-space-computing/) — Data Center Dynamics, Dec 2026. ⚠️ Search summary; the site blocked automated access.
6. [Nvidia is taking its AI data centers to space with SpaceX](https://www.tweaktown.com/news/115037/nvidia-is-taking-its-ai-data-centers-to-space-with-spacex-starting-with-72-rubin-gpus-in-orbit/index.html) — TweakTown, Dec 2026. ⚠️ Search summary; the site blocked automated access. Its reported weight, cooling and lender details aren't used here.
7. [Nvidia and SpaceX unveil Kyber Galaxy](https://www.forbes.com/sites/jonmarkman/2026/12/02/nvidia--spacex-unveil-kyber-galaxy-to-put-72-rubin-gpus-in-orbit/) — Forbes, 2 Dec 2026. ⚠️ Search summary. Suggests Nvidia wants to become the standard for computing in orbit.
8. [SpaceX codesigns Nvidia's Kyber Galaxy](https://datacentremagazine.com/news/spacex-codesigns-nvidia-kyber-galaxy-orbital-data-centre) — Data Centre Magazine, Dec 2026. ⚠️ Search summary. Covers the shared design for other space companies.
9. [SpaceX says unproven AI space data centers may not be commercially viable](https://thestar.com.my/tech/tech-news/2026/04/22/exclusive-spacex-says-unproven-ai-space-data-centers-may-not-be-commercially-viable-filing-shows) — Reuters, via The Star, 22 Apr 2026. ⚠️ Search summary. Covers SpaceX's risk warning.
10. [SpaceX admits it can't find enough chips for orbital AI](https://www.tomshardware.com/tech-industry/artificial-intelligence/spacex-admits-it-cant-find-enough-chips-for-orbital-ai-yet-requires-significantly-more-than-are-currently-available-to-us-firms-risk-factors-in-ipo-paperwork-also-says-ambitious-terafab-project-may-not-be-successful) — Tom's Hardware, 2026. ⚠️ Search summary. Covers the chip shortage in SpaceX's filing.
11. [Elon Musk's SpaceX has acquired his AI company, xAI](https://www.engadget.com/ai/elon-musks-spacex-has-acquired-his-ai-company-xai-221617040.html) — Engadget, Feb 2026. ⚠️ Search summary of several outlets.
12. [SpaceX IPO: Musk's firm set to launch first orbital data center satellites in 2027](https://www.datacenterdynamics.com/en/news/spacex-ipo-musks-firm-set-to-launch-first-orbital-data-center-ai1-satellites-in-2027-will-put-compute-on-starlink-craft/) — Data Center Dynamics, 2026. ⚠️ Search summary; the site blocked automated access. Reports differ on the listing figures.
13. [SpaceX orbital data center: status and filings](https://spacenexus.us/orbital-data-centers/spacex-orbital-compute) — SpaceNexus, 2026. ⚠️ Search summary. Reports Anthropic's deal as ground-based, with only interest in orbit.
14. [SpaceX orbital compute: selling capacity before the satellites fly](https://bytevyte.com/spacex-orbital-compute-selling-capacity-before-the-satellites-fly/) — ByteVyte, 2026. ⚠️ Search summary. Covers how SpaceX is selling capacity before launch.
15. [Grassroots opposition blocked $130 billion in US data center projects in Q1 2026](https://thenextweb.com/news/data-center-opposition-75-projects-blocked-q1-2026) — The Next Web, 2026. ⚠️ Search summary. Data Center Watch's figures.
16. [AI model trained in space using an Nvidia H100](https://tech.yahoo.com/ai/articles/ai-model-trained-space-using-202228941.html) — PCMag, via Yahoo, 2025. ⚠️ Search summary. Covers Starcloud's claims.
17. [Why cooling is the real obstacle to space-based data centres](https://www.weforum.org/stories/artificial-intelligence/space-data-centres-cooling) — World Economic Forum, 2026. ⚠️ Search summary; the site blocked automated access. Covers cooling, Wood Mackenzie's cost estimate and the GAO's view.
18. [Space-based data center](https://en.wikipedia.org/wiki/Space-based_data_center) — Wikipedia. ⚠️ Search summary. Background only.
19. [SpaceX's Starmind project raises scientific concerns](https://colombiaone.com/2026/12/02/spacex-starmind-space-data-centers-environmental-risks/) — Colombia One, 2 Dec 2026. ⚠️ Search summary. Covers astronomy and environmental concerns.
20. [Tech Digest — 3 December 2026](/tech-digest/2026-12-03/) — Digital Dhaba. ✅ Read. Where this story was found.
