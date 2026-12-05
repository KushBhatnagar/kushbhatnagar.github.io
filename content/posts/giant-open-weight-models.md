---
title: "The new free-to-download AI models are enormous, but they only use a sliver of themselves at a time"
date: 2026-10-08
draft: false
ShowToc: true
categories: ["research-notes"]
tags: ["open-weight models", "large language models", "ai models"]
url: /research-notes/giant-open-weight-models/
summary: "The new free-to-download AI models are enormous but use only a sliver of themselves at a time. What that means and who can run them."
description: "Giant open-weight AI models explained: Mistral Large 4, Reflection's Beam and Strata, mixture of experts, and why free to download isn't free to run."
source: "Mistral Large 4"
source_url: https://mistral.ai/news/mistral-large-4/
researched: 2026-10-08
digest: "/tech-digest/2026-10-08/"
anthropic_disclosure: false
---

{{< research-label >}}

**Original stories:** [Mistral Large 4](https://mistral.ai/news/mistral-large-4/) · Mistral · 6 October 2026, [Introducing Beam](https://reflection.ai/blog/introducing-beam) · Reflection · 5 October 2026, and [Strata](https://github.com/Niko1221/Strata) · GitHub · October 2026
**Research:** 8 sources read, plus 1 seen only through summaries

## In one line
Two companies announced giant AI models they promise to give away, and a hobby project showed a big one running on a gaming PC, all thanks to a design where the model is huge but only a small part of it works on each word.

## What happened

**Mistral Large 4 (France)**
- Mistral released a preview of a model with about 1 trillion parameters. Parameters are the adjustable numbers inside an AI model. More of them means more stored knowledge.
- Only about 50 billion of those are used for each word it produces, around 5% of the whole.
- It was trained on 3,800 NVIDIA chips in Mistral's own European data centres.
- You can use it now through Mistral's paid service. Mistral says the downloadable version "drops end of this month".
- Price: $1.36 per million tokens in and $4.18 out. Tokens are pieces of words, the unit AI is billed by.

**Beam (United States)**
- Reflection, a US startup, announced its first model: 501 billion parameters, with 23 billion used per word.
- It is aimed at writing code and doing multi-step tasks.
- It is not downloadable yet. There is a waitlist, and Reflection says it will release it later in October under Apache 2.0, a licence that lets anyone use it, including for business.
- Reflection is backed by NVIDIA, which put $800 million into a $2 billion funding round in October 2025.

**Strata (a hobbyist project)**
- Strata is free software that runs Qwen 3.8 Flash Next, a 125-billion-parameter model from China's Alibaba, on a home gaming PC.
- The author measured 94 tokens per second on a mid-range graphics card (RTX 5070) with 64 GB of memory. That is faster than most people read.
- It needs a graphics card with at least 12 GB of its own memory, 32 GB of computer memory and about 80 GB of disk space.

## Why it matters to ordinary people
- **Private AI at home is getting real.** With Strata, the model runs on your own machine. The project says "Nothing leaves your PC." Compare that with this week's story of a chatbot company reporting a user's chat to police.
- **"Open" does not mean "runs on your laptop".** A trillion-parameter model needs data-centre equipment. For most people, open models are something a company or government runs for them.
- **Countries and companies want AI they control.** Mistral's chief scientist Guillaume Lample told implicator.ai: "If you use a closed model, there is no guarantee it will still be there tomorrow."
- **It pushes prices down.** When good models are free to download, paid services have to charge less.
- **The best open models are mostly Chinese.** Mistral and Reflection are the European and American attempts to offer an alternative.

## The background you need
- **Open versus closed.** OpenAI, Anthropic and Google keep their best models on their own servers. You rent access. Open-weight models can be downloaded and run on your own computers.
- **Who leads in open models.** Chinese labs: Alibaba (Qwen), Moonshot (Kimi), DeepSeek and Zhipu (GLM). Reflection itself says Kimi K3 "remains ahead on raw capability".
- **Why a US or European option matters.** Reports say Western banks and government bodies are reluctant to use Chinese models for security reasons.
- **Where these stand against the best closed models.** Developer Simon Willison's read is that Mistral Large 4 is not in the top class but puts Mistral "roughly six months behind the frontier again".
- **The design they all share.** It is called "mixture of experts", explained below. It is why total size and running cost have come apart.

## Key terms, simply explained
- **Parameters:** the numbers a model learns during training. Roughly, how much it can know.
- **Mixture of experts (MoE):** the model is split into many small specialist parts. For each word, a "router" picks a few specialists and leaves the rest idle.
  - Analogy: a hospital with a thousand specialist doctors. Each patient sees only two or three. The hospital needs a building big enough for all thousand, but each visit costs only a few doctors' time.
  - Where the analogy stops: the model picks new specialists for every single word, thousands of times in one answer.
- **Total versus active parameters:** total is everyone in the building. Active is who works on each word.
  - Total decides how much memory you need.
  - Active decides how fast and cheap each word is.
- **Open weights:** the trained model itself is published for download. It does not always include the training data or the recipe, and the licence can still limit what you do with it.
- **Quantization:** shrinking a model by storing each number less precisely, like saving a photo at lower quality. The file gets much smaller and some detail is lost. Strata's fastest setting uses about 2 bits per number, which is very heavy compression.
- **VRAM:** the memory on a graphics card. Usually the tightest limit for running AI at home.
- **Tokens per second:** how fast the model writes. Around 100 is comfortably faster than reading speed.
- **Benchmark:** a standard test for AI models. Companies usually report their own scores.

## How big is "a trillion", really?
This is the writer's own rough arithmetic, not a published figure.

- Stored at normal precision, each parameter takes about 2 bytes. A trillion of them is about 2,000 GB.
- A high-end gaming graphics card has 24 GB of memory.
- Even squeezed hard to a quarter of that size, it is about 500 GB. That is twenty top gaming cards' worth.
- So Mistral Large 4 will be free to download and still far out of reach for a home computer. One outlet's headline said it fits on four data-centre GPUs. That couldn't be confirmed.

Strata works because its model is eight times smaller, squeezed very hard, and because of one clever trick: the graphics card holds only the most-used specialists, while ordinary computer memory holds the rest.

## What's confirmed vs. what's claimed
- ✅ Confirmed: Mistral Large 4 is available as a paid preview. Beam is waitlist only.
- ✅ Confirmed: Neither model's downloadable files are out yet. Both are promised for later in October.
- ✅ Confirmed: Strata's speed is real. Several Hacker News users reported 30 to 125 tokens per second on different graphics cards.
- 🗣️ Claimed: All of Mistral's and Reflection's test scores are their own. Nobody outside has reproduced them yet.
- 🗣️ Claimed: Reflection says Beam matches a rival (GLM 5.2) on reasoning tests while using 3 to 4 times less computing. It says this is an estimate, not a measured cost.
- 🗣️ Claimed: Mistral calls its model "one of the world's strongest AI models for cybersecurity".
- 🗣️ Claimed: The "RTX 4090 at 100 tokens per second" in the Hacker News title. Strata's own page does not test a 4090. The figure comes from the person who posted the link, who reported 124.
- ❓ Unclear: Mistral's active parameter count. Simon Willison and others reported 49 billion at launch. Mistral's page now says 52 billion.
- ❓ Unclear: Mistral's licence. It has not said. One outlet expects a custom licence with limits. The earlier Mistral Large 3 used Apache 2.0.
- ❓ Unclear: What equipment is needed to run either big model. Neither company says.
- ❓ Unclear: How much quality Strata loses. Users disagree (see below).

## Different views
- **Enthusiasts:** a real open model from Europe and one from the US at last, and a 125-billion-parameter model on a gaming PC. One Hacker News user called Strata the first home-run model he found usable.
- **Sceptics on the scores:** one commenter said Mistral's chart picked a niche test that flattered it and showed a rival's score that differed from the published one.
- **"Still behind":** Latent Space noted that Beam compares itself with older rivals, while newer Chinese models are generally ahead.
- **Strata's quality is disputed:**
  - One user's own 128-question test put it well ahead of a smaller model (89% against 72%).
  - Another found it much worse than standard software on an image task using the same model file.
  - Others reported made-up claims, such as files it said it created that did not exist, and spelling errors in very long sessions.
  - One commenter said the project was four days old and its code looked AI-written.
- **"Open" with an asterisk:** until the files and licences are published, "open" is a promise.
- **The sovereignty case:** Mistral's chief executive Arthur Mensch said the idea "that Europe cannot compete" is "not true".

## What to watch next
- Whether the files actually appear by the end of October (27 October is the reported target for Mistral) and under what licence.
- Independent test results once outsiders can run both models.
- What equipment people need to run them, and whether anyone squeezes them enough for small servers.
- Whether tricks like Strata's are added to the standard tools hobbyists already use.
- Reflection is reportedly already training a larger model.

## Sources
1. [Mistral Large 4](https://mistral.ai/news/mistral-large-4/) — Mistral, 6 Oct 2026. Primary source: size, training hardware, price, self-reported scores.
2. [Introducing Beam](https://reflection.ai/blog/introducing-beam) — Reflection, 5 Oct 2026 (updated 8 Oct). Primary source: size, training, comparisons, licence, release plan.
3. [Strata](https://github.com/Niko1221/Strata) — GitHub README. Primary source: measured speeds, requirements, how it works, stated limits.
4. [Mistral Large 4 ("Le Chonk")](https://simonwillison.net/2026/Oct/6/le-chonk/) — Simon Willison, 6 Oct 2026. Independent first look, the 49 billion figure, "six months behind".
5. [Mistral: trillion-parameter weights this month, licence blank](https://letsdatascience.com/blog/mistral-trillion-parameter-weights-this-month-license-blank) — Let's Data Science, Oct 2026. Licence question, total versus active explained, Lample and Mensch quotes (via implicator.ai).
6. [Hacker News: Mistral Large 4](https://news.ycombinator.com/item?id=49977979) — 1,192 comments (roughly the first quarter read). Benchmark scepticism.
7. [Hacker News: Strata](https://news.ycombinator.com/item?id=49953495) — 422 comments (roughly the first 40% read). Independent speed reports and quality complaints.
8. [Tech Digest, 8 October 2026](/tech-digest/2026-10-08/) — Digital Dhaba. Latent Space's note on Beam's comparisons.

Seen only through search summaries, not read in full:
- [Nvidia backs Reflection AI with $800M in pursuit of open-weight AI](https://opensourceforu.com/2026/07/nvidia-backs-reflection-ai-with-800m-in-pursuit-of-open-weight-ai) — Open Source For You, Jul 2026. Reflection's funding.
