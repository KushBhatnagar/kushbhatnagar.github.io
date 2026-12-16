---
name: research-note
description: Convert one Digital-Dhaba research explainer (research/YYYY-MM-DD/<slug>.md, written by Claude with /explain-story) into a Research note on blogsbykush.com (content/posts/<slug>.md, /research-notes/). Use when Kush picks a research note to publish, says "research note", or names a file from Digital-Dhaba research/. Keeps the research, strips Kush's private prompt sections, rewrites Claude's first person, labels the page as written with Claude. Not for Learning Notes (those are Kush's own words).
---

# Research note

A Research note is a Claude-written explainer that Kush picked and checked. It sits under **Learn**, beside
Tech Digest (the quick weekly stop); a Research note is the long sit-down on one story. Decisions and history:
`docs/RESEARCH_NOTES.md`.

**Read `.claude/BLOG_WRITING_RULES.md` first.** Its section 5 is the exception that allows this skill to publish
research prose, only in this section and only labelled. Everything else there (no invented numbers, no LinkedIn
copy, `draft: true` until Kush approves, links + build check) still applies.

## Input
- **Required:** one research file Kush picked, e.g. `research/2026-12-05/data-centres-in-space-nvidia-spacex.md`.
  Digital-Dhaba is private: read it with
  `gh api "repos/KushBhatnagar/Digital-Dhaba/contents/<path>?ref=main" -H "Accept: application/vnd.github.raw"`
  (or a local clone). Save it to the scratchpad, never into this repo.
- Never pick a file yourself, and never batch several. One note per request (Kush picks; pace matters).

## Steps
1. **Read the whole file.** Note its date folder (= `researched`), the original story line, the Digital Dhaba
   issue it came from (usually the last source), and which sources are ✅ (read) vs ⚠️ (search summary only).
2. **Create the post** from the archetype: `hugo new --kind research-note content/posts/<slug>.md`
   (slug = the research file's slug unless Kush asks otherwise). Fill the front matter:
   - `title`: the research file's `#` headline (already plain language). Keep it unless Kush asks.
   - `date`: today (publishing day; the Sunday letter picks posts by date). `researched`: the folder date.
   - `source` / `source_url`: the original story. `digest`: `/tech-digest/<issue date>/` if it came from an issue
     that exists in `content/tech-digest/` and carried the story on or before the research date (search the issues'
     `digest.json`). That issue page then links back to the note automatically. Leave it empty if unsure.
   - `summary` (≤140 chars), `description` (140–160, main keyword), `tags` (2–4, reuse existing first).
3. **Body, in this order:**
   1. The label shortcode: `{{</* research-label */>}}` (renders "Researched and written with Claude, read and
      checked by Kush", the research date, the stale-details warning and the Digital Dhaba link from front matter).
   2. The source line: **Original story:** link · outlet · date (keep the HN line if present).
   3. **How to read the marks:** one short line, the same on every note that uses marks: ⚠️ seen only through
      search summaries, so check before quoting · ✅ confirmed · 🗣️ claimed · ❓ unclear (add 🟡 read in part, if the
      note uses it). **⚠️ means only "summary only"** across the site (Kush, 2026-12-16): if the research uses ⚠️ for
      anything else ("Aged", "Narrower than it sounds"), remove the emoji and keep the bold label. ✅ means "confirmed",
      never "read in full".
   4. The research sections, kept: In one line · What happened · Why it matters · The background you need ·
      Key terms · Confirmed vs. claimed · Different views · any extra explainer section (e.g. "How the attack
      worked", "What you can do") · What to watch next · Sources.
4. **Remove** (private to Kush, never published):
   - "For a <framework> post" (Hot Opinion etc.), "Good angles for a post", and any "Don't claim" list;
   - the `**How I checked:**` line and `framework:` in the Researched line (replaced by the label + marks line);
   - links into the private repo (e.g. `../../issues/...`): point them at the public `/tech-digest/<date>/` page,
     or drop the link and keep the text.
5. **Rewrite Claude's first person**, because on Kush's site "I" reads as Kush:
   - "I couldn't confirm…", "I read…" → passive or neutral ("couldn't be confirmed", "read in full");
   - "*My reading:* …" / "*My own knowledge:* …" → "*Writer's note (not from a source):* …";
   - **Opinion sections** ("My view" lines, "My point of view", "Where I land", "my inference"): remove them, research
     only (Kush, 2026-12-16). Kush's own take goes in a Learning Note. Ask him if a note is mostly opinion.
   - "I'm made by Anthropic…" → remove from the body; when a note involves Anthropic or Claude, set
     `anthropic_disclosure: true` (the label adds "Claude is made by Anthropic, which appears in this story").
   - Keep everything else word for word: facts, numbers, hedges, ✅/⚠️ marks, citations `[n]`.
6. **Never add** facts, numbers, opinions or sources. Never change a number. If a claim looks wrong or stale,
   keep it and add `<!-- CHECK: ... -->` for Kush.
7. **Check and hand back:**
   - `python3 scripts/check_links.py content/posts/<slug>.md` (in a cloud session most external hosts are
     blocked: list them as "not checked").
   - `hugo --quiet --buildDrafts -d <scratch dir>`; confirm `/research-notes/<slug>/` renders with the label and
     a table of contents.
   - Report: what was removed, every first-person rewrite, any CHECK, the Sunday-letter date, and remind Kush
     to read it fully (named companies, legal or criminal claims, ⚠️ points) before setting `draft: false`.
