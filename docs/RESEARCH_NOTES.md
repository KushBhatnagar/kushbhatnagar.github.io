# Research notes — plan (decided 2026-10-23, built 2026-12-05)

A fifth kind of page on the blog: selected research explainers from the Digital-Dhaba repo
(`research/YYYY-MM-DD/<slug>.md`, written by Claude with the `/explain-story` skill after Kush's discussion and
refinement), turned into blog pages. **Built 2026-12-05** (first note: data centres in space). Skill:
`.claude/skills/research-note/SKILL.md`. This file records what was decided and how the open questions were settled.

## Decided (Kush, 2026-10-23)

| Topic | Decision |
|---|---|
| Name | **Research notes** |
| Goal | A mix: search traffic, and more value for Digital Dhaba readers (a deeper reference behind a story) |
| Which notes | **Kush picks** individual notes from `research/`. Not all of them, never automatic |
| Email | Published Research notes go in the **Sunday letter** (like Concept Breakdown, Build Log, Learning Notes) |
| How they're made | A **separate skill** (like `/breakdown-post`, `/build-log-entry`, `/learning-note`) that reads a research MD and converts it into a blog page |
| Not this | No links to the MD files in GitHub (Digital-Dhaba is private; making it public would expose prompts/config, and readers would land on GitHub, not the blog) |
| When | Later. Recorded today, built in a future session |
| Theme fit | Under **Learn**, beside Tech Digest: Tech Digest is the quick weekly stop, a Research note is the long sit-down on one story. Both Claude-written and curated by Kush. **Not** under Explain (Explain = Kush's own words: Concept Breakdown, Learning Notes). A Research note can lead to a Learning Note or comic in his words. Motto "Learn. Build. Explain." unchanged |
| Homepage | Keep the 4 section cards (2×2); extend the Tech Digest card text, e.g. "…every Thursday, plus Research notes on the biggest stories." No 5th card |
| Top menu | No menu item at first; reach it from the Tech Digest page and each issue. Add a menu item later only if traffic justifies it |

## Proposed in the 2026-10-23 discussion (confirm when building)

From Claude's review of the 18 notes (all read for structure, 3 in full). Kush didn't object; confirm each one when the
skill is built.

1. **Label every page:** "Researched and written with Claude, read and checked by Kush", plus the research date and the
   original story. Research notes are **not** in Kush's voice; they sit beside Tech Digest (already "Claude-curated"),
   not inside Learning Notes, Build Log or Concept Breakdown.
2. **Strip before publishing:** "Good angles for a post" (Kush's private prompt list). Consider dropping or dating
   "What to watch next" (goes stale within weeks).
3. **Date it visibly:** "Researched on <date>; details may have changed since." News explainers age fast.
4. **Kush reads each one before publishing,** with extra care on claims about named companies or people (lawsuits,
   security incidents, criminal cases). The notes attribute claims carefully, but on the blog they're under Kush's name.
5. **Anthropic/Claude stories** (written by Claude, about Anthropic): add a one-line disclosure, or skip them.
6. **Pace:** a few at a time, not a batch. A burst of long AI-written pages can read as "scaled / low-value content"
   to search engines. (AdSense was removed 2026-11-19.)
7. **Link both ways:** `/tech-digest/` and the matching Digital Dhaba issue → "Read the research note"; the research
   note → the issue it came from.
8. **Update `.claude/BLOG_WRITING_RULES.md`:** research prose may appear **only** in Research notes (labelled), never in
   Kush's own posts. Today rule 1 says research files are reference only.

## Pages to update when building (decided 2026-10-23)

| Where | Change |
|---|---|
| `hugo.toml` homepage pillars | Tech Digest card text gains "plus Research notes on the biggest stories" (wording at build time). Still 4 cards |
| `hugo.toml` menu | No change at first |
| `content/about.md` "How this blog works" | Learn bullet: "Tech Digest, plus Research notes: deeper dives into one story, researched with Claude". Diagram Learn box: "Tech Digest · Research notes" |
| `content/subscribe.md` | Body + meta description: the Sunday letter also includes Research notes |
| `content/tech-digest/_index.md` | One line + link: "Some stories get a full Research note →" |
| `hugo.toml` site description | Optional: add "research notes" |
| New `content/research-notes.md` | Landing page at `/research-notes/`, `layout: category-landing` like Learning Notes |
| Behind the scenes | `scripts/kit_weekly_roundup.py` (new category in the Sunday letter), `CLAUDE.md` positioning line + layout, `.claude/BLOG_WRITING_RULES.md`, `docs/NEWSLETTER.md`, new skill under `.claude/skills/` |

## Open questions for the build session

- URL and category: `/research-notes/<slug>/` with category `research-notes`? (Menu and homepage: decided above.)
- Indexed by search engines (yes, given the search-traffic goal?). No ads on the site (AdSense removed 2026-11-19).
- `/terms/` "How I use AI" already says AI-written pages are labelled; keep it true when Research notes ship.
- Also link from the Thursday Digital Dhaba email, or only the Sunday letter?
- How Kush marks a pick: run the skill with a path (`/research-note research/2026-10-22/<slug>.md`), or a
  `publish: true` flag in the note?
- Keep the note's sources list as-is (yes, likely) and the "Key terms" section (likely yes: good for search and readers)?
- Front matter: `source`, `source_url`, `researched` date, link to the Digital Dhaba issue.
- Sunday letter: `scripts/kit_weekly_roundup.py` / `/posts.json` must include the new category (check when building).

## Built 2026-12-05: how the open questions were settled (Claude's defaults, shown to Kush before merge)

- **URL and category:** `/research-notes/<slug>/`, `categories: ["research-notes"]`, posts in `content/posts/`
  (so `/posts.json` and the Sunday letter pick them up). Landing page `content/research-notes.md`.
- **Indexed:** yes (search-traffic goal). No ads (AdSense removed 2026-11-19).
- **Emails:** Sunday letter only (label "Research Note" in `scripts/kit_weekly_roundup.py`). No Thursday-email link yet.
- **How Kush picks:** he names the file; the skill converts that one file. No `publish:` flag.
- **Kept:** sources list, "Key terms", ✅/⚠️ marks and citations. **Removed:** "For a <framework> post", "Good angles",
  "Don't claim", the "How I checked" line. Claude's first person rewritten (see the skill).
- **Front matter:** `source`, `source_url`, `researched`, `digest`, `anthropic_disclosure`; label via the
  `research-label` shortcode. `ShowToc: true` (long pages; Concept Breakdown's "lean" rule doesn't apply).
- **Pages updated:** homepage Tech Digest card text, About (Learn bullet + diagram), Subscribe, Tech Digest intro,
  site description, `/terms/` ("How I use AI"), `BLOG_WRITING_RULES.md` section 5, `CLAUDE.md`, `docs/NEWSLETTER.md`.
  Menu: unchanged (no item, as decided).

## Status (2026-12-05)

**Published: 11 Research notes** (all `/research-notes/<slug>/`, dated with their research date):

| Date | Post | From Digital-Dhaba `research/` |
|---|---|---|
| 2026-09-27 | stripe-buys-openrouter | same |
| 2026-09-29 | attention-is-all-you-need | same |
| 2026-10-08 | giant-open-weight-models | same |
| 2026-10-17 | ai-money-openai-revenue-anthropic-ipo (Anthropic disclosure) | same |
| 2026-10-22 | dark-ai-private-ai-chat | same |
| 2026-10-23 | personal-ai-agents-and-copycat-launches (Anthropic disclosure) | claude-duet-personal-ai-agents + why-big-tech-launches-same-thing-at-once |
| 2026-11-13 | outages-and-fireworks-breach-one-failure-many-victims | two-years-of-big-outages-is-there-a-link + fireworks-ai-breach-notion-chat-transcripts + one-failure-many-victims-outages-and-fireworks-breach |
| 2026-11-19 | google-ai-answers-cut-clicks-all-about-berlin | same |
| 2026-11-30 | decide-first-then-ask-ai | same |
| 2026-12-05 | data-centres-in-space-nvidia-spacex (Anthropic disclosure) | same |
| 2026-12-15 | why-some-tech-products-dominate (Anthropic disclosure; **research only**: Claude's "My point of view", "My view" lines and "Where I land" removed, Kush) | same (its `notes/` working files not published) |

Not published (Kush didn't pick them): 2026-10-08 anthropic-reported-claude-diary-to-police, meta-microsoft-cut-back-claude,
openai-agents-loose-on-the-web; 2026-10-17 anthropic-replaces-git-scion, passkeys-are-a-trap-debate; 2026-10-22
ads-that-deliver-spyware-adfection, emudhra-ca-keys-compromised; 2026-11-19 optimizely-hack-malware-on-178-websites,
satya-nadella-software-engineering-after-cheap-code; 2026-12-05 honest-broker-dont-trust-jargon, mollick-organizational-ai-gap;
and the 2026-10-01 / 2026-10-07 notes.

**Decisions added 2026-12-05 (Kush):**
- **Date = the research date** (the folder date), so the blog stays in sync with Digital Dhaba. The Sunday letter only
  sends posts dated in the past week, so a backfilled note is never emailed (checked with the script's `pick`).
- **Related notes from the same day can be merged** into one post, when it makes editorial sense: duplicates kept once,
  parts per story, shared sections combined.
- **Pace:** the October "a few at a time" proposal was overridden for this backfill: Kush published all 9 at once.
- Proposals 1–8 above: all applied (label, private sections removed, visible date, Kush reviews, Anthropic disclosure,
  research-note → issue link where known, writing rules §5) except as noted under "Gaps".

**Gaps found 2026-12-05, fixed the same day (Kush: "go with your suggestions"):**
1. **Digital Dhaba issue → Research note link:** `layouts/tech-digest/single.html` adds a "Research notes from this issue"
   strip under the site bar for every Research note whose `digest` is that issue (`newsletter.txt` untouched).
2. **`digest` set on three older notes** whose story appeared in an issue on or before the research date: ai-money →
   2026-10-15, outages/Fireworks → 2026-11-12, Google AI answers → 2026-11-19. Not set (by design): Attention and personal
   agents (their issues came after the research), Stripe/OpenRouter and Dark.ai (in no issue).
3. **Homepage "Recent posts" excludes Research notes** (`layouts/home.html`), so it shows Kush's own posts. Research
   notes are reached from the Tech Digest card, `/research-notes/` and the issue pages.

**Rule for future notes:** set `digest` only to an issue that carried the story on or before the research date.

**Rule added 2026-12-16 (Kush):** when a research file mixes research with Claude's own opinions ("My view", "My point of
view", "Where I land"), publish **research only**: remove the opinion parts, keep everything sourced (including PM
lessons backed by sources). Kush's own take belongs in a Learning Note.

**Marks made consistent 2026-12-16 (Kush):** ⚠️ = seen only through search summaries, everywhere. Removed ⚠️ used as a
caution in Attention ("Aged") and Google AI answers ("Narrower than it sounds"); data-centres key now says ✅ = confirmed
(it said "read in full"). Landing page reworded: news notes give confirmed vs claimed, paper/essay notes give what held up;
⚠️ or a "seen only through search summaries" list means not read in full; each note explains its marks. Older notes
(Stripe, Dark.ai, personal agents) don't record which sources were read: left as written.

