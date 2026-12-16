# Hugo Migration Changelog

Tracks every change made while migrating **blogsbykush.com** from Jekyll (Minimal Mistakes) to Hugo (PaperMod).

- **Branch**: built on `hugo-migration`; live on `main` since 2026-10-04 (`hugo-migration` retired 2026-10-05)
- **Theme**: PaperMod
- **Hugo**: Extended v0.163.3 (started on v0.140.0)
- **Key decision**: URLs preserved as `/:categories/:title/` (matches Jekyll `_config.yml:174`) to avoid SEO loss.

Format: `HH:MM [Phase N] change — detail`

---

## 2026-07-04

### Phase 0 — Setup
- Created git branch `hugo-migration` off `main` (Jekyll untouched).
- Installed Hugo Extended (later upgraded to v0.163.3, see Phase 4).
- Created this changelog.

### Phase 1 — Scaffold
- Added PaperMod as a git submodule at `themes/PaperMod`.
- Added Hugo artifacts (`/public/`, `/resources/_gen/`, `.hugo_build.lock`, `hugo_stats.json`) to `.gitignore`.
- Wrote `hugo.toml`: title/description/keywords/author, social icons (twitter, github, linkedin, medium, email, rss), Google site-verification tag, dark-mode toggle, TOC, reading time, breadcrumbs, code-copy; nav menu with URLs matching the live site (`/about/`, `/ml-made-easy/`, `/mlops-playground/`, `/my-bookshelf-chronicles/`, `/tags/`, `/year-archive/`, `/search/`); tags + categories taxonomies; home/RSS/JSON outputs (JSON drives search); goldmark `unsafe=true` for raw HTML in posts.

### Phase 2 — Content migration (`_migration/migrate_posts.py`)
- Migrated all **29 posts** `_posts/*.md` → `content/posts/*.md`.
- **URLs frozen to the live sitemap** via an explicit `url:` in every post (verified 1:1 against https://blogsbykush.com/sitemap.xml). No SEO breakage.
- Cleaned filenames (typos/spaces) WITHOUT changing URLs, e.g. `2023-05-14-data-lekage.md` → `data-leakage.md` while `url:` stays `/ml-made-easy/data-lekage/`.
- Front matter: dropped `layout:`/`toc:`/`seo_title:`; `tag:`→`tags:`; `excerpt:`→`summary:`; `seo_description:`→`description:`; scalar `categories:` → list; added `date:` (from filename, skipped where already present) + `url:`.
- Body: stripped Jekyll Liquid `{{ site.url }}{{ site.baseurl }}` (kept `/assets/...` paths); removed kramdown attr blocks (`{: .align-center}` ×29, `{: .notice--* }` ×58 → now plain blockquotes).
- Fixed visible typos with word-boundary matching so image filenames stay intact: `clasroom`→`classroom` (20 posts), `Lekage`→`Leakage` (title/body only, NOT `DataLekage.png`).

### Phase 3 — Assets
- Copied `assets/images` → `static/assets/images` (96 files) and `assets/cv` → `static/assets/cv` — **preserving `/assets/...` URLs** (incl. indexed `/assets/cv/KushBhatnagar_Resume.pdf`).
- Copied favicons, PWA icons, `site.webmanifest`, `browserconfig.xml`, and `CNAME` to `static/`.

### Phase 4 — Pages
- Upgraded Hugo 0.140.0 → **0.163.3 extended** (latest PaperMod requires Hugo ≥ 0.146 new template system).
- `content/about.md` (`/about/`), `content/terms.md` (`/terms/`) — migrated; removed `{: .notice--info}`; CV link preserved.
- `content/year-archive.md` (`/year-archive/`) + `content/archive.md` (`/archive/`) — PaperMod `archives` layout.
- `content/search.md` (`/search/`) — PaperMod `search` layout (fuse.js).
- Category landing pages `content/ml-made-easy.md`, `content/mlops-playground.md`, `content/my-bookshelf-chronicles.md` at their original custom URLs, backed by new `layouts/category-landing.html` (lists posts of the category, date-desc).

### Phase 5 — Integrations
- `layouts/_partials/extend_head.html` — GA gtag (`G-QWTLYBWXCL`) + AdSense loader (`ca-pub-4896166132316701`), gated to `HUGO_ENVIRONMENT=production`.
- `layouts/_partials/comments.html` — Disqus (`blogsbykush`), rendered on blog posts only.
- `layouts/_partials/extend_post_content.html` — Mailchimp newsletter, blog posts only.
- `assets/css/extended/custom.css` — styling for newsletter, category lists, blockquotes (partial replacement for old notice callouts), centered post images.

### Phase 6 — CI/CD & verification
- Added `.github/workflows/hugo.yml` (Hugo 0.163.3 extended, `HUGO_ENVIRONMENT=production`, deploy to GitHub Pages via Actions).
- Production build passes: **73 pages, 108 static files**, sitemap + RSS + search index generated.
- Verified all 37 live sitemap URLs resolve in `public/`; landings list posts; search/tags/year-archive/404/robots all work; GA/Disqus/newsletter present on posts and absent on about/terms.

---

### Theme evaluation (post-build)
- Trialled Stack, Blowfish, and Congo live on separate ports alongside PaperMod, sharing the same
  content/URLs.
- **Decision: keep PaperMod.** It was already fully wired (GA/Disqus/Mailchimp/search/landings/CI),
  is pure Hugo with no Node/Tailwind build dependency, and is the most battle-tested blog theme.
  Blowfish/Congo need a Tailwind v4 build toolchain; Stack's card thumbnails would require adding
  `cover:` to all 29 posts.
- Removed the trial themes (`themes/stack`, `themes/blowfish`, `themes/congo`) and `_preview/`.
- Added **`CLAUDE.md`** so future Claude Code sessions load project context automatically.

### Homepage photo (2026-09-21)
- PaperMod's `homeInfoParams` mode is text-only (no avatar), so the author photo from the old
  Jekyll home was missing. (Post/about images were fine — they render wherever embedded; the
  homepage and category listings are just text-only by PaperMod design.)
- Kept the intro + recent-posts homepage and added a round avatar beside the intro:
  overrode `layouts/_partials/home_info.html`, added `imageUrl`/`imageTitle` to
  `homeInfoParams` in `hugo.toml` (`/assets/images/kush-toon.jpg`), and styled `.home-avatar` /
  `.home-info-flex` in `assets/css/extended/custom.css` (responsive: stacks on mobile).
- Decided **not** to add `cover:` thumbnails to post lists — kept clean text listings.

## 2026-09-30 — Site refresh, phases 0–2 (see `PLAN_SITE_REFRESH.md`)

### Phase 0 — Migration hygiene
- RSS output renamed to **`/feed.xml`** (the Jekyll path; `/index.xml` no longer produced). Social RSS icon updated.
- AdSense: restored the Jekyll site's ad unit (slot `5967806966`) at the end of posts (production only) —
  the Hugo build previously loaded only the script, so no ads rendered unless Auto ads was on.
  Added **`static/ads.txt`** (never existed on the Jekyll site either).
- Untracked `.claude/settings.local.json`; README rewritten for Hugo.

### Phase 1 — Structure, homepage, brand
- **ML Made Easy → Concept Breakdown** (`_migration/concept_breakdown.py`): 20 posts moved to
  `/concept-breakdown/<slug>/` (typo slug fixed: `data-lekage` → `data-leakage`), `aliases` redirect every old
  URL, `disqus_identifier` keeps comment threads, `images:` set for previews/thumbnails; write-ups that lived only
  in `summary:` (never shown on the post page) copied into bodies; summaries shortened to one-line teasers; stray
  `n` removed from Statistics post. `/ml-made-easy/` landing redirects to `/concept-breakdown/`.
- Nav: Concept Breakdown · Tech Digest · Build Log · Archive · Search · About (MLOps Playground, Bookshelf
  Chronicles, Tags off-nav; pages still live).
- New pages: `/build-log/` (empty state), `/tech-digest/` (placeholder), `/subscribe/`.
- Homepage rewritten: "Learn. Build. Explain." tagline, proof line, Subscribe/LinkedIn CTAs, three pillars,
  latest 4 Concept Breakdown cards, then recent posts.
- Brand layer: comic palette, Fredoka headings, pill buttons, thumbnail card grid (WebP thumbnails generated
  by Hugo via a module mount of `static/assets/images`), mobile nav wraps, default social image
  `og-default.png`. Newsletter form extracted to one partial (provider swap = one file).

### Phase 2 — Concept Breakdown system
- `scripts/new_breakdown.py`: PDF → cropped 1080×1350 WebP slides, clean PDF, 1200×630 cover, draft bundle.
- `carousel` shortcode: scroll-snap swipe, arrows, keyboard, counter, dots, lazy/srcset, Download PDF.
- `/breakdown-post` skill for transcript + SEO write-up + LinkedIn copy.
- Pilot post **How LLMs Think** (`draft: true`, transcript read from slides — to be verified by Kush).

### Phase 2 — review feedback (Kush)
- Concept Breakdown posts made lean: comic carousel + "The concept in plain words" only. Removed TOC,
  "Why this matters for PMs", takeaways, FAQ and related links.
- Transcript kept but collapsed via new `transcript` shortcode ("Read this comic as text"), so the page
  stays lean while search engines and screen readers get the dialogue.
- `scripts/new_breakdown.py` template and `/breakdown-post` skill updated to the lean format.

### Phase 3 — Tech Digest / Digital Dhaba (2026-09-30)
- `content/tech-digest.md` placeholder replaced by the `tech-digest` section (`_index.md`, title
  "Digital Dhaba · Tech Digest"; nav label stays "Tech Digest").
- `scripts/add_digest.py`: imports an issue folder from Digital-Dhaba into a page bundle (HTML stored as
  `newsletter.txt`, `digest.json`, extracted `hero.jpg`, generated `index.md` with top stories).
- `layouts/tech-digest/single.html`: standalone issue page, original design untouched; build-time site bar,
  SEO/Open Graph, GA (prod), `{{VIEW_IN_BROWSER_URL}}`/`{{UNSUBSCRIBE_URL}}` removed, `{{FORWARD_URL}}` → mailto.
- `layouts/tech-digest/list.html`: archive with latest-issue hero card; homepage "New Tech Digest" strip.
- First issue imported (2026-09-27). Auto-publish workflow for Digital-Dhaba in `docs/tech-digest/`.

### Status snapshot (2026-09-30, end of session)
- PRs #1 and #3 merged into `hugo-migration`; Digital-Dhaba auto-publish verified (issue 2026-09-30).
- Not live: go-live (PR #2) waits on Kush's extra pre-launch changes. Phase 4 parked.
- "Where we left off" now lives at the top of `PLAN_SITE_REFRESH.md`; CLAUDE.md points new sessions there.

## 2026-10-01 — Phase 4 kickoff (decisions only, nothing built yet)
- Provider: **Kit Free Plan** replaces Mailchimp ("Built with Kit" badge accepted).
- Email model: one automatic email per new blog post + the full Digital Dhaba HTML every Saturday.
- Mailchimp list: re-permission via one final Mailchimp email → Kit double opt-in form; no bulk import
  (imported contacts would count as confirmed). Subscriber audit script now optional.
- Sending: GitHub Actions → Kit API v4 (not RSS-to-email); per-post detection excludes Tech Digest;
  digest send added to the Digital-Dhaba workflow.
- Kit Free facts recorded in `PLAN_SITE_REFRESH.md` (API v4, custom template required, double opt-in,
  verified sending domain, no auto-tag-by-form → one form per source).
- Build plan proposed in `PLAN_SITE_REFRESH.md` → Phase 4; awaiting approval.

## 2026-10-01 — Phase 4 build (4a/4b)
- Forms: `newsletter_form.html` posts to Kit (one form per source: blog / linkedin / mailchimp; IDs in
  `hugo.toml` `params.kit.forms`, empty → legacy Mailchimp form). `/subscribe/` uses the LinkedIn form; new
  `/stay-subscribed/` (noindex, not in sitemap) for the Mailchimp re-permission email.
- `/posts.json` (posts only, no Tech Digest) via a `postsjson` output format.
- New-post emails: `scripts/kit_notify_posts.py` (plan before deploy by diffing live vs new `/posts.json`, send
  after deploy) + `notify` job in `hugo.yml`. Guards: no live `posts.json` → nothing sent (covers go-live),
  ≤3 per deploy, ≤14 days old.
- Digest emails: `scripts/kit_send_digest.py` (hero → hosted URL, placeholders → Kit tag / web URL / mailto,
  scheduled Sat 08:00 IST, dedupe by subject) + email step in `docs/tech-digest/publish-to-blog.yml`.
- `scripts/kit_api.py`: stdlib Kit API v4 client with dry run (`KIT_SEND`), test mode (`KIT_TEST_TAG_ID`).
- Docs: `docs/NEWSLETTER.md` (setup, switches, re-permission email), `docs/kit/email-template.html`.
- Tested against a mock Kit API; real Kit API details to confirm on Kush's first test send.

## 2026-10-03 — Learning Notes, two-email model, Thursday digest
- New **Learning Notes** section (`/learning-notes/`), separate from Build Log; in the menu, Archive moved to the
  footer (with Subscribe and Terms). Placeholder note "Training an AI for one skill quietly changes its other
  answers" (to be rewritten/verified by Kush). Archetypes for Learning Notes and Build Log entries.
- Email model changed to **two emails**: Digital Dhaba (Thursday 07:00 IST) + weekly letter (Sunday 09:00 IST,
  all posts from the last 7 days). Removed per-post emails (`kit_notify_posts.py`, `hugo.yml` notify job);
  added `scripts/kit_weekly_roundup.py` + `.github/workflows/weekly-roundup.yml`.
- Digest default send slot Saturday 08:00 → **Thursday 07:00 IST**; site copy and docs updated.
- Tech Digest page copy now says Claude curates the issue.
- `kit_api.py`: clear error when Kit can't be reached.

### 2026-10-03 — Writing skills
- New skills `/learning-note` and `/build-log-entry`; `/breakdown-post` now reads the same shared rules
  (`.claude/BLOG_WRITING_RULES.md`): assemble Kush's own words into the templates, never write the core
  takeaway, never invent numbers, research files only for metadata/links, `draft: true`, link check + build.
- LinkedIn copy removed from `/breakdown-post`; `content/posts/how-llms-think/linkedin.txt` deleted;
  `ignoreFiles` now only excludes `transcript.txt`. LinkedIn posts come from Sahayak.
- `scripts/check_links.py`: link checker that distinguishes broken links from unreachable ones.

### 2026-10-03 — Homepage, About page, photo, CV (brand review)
- Photo: `kush-toon.jpg` (ToonMe watermark, ghost artefact) → `static/assets/images/kush-avatar.jpg`, made from
  Kush's own `Kush.png` (white background swapped for light brand blue, square 400px). Used on homepage + About.
- Homepage (`hugo.toml`): proof line no longer claims "5+ years building AI/GenAI & cloud"; intro leads with
  "I lead an enterprise AI platform by day and build my own AI products after hours". Site description and
  keywords drop MLOps/AWS (past skills). Employer not named, no consulting / "open to roles" (Kush's call).
- `layouts/home.html` (copy of PaperMod `list.html`): "Recent posts" skips the 4 breakdowns already shown as cards.
- About page rewritten (`content/about.md`, URL unchanged): who, what I work on (resume facts, no employer),
  what I'm building (generic, no project names), how the blog works, the path, get in touch. One small
  learning-loop image instead of two large ones; share bar off.
- CV (`/assets/cv/KushBhatnagar_Resume.pdf`, URL unchanged): replaced the 2023 CV with Job-Hunting's
  master resume, re-rendered without the phone number (Job-Hunting repo untouched).
- Four old comic summaries: "in our latest classroom conversation." → "in a classroom comic.", missing spaces fixed.

- Kush's feedback on About: description no longer repeated under the title (`hideDescription: true`, handled in
  `extend_head.html`; meta description kept), "What I work on" is one paragraph, "The path here" removed (values
  line moved into "How this blog works"), CV link removed, X and Medium added to "Get in touch".
- Share buttons on posts: X and LinkedIn only (`ShareButtons` in `hugo.toml`).
- Social icon Twitter bird → X logo (`x.com/bhatnagarkush`); About "Get in touch" shows the same icon row
  via the new `{{< social-icons >}}` shortcode (`layouts/_shortcodes/social-icons.html`).

### 2026-10-03 — Mailchimp subscriber audit
- `scripts/audit_subscribers.py`: sorts a Mailchimp export into keep / review / junk (bot name fields,
  throwaway domains, the late-2024 onward bot wave); prints counts only. Kush's list: 267 → 19 / 15 / 233.
- `docs/NEWSLETTER.md`: re-permission email now goes only to the audited keep (+ approved review) segment.
- `.gitignore`: Mailchimp exports and audit output can't be committed.

- **Revised same day (Kush): direct upload instead of re-permission.** Kush uploads the audited real
  subscribers (~15) to Kit with tag `from-mailchimp`, then closes Mailchimp after go-live. Removed
  `/stay-subscribed/` and the `mailchimp` form slot; `docs/NEWSLETTER.md` rewritten for the upload.
- `docs/tech-digest/publish-to-blog.yml`: `BLOG_BRANCH` back to `hugo-migration` (the copy said `main`, which
  would have pushed issues to the live Jekyll site if copied before go-live).
- Merged `hugo-migration` (auto-published Tech Digest 2026-10-03) into the feature branch.

## 2026-10-04 — Kit connected
- Kush set up Kit: account, verified sending domain (SPF/DKIM/DMARC), `kush@blogsbykush.com`, one form with
  double opt-in, v4 API key as `KIT_API_KEY` secret in both repos.
- Site: one Kit form (`params.kit.form = "10000596"`) for every signup box; per-source forms removed
  (`newsletter_form.html`, `subscribe` shortcode, `/subscribe/`). No Mailchimp form left in the build.
- `docs/NEWSLETTER.md` setup cut to what's done + the remaining test steps; template and test tag optional.
- First real Kit run (Digital-Dhaba workflow, issue 2026-10-03): broadcast created and scheduled for Thu 07:00 IST.
  Kush's feedback: digest subject is now just "Digital Dhaba — <date>" and preview text just the issue's dek
  (no story names). Hero image is broken until go-live (hosted on blogsbykush.com).
- Tech Digest archive: removed issues 2026-09-27 and 2026-09-30 (Kush); the site starts with 2026-10-03.
  They stay in Digital-Dhaba; the workflow only republishes issues whose files change.
- Placeholder Learning Note set to `draft: true` for go-live (not Kush's words yet); Learning Notes shows its
  empty state until the first real note.
- Digest email: manual runs of the Digital-Dhaba workflow get a `send_now` tick box (`DIGEST_SEND_NOW`) to email
  right away instead of scheduling, for an inbox test while Kush is the only subscriber.

## 2026-10-04 — GO-LIVE
- Kush switched Pages → GitHub Actions; PR #6, #7 merged into `hugo-migration`; **PR #2 merged into `main`**
  (`4ef1146`); "Deploy Hugo site to Pages" build + deploy succeeded.
- Digital-Dhaba `publish-to-blog.yml`: `BLOG_BRANCH: main`.

## 2026-10-04 — After go-live
- Build Log landing: empty-state text no longer mentions the AI content tool (Sahayak stays unannounced).
- Published (Kush): *How LLMs Think* and the Learning Note (dates set to 2026-10-04 so the Sunday letter picks them up).
- First Build Log entry drafted with `/build-log-entry` from Kush's notes:
  `content/posts/digital-dhaba-ai-newsletter-that-cannot-make-up-news.md`; Kush confirmed the CHECK items → published.
- CLAUDE.md rewritten for the live state (branch workflow = PR into `main`; publishing checklist; cleanup list).
- Weekly letter subject now plain: "Blogs by Kush — week of <date>"; first letter sent by a manual run (Kush's choice).

## 2026-10-05
- Homepage: "Latest Concept Breakdowns" shows 2 cards instead of 4 (Kush: too much scrolling on mobile before
  "Recent posts"). Count is `homeInfoParams.breakdownCards` in `hugo.toml`, shared with the Recent-posts filter.
- Handoff docs for new chats: CLAUDE.md gets "Kush's rules" (brand, email, git decisions) and "Resuming in a new
  chat"; PLAN_SITE_REFRESH.md STATUS rewritten for the live site (stale pre-launch table and go-live checklist removed).
- CLAUDE.md: "LinkedIn tracking" section (UTM tag format, where to read results in GA).
- Docs tidy (Kush): `docs/tech-digest/publish-to-blog.yml` copy now says `BLOG_BRANCH: main` (matches the live
  Digital-Dhaba workflow); `docs/NEWSLETTER.md` and `docs/TECH_DIGEST.md` setup steps marked done (only "close
  Mailchimp" left); stale pre-go-live notes removed from PLAN and this changelog. Checked against the live
  Digital-Dhaba workflow: it already pushes to `main` (only a comment differed), so publishing/emails are unaffected.
- Jekyll cleanup (Kush OK'd): removed `_config.yml`, `_posts/`, `_pages/`, `_layouts/`, `_includes/`, `_sass/`,
  `_data/`, `Gemfile*`, `index.md`, `feed.xml`, `archive.html`, root `CNAME` and favicons (copies live in
  `static/`), Jekyll copies in root `assets/` (`images/`, `cv/` (older CV), `js/`, `css/main.scss`, `jsconfig.json`),
  `MIGRATION_PLAN.md` (in history: `git show 8c40350:MIGRATION_PLAN.md`); Jekyll lines in `.gitignore`; stale
  `kit_notify_posts.py` comments in `hugo.toml` / `home.postsjson.json`. Production build before/after: identical.
- Branches: Kush OK'd deleting `hugo-migration` (17 commits behind `main`, nothing unique) and merged `claude/*`.

- Kush (after PR #14 merged): deleted branches `hugo-migration`, `claude/charming-rubin-bwkpi9`,
  `claude/adoring-thompson-o24o0b`; closed Mailchimp (final export kept locally); Search Console: sitemap submitted
  and indexing requested for all pages. Launch cleanup finished; STATUS/CLAUDE.md/NEWSLETTER.md updated.
- Legacy Mailchimp fallback form removed from `newsletter_form.html` (empty `params.kit.form` now shows no box
  instead of a dead Mailchimp form); comments in `hugo.toml` / `custom.css` updated. Production build unchanged.
- `scripts/audit_subscribers.py` removed (Mailchimp closed; in history at `111f665`). `.gitignore` rules for subscriber
  CSVs kept. Draft Kit welcome/confirmation text: `docs/kit/welcome-email.md` (Kush pastes into Kit).
- Welcome email dropped (Kush): he edited Kit's confirmation email instead; no welcome email/sequence, to keep email
  light right after signup. Draft `docs/kit/welcome-email.md` removed.

## 2026-10-06
- Homepage "Recent posts": 2 per page instead of 5 (Kush). New `homeInfoParams.recentPosts = 2` in `hugo.toml`, used
  only by `layouts/home.html`; every other list (sections, tags, categories) keeps `pagerSize = 5`. Older posts stay
  reachable via "Next »" (`/page/2/` …) and the Archive.
- Then (Kush): homepage pagination removed. "Recent posts" shows the latest `recentPosts` posts with an "All posts →"
  link to `/year-archive/` in the heading (same style as "All breakdowns →"). `/page/N/` homepage pages no longer
  exist (only since go-live, not in the sitemap). Other pages unchanged apart from the stylesheet hash.

- `/tech-digest/` intro: added "Why Digital Dhaba?" (the roadside-dhaba story, from the Digital-Dhaba README) (Kush);
  merged in PR #19 with the STATUS wrap.
- Session wrap (2026-10-05/06, branch `claude/adoring-thompson-o24o0b`): PRs #14 (docs tidy + Jekyll cleanup),
  #15 (STATUS, Mailchimp form, audit script), #16 (welcome email dropped), #17 (2 recent posts), #18 ("All posts →"),
  #19 ("Why Digital Dhaba?" + STATUS) all merged and deployed. STATUS in `PLAN_SITE_REFRESH.md` is current; next: watch the Thu 2026-10-08 and
  Sun 2026-10-11 emails.

## 2026-10-07
- Empty white box after posts (dark mode, Kush's screenshot) = the AdSense unit with no ad. `custom.css`: hide
  `ins.adsbygoogle[data-ad-status="unfilled"]` (Google's documented way) and give the unit vertical margin.
  Filled ads still show. Merged as PR #21. Branch `claude/adoring-thompson-o24o0b` kept for more patch work (Kush).
  Next: Kush checks AdSense → Sites status.

## 2026-10-08 — Incident: deploys stuck + Digital Dhaba not sent at 06:00 IST
**1. Deploys stuck (2026-10-06 17:47 UTC → 2026-10-08 03:24 UTC).**
- What: the `deploy` job of the PR #19 run went to "waiting" 1 s after it was created and never got a runner.
  The `github-pages` environment had no reviewers and no wait timer (pending_deployments API), and the deploys right
  before (#18) and after (#22) went through in seconds, so the hold was on GitHub's side.
- Impact: with `concurrency: pages` + `cancel-in-progress: false` it held the deploy slot; #20 and #21 were cancelled
  while queued, #22 waited. PRs #19–#22 (Why Digital Dhaba, empty ad slot fix) weren't live for ~33 h.
- Fix: cancelled the stuck run; #22 deployed (includes #19–#21). Safeguard: `hugo.yml` `cancel-in-progress: true`, so
  the next push clears a stuck deploy (every run builds all of main). A job `timeout-minutes` would not help: the
  timer only starts once a job is running, and this one never started.

**2. Digital Dhaba not built/sent at 06:00 IST (2026-10-08).**
- What: GitHub never created the scheduled run of Digital-Dhaba `weekly-digest.yml` (cron `30 0 * * 4`): zero
  `schedule` runs exist for it, ever (not queued, failed or cancelled). Our side ruled out: workflow active, on the
  default branch `main`, repo active, YAML parses, manual runs work. 2026-10-08 was its first scheduled slot.
- Root cause: the scheduled event was dropped on GitHub's side (GitHub documents that scheduled runs can be delayed
  or dropped under load; matching community reports: discussions #208473, #206028, #202034, #205984). Not confirmed
  against githubstatus.com (blocked from the Claude session).
- Fix: ran `weekly-digest.yml` by hand (Kush's go-ahead) 03:26 UTC → issue 2026-10-08 built, published to the blog,
  emailed to ALL SUBSCRIBERS at 03:31 UTC / 09:01 IST (Kit broadcast 26301755).
- Safeguards: Digital-Dhaba `weekly-digest.yml` backup crons 07:00 + 08:30 IST; a new `check` job skips a scheduled
  run when `issues/<today>/newsletter.html` is already on main (one run at a time via the existing concurrency group),
  so a backup only builds when the earlier run didn't. Blog `weekly-roundup.yml` (same risk, first scheduled run
  2026-10-11): backups 10:00 + 11:30 IST; one-at-a-time concurrency; duplicates stopped by the existing Kit
  subject check (same subject all day). `docs/NEWSLETTER.md` updated.
- Known limit: if a build commits the issue but its "Publish to the blog" step fails, backups skip (issue exists);
  re-run "Publish issue to blogsbykush.com" by hand.
- Status: blog PR #23 (deploy `cancel-in-progress`, Sunday backups, RCA docs) merged 04:10 UTC and deployed OK — the
  first deploy under the new setting. Digital-Dhaba PR #1 (Digital Dhaba backup builds) merged 04:12 UTC (an earlier
  "still open" reading at 04:15 was stale); `main` now has the 3 crons + `check` job. All safeguards live.
- Follow-up (Kush): the 2026-10-08 email stops after the "Worth your weekend" heading although the blog page is complete.
  Rebuilt the email locally with `kit_send_digest.email_ready`: all sections are in what we send (68 KB raw, ~72 KB
  quoted-printable; the heading sits at ~60 KB). Suspected Gmail 102 KB clipping after Kit adds tracking links
  (104 links) and its template; to be confirmed by Kush before changing anything.
- Confirmed by Kush: Gmail shows "[Message clipped] View entire message" (full issue behind it) and Kit's preview is
  complete. Calibration from the clip point: Kit adds ≈0.42 KB per link + ≈5 KB template, so today's email was ≈121 KB.
  Kit has no documented per-link tracking opt-out.
- Fix (`scripts/kit_send_digest.py`, email only; the blog page is built from `newsletter.txt` and is unchanged, production
  build identical): `fit_for_gmail` = `compact` (no whitespace between tags, no `<tbody>`, no web-font names: the Google
  Fonts link is in `<head>`, which the email already drops) + `unlink_discussions` (HN "▲ … HN · … comments" stays as
  text, not a link) + adaptive (Kush's choice): if still over 85 KB (estimate), leave out "From the newsletters", then
  "Quick hits", replaced by one "More in the full issue: … Read the full issue →" row above the sign-off. Logs the
  estimate; warns if still over budget.
- Tested on all 4 issues: no story (h3) lost, footer + unsubscribe intact; 2026-10-08 ≈84 KB (both left out), 2026-10-03
  ≈75 KB, 2026-09-30 ≈83 KB, 2026-09-27 ≈91 KB (older format, no Quick hits). Word-level diff vs the untrimmed email:
  only the two sections removed and the one line added.
- Merged as PR #24 (04:26 UTC) and deployed; first used by the Thu 2026-10-15 issue (the Digital-Dhaba workflow runs
  `scripts/kit_send_digest.py` from the blog's main). Kush shown before/after screenshots of the 2026-10-08 email.

## 2026-10-08 — New Concept Breakdown (draft): The Tool Call
- PR #25 (STATUS for the email fix) merged.
- `scripts/new_breakdown.py` on Kush's ToolCall.pdf → `content/posts/tool-call/` (4 slides 1080×1350, `tool-call.pdf`,
  `cover.jpg`). Kush's choices: title "What Turns an LLM into an Agent: The Tool Call", URL `/concept-breakdown/tool-call/`,
  transcript typed from the slides (no conversation text; marked CHECK), keep as draft.
- `/breakdown-post`: collapsed transcript (4 scenes), slide alt text, summary 121 chars, description 148 chars,
  "The concept in plain words" 148 words (waiter analogy; no claims beyond the comic except that a separate tool
  does the work), tags generative ai / large language models / ai agents / classroom conversation.
- New tag title `content/tags/ai-agents/_index.md` ("AI Agents", not Hugo's "Ai Agents"), like `generative-ai`.
- Checks: draft build OK (carousel, `<details class="transcript">`, plain words, no TOC); production build leaves the
  draft out; no external links.
- Merged as PR #26 (draft). Published the same day (Kush): PR #27 sets `draft: false` (date 2026-10-08) and removes the
  transcript CHECK comment (Kush approved by publishing; it would otherwise show in the page source). Production build:
  page, homepage breakdown card, `posts.json` (Sunday letter 2026-10-11), sitemap and RSS all include it.

## 2026-10-13 — Sunday letter late (2026-10-11): emails now booked in Kit ahead of time
- PR #27 (publish The Tool Call) merged 2026-10-08 and deployed.
- What happened (Kush: the letter arrived in the afternoon): all three scheduled runs of `weekly-roundup.yml` started
  ~6.5 h late (03:30/04:30/06:00 UTC → 10:13/10:57/12:21 UTC). Logs: the first run found 1 post (The Tool Call) and
  created broadcast 26349622 (ALL SUBSCRIBERS, sent 10:15 UTC = 15:45 IST); both backups logged "SKIP: … already
  exists". Code and safeguards worked; GitHub's scheduler was late (it dropped a run on 2026-10-08).
- Fix: don't depend on GitHub starting on time; run hours early and book the send time in Kit (Kit's scheduled send is exact).
  - Blog `weekly-roundup.yml`: crons Sat 19:00/21:00/23:00 UTC = Sun 00:30/02:30/04:30 IST.
    `kit_weekly_roundup.py`: `send_slot` books the broadcast for 09:00 IST today (`ROUNDUP_SEND_TIME`), or sends now
    if that has passed; `pick` now takes posts dated the 7 days *before* today (previous Sun–Sat), so a post published
    on Sunday after the run goes in the next letter instead of being missed. Checked: no post is dated 2026-10-11, so
    the 18 Oct letter (11–17 Oct) repeats nothing from the 11 Oct letter. Tested `pick` and `send_slot` on example dates.
  - Digital-Dhaba `weekly-digest.yml` (Digital-Dhaba PR #2): crons Wed 19:00/21:00/23:00 UTC = Thu 00:30/02:30/04:30 IST;
    the `check` job and the issue date use IST (Thursday). `kit_send_digest.next_slot` already books Thursday 07:00 IST
    when run earlier that day (tested: a build finishing 00:35–06:59 IST books 07:00; after 07:00 it sends right away).
  - Docs: `docs/NEWSLETTER.md`, `docs/TECH_DIGEST.md`, `CLAUDE.md`, Digital-Dhaba README. actionlint OK on both workflows.
- Merged 2026-10-13 06:48 UTC: blog PR #28 (deployed OK) and Digital-Dhaba PR #2; checked `main` in both repos has the
  new crons. First runs: Digital Dhaba Wed 2026-10-14 19:00 UTC (email 07:00 IST Thu), Sunday letter Sat 2026-10-17
  19:00 UTC (email 09:00 IST Sun).

## 2026-10-13 — Motto "Learn. Build. Explain." reframed: not a sequence
- Why (Kush): the site read as a pipeline (learn → build → explain on every topic). In practice learning is under
  everything and building and explaining are separate outcomes: Concept Breakdown and Learning Notes = learn + explain,
  Build Log = learn + build, Digital Dhaba = learn.
- Tagline unchanged (brand, LinkedIn, SEO). New sub-line under it: "Always learning. Sometimes building. Often
  explaining." (`homeInfoParams.Subline`, `.home-subline` in `home_info.html` / `custom.css`).
- Homepage intro: "I learn, I build, and then I explain" → "Everything starts with learning: some of it I build with,
  some of it I explain in plain words".
- Section cards: 3 → 4 (2×2) labelled Learn (Tech Digest), Learn + Build (Build Log), Learn + Explain (Concept
  Breakdown, Learning Notes). Learning Notes moved from Learn to Explain.
- About: intro line and "How this blog works" rewritten the same way; the learning-loop image (Michael Simmons) is
  replaced by a small HTML diagram (Learn at the base, Build and Explain on top). The image file
  `static/assets/images/how-learning-actually-happens.png` stays in the repo (no longer used on the page).
- `CLAUDE.md` positioning and `PLAN_SITE_REFRESH.md` brand direction updated. Menu, URLs and email subjects unchanged.
- PR #29 (this change + the STATUS/changelog update for PR #28 / Digital-Dhaba PR #2) merged 2026-10-13 10:01 UTC;
  deploy succeeded (10:02 UTC).

## 2026-10-15 — Concept Breakdown: How Does an Agent Remember? (draft)
- New bundle `content/posts/agent-memory/` from Kush's `ContextWindow.pdf` (`scripts/new_breakdown.py`, 4 slides),
  `url: /concept-breakdown/agent-memory/`, `date: 2026-10-15` (→ Sunday letter 2026-10-18), `draft: true`.
- `/breakdown-post`: transcript read from the slides (no conversation text given; `CHECK` comment left), plain-words
  section, SEO fields, slide alt text. Kush approved: `draft: false`, CHECK comment removed.
- PR #30 merged 2026-10-15 11:01 UTC; deploy succeeded (11:02 UTC). Goes out in the Sunday letter 2026-10-18.

## 2026-10-17 — Learning Note diagram
- Kush's diagram "Training leaves a shadow everywhere" added to the Learning Note
  `/learning-notes/training-an-ai-for-one-skill-changes-its-other-answers/`, after "The idea, in my words".
  File `static/assets/images/training-leaves-a-shadow.webp` (resized 1600→1200 px wide, 86 KB), with alt text.

## 2026-10-17 — Learning Note: False Frontiers
- New `content/posts/two-ais-grading-each-other-agree-on-wrong-answers.md` (`/learning-notes/two-ais-grading-each-other-agree-on-wrong-answers/`,
  dated 2026-10-17, published) from Kush's notes on arXiv 2609.39102 (found via Digital Dhaba 2026-10-03).
  Diagram `static/assets/images/two-ais-mark-each-others-homework.webp` (2000→1200 px wide, 48 KB) after "The idea, in my words".

## 2026-10-20 — Concept Breakdown: The Agent Loop
- New bundle `content/posts/agent-loop/` from Kush's `AgentLoop.pdf` + conversation text (`scripts/new_breakdown.py`, 4 slides),
  `url: /concept-breakdown/agent-loop/`, `date: 2026-10-20` (→ Sunday letter 2026-10-25), published (`draft: false`, Kush).
- `/breakdown-post`: transcript from Kush's conversation text (em dashes → commas/colons; speakers per slide), plain-words section,
  SEO fields, slide alt text.

## 2026-10-22 — Digital Dhaba 2026-10-22 missing from the site: dates now mean IST
- **What happened:** the issue was pushed at 22:10 UTC on 21 Oct (03:40 IST on the 22nd) and the deploy ran right away. Its
  `date: 2026-10-22` has no time, so Hugo read it as midnight **UTC**, still ~2 h ahead; with `buildFuture = false` the page was
  left out. No later push → no rebuild. The email (Kit) was unaffected. 2026-10-15 only worked because GitHub started that run late.
- **Fix:** `hugo.toml` `timeZone = "Asia/Kolkata"`: date-only front matter now means midnight IST, before the 00:30 IST build.
  Checked with `hugo --clock 2026-10-21T22:10:00Z`: issue page missing before, built after. Visible dates and `/posts.json`
  (Sunday letter) unchanged; only machine timestamps (RSS `pubDate`, sitemap `lastmod`, JSON-LD) move from `+0000` to `+0530`.
  Also covers posts published early in the IST morning. Needs one rebuild after merge (the merge itself deploys).

## 2026-10-23 — Research notes: decided, not built
- Kush decided to publish selected Digital-Dhaba `research/` explainers (Claude-written, refined with Kush) on the blog
  as **Research notes**: goal = search traffic + more value for Digital Dhaba readers; Kush picks which; they go in the
  Sunday letter; a separate skill will convert a research MD into a page. No links to the private repo's MD files.
- Recorded in `docs/RESEARCH_NOTES.md` (decisions, proposals to confirm, open questions). Nothing built yet.
- Theme fit decided (Kush, same day): under **Learn** beside Tech Digest, not Explain; homepage keeps 4 cards (Tech Digest
  card mentions Research notes); no menu item at first. Pages to update listed in `docs/RESEARCH_NOTES.md`.

## 2026-10-24 — Build Log: Job Sherpa; session wrap-up
- New Build Log entry `content/posts/job-sherpa-open-source-job-search-assistant.md`
  (`/build-log/job-sherpa-open-source-job-search-assistant/`, dated 2026-10-24) + diagram `static/assets/images/job-sherpa-how-it-works.png`.
  PR #38 merged 2026-10-24; deploy succeeded (06:31 UTC). Goes in the Sunday letter 2026-10-25 with The Agent Loop (PR #34).
- PRs #36/#37: Research notes plan (`docs/RESEARCH_NOTES.md`), not built.
- Standing temp branch `claude/adoring-thompson-o24o0b` reset to `main` after PR #38 (it still pointed at the Job Sherpa commits).

## 2026-10-24 — Repo visibility discussed (no change)
- Kush asked about making the public repo private to stop others copying his work. Options A/B/C and notes recorded as
  an open item in `PLAN_SITE_REFRESH.md` STATUS; to revisit. Nothing changed.

## 2026-10-31 — Build Log: Sahayak (dated 2026-11-01)
- New `content/posts/sahayak-ai-linkedin-drafts-not-finished-posts.md` (`/build-log/sahayak-ai-linkedin-drafts-not-finished-posts/`),
  Kush's finished text as given; front matter added (tags, summary, description, `date: 2026-11-01`, `draft: false`).
  Future-dated: Hugo leaves it out until a build on/after 1 Nov IST. In the Sunday letter of 2026-11-08.
- `CLAUDE.md` rule updated: Sahayak is public since this launch; other unreleased projects stay generic.
- STATUS: the 2026-10-25 Sunday letter arrived (broadcast 26589371).

## 2026-11-06 — This week's drafts: Reasoning Models (comic) + Sahayak stealth-month Build Log
- New bundle `content/posts/reasoning-models/` from Kush's `ReasoningMode.pdf` ("The Rough Sheet", 4 slides),
  `url: /concept-breakdown/reasoning-models/`, `date: 2026-11-06`, `draft: true`. Transcript read from the slides (CHECK).
- New `content/posts/sahayak-stealth-month-what-15-posts-taught-me.md` (Kush's text as given),
  `url: /build-log/sahayak-stealth-month-what-15-posts-taught-me/`, `date: 2026-11-06`, `draft: true`.
- Kush's edits, then published (`draft: false`): cost of drafting removed (bullet, "token cost", "₹1 each" in summary);
  "15 posts" clarified as 14 in the stealth month plus the launch post; links to the Sahayak launch post and Job Sherpa;
  CHECK notes removed (both numbers verified: 44,563/52,367 = 85.1%). Comic transcript accepted, CHECK removed.
- Sahayak launch post: "format(s)" → "framework(s)" in Kush's prose (13 places); the quoted LinkedIn draft/published texts
  stay verbatim.
- Stealth-month post: "Insights & Learnings" → "Insights from Others" (2 places; the framework's real name in Sahayak, Kush).
- Stealth-month post: added connections grew from 999 to 1,048 (Kush).

## 2026-11-19 — AdSense removed; Terms & Privacy rewritten
- Kush: not integrating AdSense. Removed the loader from `layouts/_partials/extend_head.html`, the post ad unit from
  `extend_post_content.html` (newsletter box kept), its CSS in `assets/css/extended/custom.css`, `adsense*` params in
  `hugo.toml`, and `static/ads.txt`.
- `content/terms.md` (`/terms/`, URL unchanged) rewritten: it dated from 2023 and described AdSense as affiliate
  commission, claimed an Amazon affiliation (no such links exist), never mentioned the Kit newsletter, and had dead links.
  New sections: Privacy (what's collected; Kit, Google Analytics, Disqus, Google Fonts, GitHub Pages; cookies; your
  choices), How I use AI, Disclosure (no ads/affiliates; own products like Sahayak), Terms of use (copyright, not advice,
  external links, comments). Contact: kush@blogsbykush.com (Kush).
- `CLAUDE.md`, STATUS and `docs/RESEARCH_NOTES.md` updated for no ads.

## 2026-12-04 — Duplicate Digital Dhaba issue 2026-12-04 removed
- GitHub dropped-then-delayed the Thursday 2026-12-03 Digital-Dhaba schedule: no run by 22:00 IST, so the issue was built
  by hand (22:29 IST, emailed 22:34 IST). The three scheduled runs then started more than a day late (Fri 01:34 IST
  onwards); the first saw no "today" issue and built `2026-12-04`, a near-copy, published it here and booked its Kit email
  (broadcast 27448459) for Thu 2026-12-10 07:00 IST. Kush is cancelling that broadcast in Kit.
- Removed `content/tech-digest/2026-12-04/`. Root cause fixed in Digital-Dhaba PR #8: scheduled runs build only on
  Thursday (IST) and only if no issue from the last 5 days exists; a push that only deletes an issue publishes nothing.

## 2026-12-05 — Research notes section built; first note (data centres in space)
- New `/research-note` skill (`.claude/skills/research-note/SKILL.md`) + `archetypes/research-note.md`: converts one
  Kush-picked Digital-Dhaba research file into a labelled Research note (removes private prompt sections, rewrites
  Claude's "I", keeps facts/numbers/✅⚠️ marks/sources).
- New `layouts/_shortcodes/research-label.html` (+ CSS): "Researched and written with Claude, read and checked by Kush",
  research date, Digital Dhaba link, optional Anthropic disclosure.
- New landing `content/research-notes.md` (`/research-notes/`); Sunday letter label "Research Note".
- First note `content/posts/data-centres-in-space-nvidia-spacex.md` from `research/2026-12-05/…` (draft).
- PR #47 merged (section live, note still draft); then Kush: "publish" → `draft: false` (same day), for the 2026-12-06 Sunday letter.
- Pages updated per the plan: homepage Tech Digest card, About, Subscribe, Tech Digest intro, site description,
  `/terms/` (How I use AI), `BLOG_WRITING_RULES.md` §5, `CLAUDE.md`, `docs/NEWSLETTER.md`, `docs/RESEARCH_NOTES.md`.

## 2026-12-05 — Research notes backfill: 9 posts from 11 older Digital-Dhaba research files
- Kush's list, converted with the `/research-note` rules; **dates = the research folder dates** (in sync with Digital Dhaba):
  2026-09-27 stripe-buys-openrouter · 2026-09-29 attention-is-all-you-need · 2026-10-08 giant-open-weight-models ·
  2026-10-17 ai-money-openai-revenue-anthropic-ipo · 2026-10-22 dark-ai-private-ai-chat · 2026-11-19
  google-ai-answers-cut-clicks-all-about-berlin · 2026-11-30 decide-first-then-ask-ai.
- Merged (Kush): 2026-10-23 claude-duet-personal-ai-agents + why-big-tech-launches-same-thing-at-once →
  `personal-ai-agents-and-copycat-launches` (two parts; duplicate timeline, Muse chart, Thurrott quote, OpenClaw,
  "research preview" term and one source kept once). 2026-11-13 → `outages-and-fireworks-breach-one-failure-many-victims`
  from **three** files (Kush chose to include fireworks-ai-breach-notion-chat-transcripts, which the comparison note is
  built on); the comparison note's evidence bullets that repeat Part 1 are summarised in one paragraph.
- Removed private sections ("Good angles", "For an Insights from Others post", "framework:"), rewrote Claude's "I",
  private-repo links → public `/tech-digest/<date>/` (8 Oct, 26 Nov); the 30 Nov note's link to the unpublished Nadella
  research note became plain text. Anthropic disclosure on the AI-money and personal-agents posts.
- Older notes kept as written (Kush): pre-✅/⚠️ format, their "What to watch next" as of the research date.
- Sunday letter 2026-12-06 checked with the script's own `pick`: data centres (5 Dec) + decide-first (30 Nov) only;
  the other 8 are dated before that week, so they're never emailed.
- PR #49 merged (Kush). Follow-up: decide-first's Nadella line now links to the Pragmatic Engineer piece (Kush's link);
  `docs/RESEARCH_NOTES.md` status table, new decisions and 3 open gaps; `CLAUDE.md` "Four skills".
- PR #50 merged. Then (Kush: "go with your suggestions"): `layouts/tech-digest/single.html` "Research notes from this issue"
  strip (notes whose `digest` = the issue; `$` escaped for replaceRE); `digest` on ai-money (10-15), outages/Fireworks
  (11-12), Google AI answers (11-19); `layouts/home.html` keeps Research notes out of "Recent posts". Skill, CLAUDE.md,
  docs/RESEARCH_NOTES.md updated.

## 2026-12-16 — Research note: why some tech products dominate (research only)
- `content/posts/why-some-tech-products-dominate.md` (`/research-notes/why-some-tech-products-dominate/`, date 2026-12-15 =
  research date) from Digital-Dhaba `research/2026-12-15/why-some-tech-products-dominate.md` (124 sources).
- Kush chose **research only**: removed Claude's "My point of view" section, 7 "My view" lines, "Where I land", one
  unsourced "my reading" bullet (Apple), the Skype "(my reading)" cell and one "my inference"; kept "Lessons for product
  managers" (sourced). Two "I saw / I couldn't verify" lines made neutral. `notes/` working files not published.
  Anthropic disclosure (Claude in Excel). Added to PR #51. Skill + docs: new opinion-removal rule.

## 2026-12-16 — Research notes: ⚠️ and ✅ mean the same thing everywhere
- Kush spotted that `/research-notes/` says "Sources marked ⚠️ were seen only through search summaries", which held for
  only 3 of 11 notes. Fixed: landing text reworded to match all formats; ⚠️ removed where it meant a caution (Attention
  "Aged" ×2, Google AI answers "Narrower than it sounds" ×2, labels now bold); data-centres key ✅ = confirmed (was "read
  in full"); archetype + skill rule: ⚠️ only = summary only, ✅ = confirmed, same key line on every note with marks.

## Known deviations from the original MIGRATION_PLAN.md
- **URLs preserved** as `/:categories/:title/` (plan proposed `/posts/:slug/`) — frozen to the live sitemap for zero SEO loss.
- **Assets kept under `/assets/...`** (plan proposed `/images/...`) — avoids breaking indexed image/CV URLs.
- **Built in-repo on `hugo-migration` branch** (plan proposed a separate sibling dir).
- **Linux install + Hugo 0.163.3** (plan assumed Windows winget + 0.140.0).
- Migration script is **Python** (plan used PowerShell — not available on this Linux/WSL host).

## Go-live steps (all done 2026-10-04)
Review locally, switch Pages to GitHub Actions, merge into `main`. Jekyll files removed 2026-10-05 (`_migration/`
kept for audit). Still open: Disqus check on moved posts (`PLAN_SITE_REFRESH.md` → Post-launch checks).
