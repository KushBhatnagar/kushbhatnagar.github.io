---
title: "Zomato's parent wants an AI that can't read your chats. Who else is trying?"
date: 2026-10-22
draft: false
ShowToc: true
categories: ["research-notes"]
tags: ["ai privacy", "ai assistants", "india"]
url: /research-notes/dark-ai-private-ai-chat/
summary: "Zomato's parent Eternal is building Dark.ai, an AI assistant designed so it can't read your chats. How that works and who else is trying."
description: "Dark.ai explained: Eternal's plan for an AI chat that can't read your messages, how confidential computing works, and the other private AI assistants."
source: "Eternal to launch general-purpose AI assistant Dark.ai"
source_url: https://www.medianama.com/2026/10/223-eternal-ai-assistant-dark-ai-chatbots/
researched: 2026-10-22
digest: ""
anthropic_disclosure: false
---

{{< research-label >}}

**Original story:** [Eternal to launch general-purpose AI assistant Dark.ai](https://www.medianama.com/2026/10/223-eternal-ai-assistant-dark-ai-chatbots/) · MediaNama (based on Eternal's Q2 FY27 shareholder letter) · 21 October 2026
**Research:** 9 sources

## In one line
Eternal, the company behind Zomato and Blinkit, says it is building an AI chatbot called Dark.ai that even the company can't read, and a few others already offer something similar, with very different levels of proof.

## What happened
- In Eternal's shareholder letter on **21 October 2026**, founder **Deepinder Goyal** announced **Dark.ai**, a general-purpose AI assistant built around privacy.
- **The main promise:** end-to-end encryption, and in Goyal's words, *"We cannot read your conversations, even if we are forced to."*
- **Memory:** it remembers context between chats through an "encrypted memory management layer you control."
- **Under the hood:** "fine-tuned frontier open-weight models, running inside our own infrastructure." In plain words, it uses publicly available AI models adapted by Eternal and run on Eternal's own servers, not on OpenAI's, Google's or a cloud provider's. Eternal says the models are trained "to not please you" (to be honest rather than flattering). Benchmarks are promised "soon."
- **Status:** tested inside Zomato for a few months. Global launch "hopefully within 2026."
- **Who it's for:** "power users" such as founders, researchers, scientists, companies and governments. CFO Akshant Goyal hinted it may be priced high at first, called it a "zero one bet," and said Eternal will shut it down if it fails.
- **Why Goyal built it:** he says the idea came from a conversation with Claude, and he wanted "an AI which I could talk to without being judged, and without leaving a trace."

**A note on "won't store your chats":** some coverage (e.g. Inshorts) says chats won't be stored. Eternal's letter actually says something different: chats are **encrypted so Eternal can't read them**, and memory *is* kept, in encrypted form. So the claim is "stored, but unreadable to us," not "never stored."

## Why it matters to ordinary people
- **People tell chatbots very personal things:** health worries, money, relationships, business plans. Most mainstream chatbots keep those chats on company servers where staff, contractors or courts can, in some cases, get at them.
- **"Don't train on my data" isn't privacy.** Goyal makes this point himself. Turning off training doesn't stop a company from **keeping** chats, handing them over under a **legal order**, or letting humans **review** them for abuse.
- **A real example:** in 2025, a US court in the *New York Times v. OpenAI* copyright case ordered OpenAI to keep ChatGPT chats that users had **deleted**, including "temporary" chats. OpenAI fought the order, and reports later said most of that retention ended. It showed that "deleted" doesn't always mean gone.
- **For India specifically:** it's a big Indian consumer company entering the AI-assistant race with privacy, not price, as the selling point.

## The background you need
There are roughly four ways an AI chat service can be "private." The difference is **who you have to trust**:

1. **Policy promise.** The company can read your chats but promises not to keep or misuse them. Examples: ChatGPT's Temporary Chat, which OpenAI says may be kept for up to 30 days, and most "incognito" modes. *You trust the company's word.*
2. **Anonymising proxy.** A middleman strips out who you are before passing your question to an AI provider. Examples: **DuckDuckGo's Duck.ai** and most models in **Brave Leo**. *The AI provider still sees your words, just not your name.*
3. **"No-logs" operator.** The company runs the AI itself and says it keeps no logs, and stored history is encrypted with your key. Example: **Proton's Lumo**, from the Swiss company behind Proton Mail. *Your saved history is protected, but Proton's servers still see each question to answer it, and you can't check that no logs are kept.*
4. **Verifiable "can't read" (secure enclaves).** Your question is decrypted only inside a sealed, hardware-protected area of the server. Your app checks a cryptographic proof of exactly what software is running there before sending anything. Examples: **Confer** (by Signal's founder Moxie Marlinspike, launched Dec 2025), **Maple AI**, **Privatemode** (EU-based), the encrypted modes of **Venice.ai**, and, for Apple Intelligence features, **Apple's Private Cloud Compute**. *You trust the chip maker and published code, which outside experts can inspect.*

(Option 5 is to run the AI **on your own laptop or phone**. Nothing leaves the device, but the models you can run are smaller.)

**Where does Dark.ai fit?** We can't say yet. "End-to-end encrypted" plus "we can't read it even if forced" sounds like option 4. But Eternal hasn't explained the technology, and an AI has to see your words in readable form somewhere to answer them.

## So, is anyone else doing this? Yes.

| Service | Who's behind it | Approach | Can you verify it? |
|---|---|---|---|
| **Confer** | Moxie Marlinspike (Signal founder) | Secure enclave; chats stored encrypted with a key on your device (passkeys) | Yes: server code is open and builds can be checked; apps not open source |
| **Maple AI** | OpenSecret | Secure enclave; encrypted on device | Yes: open source (MIT), apps on all major platforms |
| **Privatemode** | Edgeless Systems (Germany) | Confidential computing on servers and GPUs; EU-based | Yes, via its client or SDK |
| **Proton Lumo** | Proton (Switzerland) | No-logs promise; saved history encrypted with your key | Partly: history yes, live prompts no |
| **Venice.ai** | Venice | History kept in your browser; some paid models use enclaves | Only for enclave models |
| **Duck.ai** | DuckDuckGo | Anonymising proxy; history local | No: providers see the prompt text |
| **Brave Leo** | Brave | Mostly proxy; one encrypted enclave model | Partly (Brave checks it, not your browser yet) |
| **Apple Private Cloud Compute** | Apple | Enclave-like servers for Apple Intelligence; data not retained | Apple publishes software images for researchers |
| **WhatsApp Private Processing** | Meta | Secure enclaves for AI features like message summaries | Meta says outside researchers can examine it |
| **Dark.ai** | Eternal | "End-to-end encrypted," own servers | **Unknown: no technical details yet** |

*The classifications above lean on Maple's own comparison (Oct 2026), and Maple is a competitor. Each company's privacy claims are self-reported unless noted.*

**What's new about Dark.ai, then?** It isn't the first. If it delivers, it would be the first such product from a large **Indian** consumer company, running **in India-controlled infrastructure**, with Eternal's distribution behind it. MediaNama notes India's own entrant, Sarvam's Indus, makes no privacy pitch.

## Key terms, simply explained
- **End-to-end encryption (E2EE):** only the two ends of a conversation can read it, not the company in the middle. In WhatsApp, the two ends are you and your friend. *Where the analogy breaks for AI:* with a chatbot, the "other end" **is** the company's AI, so it must read your message to reply. That's why "end-to-end encrypted AI" needs extra tricks such as enclaves.
- **Secure enclave / Trusted Execution Environment (TEE):** a sealed room inside a server chip. Data inside can't be seen even by the server's owner. *Analogy:* a locked glass booth where a translator works. The building owner can see the booth exists but can't hear what's said.
- **Remote attestation:** a signed certificate from the chip saying "this exact software is running inside me." Your app checks it before sending anything, which turns a promise into something checkable.
- **Open-weight model:** an AI model whose trained "brain" is published so anyone can run it, like Meta's Llama or DeepSeek's models.
- **Legal hold:** a court or government order to keep data that would otherwise be deleted.

## What's confirmed vs. what's claimed
- ✅ **Confirmed:** Eternal announced Dark.ai in its shareholder letter. It has been piloted internally, and launch is targeted for 2026.
- 🗣️ **Claimed by Eternal:** end-to-end encryption; "we cannot read your conversations, even if we are forced to"; user-controlled encrypted memory; models tuned for honesty.
- ❓ **Unclear:** MediaNama sent Eternal six questions that were unanswered at the time of writing:
  - How does the AI answer if Eternal can't read the question?
  - Who holds the keys?
  - Can users or auditors verify the claim?
  - What logs are kept?
  - What happens with government requests?
  - Are chats used for training?
- ❓ **"Won't store your chats":** not what the letter says. The letter describes encrypted storage, including memory.
- ❓ **Pricing:** not disclosed.

## Different views
- **Supporters' view:** finally, a mainstream company says what privacy advocates have long argued, that "we won't train on it" isn't enough. Running on its own servers also avoids handing chats to US AI giants.
- **Skeptics' view:** without technical details, "we can't read it" is still a promise. The services that are actually verifiable (Confer, Maple, Privatemode) publish code and attestation, and the bar is "show, don't tell."
- **The Indian legal question:** MediaNama points out two issues.
  - **Section 69 of the IT Act** requires companies to help decrypt data "to the extent possible." WhatsApp has argued this can't force it to decrypt messages it holds no keys for, and Dark.ai would need the same argument to hold.
  - **CERT-In's 2022 rules** require service providers to keep system logs for 180 days, which may clash with any "no trace" promise.
- **Business-model question:** good privacy tech is expensive. Enclave GPUs cost more, and Eternal may need to buy its own hardware. The CFO's "zero one bet" framing suggests even Eternal sees it as high-risk.

## What to watch next
- Whether Eternal publishes a **technical whitepaper**, **open-source code** or a **third-party audit**. That is the real test of the privacy claim.
- Whether Eternal answers MediaNama's six questions.
- The promised **benchmarks**: will an open-weight model on Eternal's servers be good enough next to ChatGPT, Claude or Gemini?
- **Pricing and launch date.**
- Any comment from **CERT-In or MeitY** on how a "can't read your chats" AI fits Indian law.

## Sources
1. [Eternal to launch general-purpose AI assistant Dark.ai](https://www.medianama.com/2026/10/223-eternal-ai-assistant-dark-ai-chatbots/) — MediaNama, Oct 2026. Letter quotes, open questions, Indian legal context, competitor mentions.
2. [Deepinder Goyal Teases Dark.ai, a Privacy-Focused AI Platform](https://analyticsindiamag.com/ai-news/deepinder-goyal-teases-darkai-a-privacy-focused-ai-platform) — Analytics India Magazine, Oct 2026. Product claims and target users.
3. [Can AI keep your secrets safe? Eternal's dark.ai to offer encrypted chats](https://www.business-standard.com/amp/companies/news/can-ai-keep-your-secrets-safe-eternal-s-dark-ai-to-offer-encrypted-chats-126102200140_1.html) — Business Standard, 22 Oct 2026. Coverage (page blocked; used via search summary).
4. [Dark.ai to let users chat without leaving a trace](https://inshorts.com/en/news/dark-ai-to-let-users-chat-without-leaving-a-trace--deepinder-goyal-1792592037263) — Inshorts, Oct 2026. Source of the "not stored" framing.
5. [Best private AI chat apps in 2026](https://maple.ai/blog/best-private-ai-chat-apps) — Maple AI (a competitor), 16 Oct 2026. Framework for comparing privacy approaches.
6. [Moxie Marlinspike has a privacy-conscious alternative to ChatGPT](https://techcrunch.com/2026/01/18/moxie-marlinspike-has-a-privacy-conscious-alternative-to-chatgpt) — TechCrunch, Jan 2026. How Confer works.
7. [Lumo privacy](https://proton.me/support/lumo-privacy) — Proton, official support page. Lumo's storage and no-logs policy.
8. [OpenAI court order to preserve chats](https://simonwillison.net/2025/Jun/5/openai-court-order) — Simon Willison, June 2025. Background on deleted ChatGPT chats being retained.
9. [OpenAI forced to preserve ChatGPT chats](https://www.malwarebytes.com/blog/news/2025/06/openai-forced-to-preserve-chatgpt-chats) — Malwarebytes, June 2025. Scope of the retention order.
