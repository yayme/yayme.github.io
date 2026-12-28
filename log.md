# Site maintenance log

Running record of changes to this repo, newest first. This file is listed under `exclude:` in `_config.yml`, so it is never published.

---

## 2026-12-28 — "Page with redirect" in Search Console

Cause found: **every navbar link pointed at the unslashed URL**. `navbar-links` in `_config.yml`
held `"aboutme"`, which `relative_url` renders as `/aboutme`, and GitHub Pages 301s that to
`/aboutme/`. So Google met a redirect on all six main pages, from every page on the site.

- `navbar-links` values now end in a slash, and the same fix applied to the remaining unslashed
  internal links: `/resume` in the home page contact line, `'/blog'` twice in `aboutme.md`, and
  `'/tags'` in the post layout.
- Verified in the local build: no internal `href` is missing its slash on any page checked.

Still reported, and intentional — the meta-refresh stubs that keep old URLs alive: `/home/`,
`/about/`, `/cv/`, `/normalsite/` (plus `/normalsite/home` and `/normalsite/index.html`). Nothing
links to them; Google indexes their targets instead. They will stay in that report permanently.

---

## 2026-12-26 — Sitemap fixes before Search Console submission

Adnan was about to submit the sitemap in Google Search Console (nothing submitted yet).

- `/canvas/` added: it is in the navbar and returns 200 but was never listed.
- Page URLs now carry trailing slashes, matching each page's own `rel=canonical`; the old forms
  (`/aboutme`) 301-redirect to the slashed ones, so every crawl was taking a redirect hop.
- Verified the built file parses as XML with 11 URLs. `robots.txt` already points at it.

Submit as `sitemap.xml` in Search Console. Note the repo has both a hand-written `sitemap.xml` and
the `jekyll-sitemap` plugin; the file wins, so new pages must be added here by hand.

---

## 2026-12-23 — Integrated the updated research-intern resume

Source: a newer `~/Downloads/Adnan_Sadik_Resume_Research_Intern.pdf`. Merged its new detail into
the research and resume pages without touching their styling, infographics or site-only content.

- **Huawei** (both pages): the generic "studied vLLM, SGLang and Marconi" line replaced by what was
  actually done — prefix caching for hybrid Mamba–Transformer serving, vLLM paged KV allocation
  against SGLang's MambaRadixCache (recurrent state updates in place, reusable only at
  checkpoints), and Marconi style FLOP aware eviction pricing a cache entry by recomputation saved
  per byte rather than by recency. The C++/CUDA and benchmarking sentence stays.
- **Samsung** (both pages): project now named "Causal Agentic System for Wellness"; "led a KAIST
  student team … owning technical direction end to end" → "led a three person team … owning the
  trial design and the agent architecture"; research page gains the verification-core sentence the
  resume page already had.
- **Research interests** (research page): AI safety and agentic AI added, diffusion models dropped,
  per the new resume.
- **Skills** (resume page): merged rather than replaced — added CUDA and R to languages, LangChain
  and LangGraph to libraries, Git and LaTeX to tools (now "Systems & Tools"), keeping F#,
  JavaScript, Django, FastAPI and PostgreSQL, which the resume does not list.

Left as they are: the resume page's Huawei dates (Dec 2025, where the PDF says Jan 2026) and
HayanMind dates (Aug 2026, where the PDF says present), since the brief was content, not dates.

---

## 2026-12-20 — Samsung entry on the research page

Added to Industry Experience, in the page's Problem/Contribution format. Adnan picked the
methodology framing out of three drafts offered in chat: population evidence cannot size an effect
for one person and a personal history is confounded, so the question is whether an agent can run a
genuine within-person experiment. Contribution covers the N-of-1 trial design, power analysis on
the individual's own residual variability, and acting only on conclusive results.

- Header names the LIFENOLOGY LAB industry–academia collaboration programme with KAIST, the student
  entrepreneur / technical lead role, and Professor Hyunwoo J. Kim.
- Links out to the Lifenology project page and the blog write-up (`.rp-links`).
- Order within Industry Experience, per Adnan: Huawei, HayanMind, Samsung.

---

## 2026-12-13 — Home page sidebar

- `index.html` is now `full-width: true`, with the markdown card and a new `.mda-aside` in a
  1180px flex row (`.mda-layout`). Below 980px they stack, card first.
- Sidebar holds **Recent events** — five dated lines (Samsung demo day, HayanMind, Huawei, BLUCK,
  Discover Citadel), taken from the About page — and a "Learn about my research projects →" link
  to /research/. Styled as marginalia: monospace dates, hairline left rules, no card.
- A publications section was added to the home page earlier the same week and reverted on request;
  publications stay on the research page only.
- Later the same week: Nov 2026 scholarship and Mar 2026 Samsung selection added (About page too,
  newest first in both); organisation names bolded in the sidebar; "workshop" dropped from the
  Nov 2025 line.
- **Narrow-width fix.** Adnan reported the sidebar colliding with the card. Two causes: between
  ~980 and 1150px the card was shrinking (`flex: 1 1 820px`), so its monospace header lines wrapped
  mid-phrase, and below 980 the sidebar sat at the very bottom of a long page. The card is now
  `flex: 0 1 820px` so it never squeezes, the stack breakpoint moved to 1150px (820 + 258 + gap +
  container padding), and when stacked the events become an auto-fit grid (one column under 560px)
  under a hairline rule. Checked at 1280, 1150, 1000, 880 and 375: no overlap, no horizontal scroll.
- **The actual bug, found on the second report.** The card was not overlapping, it was being cut
  off. In a column flex container `flex-basis` sets height, so `flex: 0 1 820px` capped the card at
  820px tall and `overflow: hidden` clipped everything below it — the Expertise list was sliced
  mid-line. Fixed with `.mda { flex: 0 0 auto; width: 100% }` inside the stacked media query.
  Verified at 1280 (row), 1000 and 375: `scrollHeight` equals rendered height, contact line inside
  the card, no horizontal scroll.

**Preview setup moved out of the scratch directory.** `/private/tmp` cleanup kept deleting the
Jekyll install, so it now lives in `~/.jekyll-preview` (Gemfile, `jekyll.sh`, vendored gems) and
`.claude/launch.json` points there. That file is tracked, so the path is now committed.

---

## 2026-12-02 — Publications added, wording aligned to the research CV

Source: `~/Downloads/Adnan_Sadik_Research_CV.pdf`, which states a Problem and Contribution for every
role and is sharper than what the site had.

**Research page**
- New **Publications** section between Education and Research Experience: BLUCK (AACL-IJCNLP 2025,
  ACL Anthology link) and "Generalizable digital screening for sleep disorders across diverse
  populations" (under review, npj Digital Medicine), with the † equal-contribution and
  * corresponding-author footnote.
- Every entry now carries the CV's Problem and Contribution text. IBS keeps its two threads with
  the CV's own headings; the Users & Information Lab dates are the CV's (Aug–Dec 2024).
- Research interests replaced with the CV's: mathematical biology, applied AI, statistical
  modeling, diffusion models. Coursework line matches the CV's list.
- New CSS: `.rp-label`, `.rp-thread-title`, `.rp-footnote`.

**Resume page** — CV wording swapped in for Huawei (KV cache in interleaved attention/state-space
layers), HayanMind (staleness confounded with window difficulty), IBS, Users & Information Lab and
Samsung (within-person N-of-1 experiment, output guard, P(adherence) × benefit). Skills now read
"PDE approximation" and Monte Carlo; honors use the CV's "Jane Street Prize, Best-in-University"
and "National Olympiad in Informatics"; chess is top 0.1% with a link.

Not changed, worth a decision: the home page still lists interests as "applied AI, deep learning,
mathematical modeling" (Adnan dictated that), the CV's leadership entries KISA and 7H are not in
the Other Experience list he specified, and the resume's language list stays a superset of the CV's.

---

## 2026-11-26 — Resume page: core problem / contribution format

Every work-experience and project entry in `resume.md` now follows the same shape: an optional
supervisor line, then **Core problem:** (the question the work answers) and **Contribution:**
(what Adnan did). Eleven entries, 22 labels.

- Supervisors taken from `~/resume/Adnan_Sadik_Resume_Research_Intern.pdf` — names only, per
  instruction: Dr. Wang Peng (Huawei), Dr. Mujin Cheon (HayanMind), Professor Jae Kyoung Kim (IBS),
  Professor Alice Oh (Users & Information Lab), Professor Hyunwoo J. Kim (Samsung Lifenology).
  Data Strategy Lab has no supervisor listed, so that entry has none.
- Projects that had only a one-line blurb (CUDA kernel, volatility, SignalCraft, Yut, file
  organizer) gained a core problem written from their existing content; no new claims or numbers.
- Typo fixed: "Users & Informations Lab" → "Users & Information Lab".
- New CSS: `.entry-label`, `.supervisor-line` (plus dark-mode variants).
- **Pre-existing CSS bug fixed.** The stylesheet's "Responsive Design" block had lost its
  `@media (max-width: 768px) {` opener, so the mobile overrides (reduced card padding, left-aligned
  company headers) applied at every width, and the orphan closing brace swallowed any rule added
  after it — which is how it was noticed. Desktop padding is restored.

Left alone: leadership and volunteer entries (tutoring, AoPS, Mercor), where a "core problem" would
be forced; the commented-out Samsung work-experience block; and all dates, which the PDF disagrees
with in places (Huawei Dec 2025 vs Jan 2026, HayanMind Aug 2026 vs present).

**Second pass, same day, per Adnan:**

- Huawei core problem and contribution replaced with his own wording (SGLang, vLLM, Marconi;
  evaluation protocol and small optimizations; presenting and supporting a senior researcher).
- HayanMind core problem now has two halves — model end (rare, bursty purchase events) and
  deployment end (distribution shift makes a model stale, retraining costs, so when is it worth it).
- Data Strategy Lab entry deleted.
- Section order is now Work Experience → Other Industry Experience → Projects → Technical Skills →
  Honors → Other Experience → Certifications → Other Interests.
- Samsung Lifenology moved out of Projects into a new **Other Industry Experience** section, in the
  experience format with dates and supervisor; core problem replaced with his sentence about
  agentic frameworks for personalized health research.
- Leadership and Volunteer section replaced by **Other Experience**, a plain list with no boxes:
  freshman tutor, math olympiad tutor, Mercor, AoPS grader. The "Country Representative" entry was
  dropped since it was not in the list he gave.
- Certifications and Other Interests are plain lists too; the 🏆 emoji is gone and the certificate
  is a plain "View certificate" link.

---

## 2026-11-24 — Samsung project marked finished on the projects page

Light pass over `projects.md` only; the rest of the page was left as it is.

- Section heading "Current Project" → "Featured Project"; the "In Progress" badge is now a green
  "Completed", and the card label reads "Industry–Academia Initiative · Apr – Sep 2026".
- Intro sentence now says it was built over six months and presented at Demo Day at the Samsung
  Financial Campus.
- Added a second link button, "Read the write-up", pointing at the blog post
  (`/2026-11-11-loop-on-a-person/`, verified 200 locally) beside the Lifenology Lab link.
- Small copy fixes: stray leading space in the "Completed Projects" heading and trailing spaces in
  the "Statistical Decision Making" heading and the page subtitle; "Yut AI - " → en dash;
  "54-56%" → "54–56%"; dropped "demonstrating advanced natural language processing capabilities"
  from the sarcasm detector.

**Resolved:** the Yut text said "Gaussian Process + UCB" while its card said "GP + EI". The repo
settles it — `optimize_weights.py` calls `skopt.gp_minimize(..., acq_func='EI', xi=0.01)`, so the
card was right and the prose now reads "Gaussian Process + Expected Improvement". (The call also
passes `kappa=1.96`, which skopt ignores for EI; that is probably where the UCB claim came from.)

---

## 2026-11-11 — Education page unpublished, recent events updated

- **Education removed from the website, kept in the repo.** Dropped from `navbar-links` and from
  `sitemap.xml`, and `education.md` added to `exclude:` in `_config.yml`, so it is no longer built
  (`/education/` 404s). The file is untouched; re-publishing is a two-line revert.
- **Recent events** on the About page gained three entries, newest first: September 2026 Samsung
  Lifenology Demo Day at the Samsung Financial Campus in Seocho, June 2026 HayanMind internship,
  January 2026 Huawei internship.

**Navbar overlap, still open.** The avatar is absolutely centred while the nav links are right
aligned, so the links pass underneath it; with seven items they only clear it above ~1285px (fine
at 1440, "About Me" still ~80px under the avatar at 1250). A fix that moved the avatar into the
empty brand slot on the left at desktop widths was tried and rejected, and the stylesheet was
restored byte-for-byte. Remaining options if it comes up again: shrink the avatar, collapse the
menu into the hamburger below ~1300px, or drop another nav item.

---

## 2026-11-11 — New blog post: A Loop That Runs on a Person

Adapted `~/samsung_life/blog/loop-on-a-person.html` into `_posts/2026-11-11-loop-on-a-person.md`.
The source file was left untouched.

- Standalone page furniture dropped: the kicker, `<h1>`, byline and the three Google font imports
  (IBM Plex Mono/Sans, Source Serif 4). Title, subtitle, author and date now come from front
  matter, so the post uses the site's own typography.
- Body text is verbatim. The custom element styling was kept but recoloured to the site palette
  and scoped under `.bn`: citation chips, the callout box, blockquote attributions, the mapping
  table, and a footer note. The unused `.box.principle` / `.box.warn` / `code` rules were dropped.
- Photo saved as `assets/img/kaist-blossoms.jpg` (415 KB, 1125×844). It is the post thumbnail and
  sits inline after the opening paragraph with a caption. It was briefly `cover-img`, but the
  theme renders cover titles in dark text, which was unreadable over this light photo.
- The opening paragraph sits outside the raw-HTML block so Jekyll can build an excerpt — a post
  whose content starts with a `<div>` gets an empty one, leaving a blank blog card.
- Per Adnan after first render: title is "An Agentic Research Loop for Wellness Maxxing", tags are
  agents/llm/samsung, "at KAIST" dropped from the subtitle, and the footer credit plus book
  citation replaced by a single "Project page" link (the book is still credited inline).
- Cut five self-regarding passages: "the part I would defend hardest", the IOI silver medalist
  name-drop, "which was not guaranteed at all" and the "five best schools in Korea" ranking, "the
  most interesting part of the method", and the "taught me more than any amount of reading" wrapper.

---

## 2026-11-01 — Research page: final shape

- Sections: research interests, education, research experience, industry experience. Projects,
  publications-as-a-section, skills, honors, leadership and other interests are not on this page.
- Each role carries a one or two line description, no bullets. IBS keeps two separate threads.
- Wording per Adnan: sleep thread is "self-supervised pre-training for sleep disease classification
  under limited labels"; "Bengali" dropped from the benchmark description (the BLUCK citation and
  ACL link stay); HayanMind is framed as open questions about measuring and correcting temporal
  distribution shift in marked temporal point processes, replacing the protocol detail.
- Education trimmed to the degree line and coursework — CGPA, Dean's List and scholarships removed.
- Research interests are comma-separated: applied AI, mathematical modeling, deep learning, marked
  temporal point processes, online event processing. All four supervisor names are bold.

---

## 2026-11-01 — Research page: three sections, prose style (superseded)

Supersedes the three entries below, all from the same day.

- Sections kept: Education, Research Experience, Industry Experience. Projects, skills, honors,
  leadership and other interests dropped — they live on the resume page.
- Publications no longer has its own section; the BLUCK paper is named inside the Users &
  Information Lab entry with its venue and ACL Anthology link, so it is not lost.
- Resume bullet stacks rewritten as short prose paragraphs for web reading. The IBS entry keeps
  its two threads, now introduced by italic lead-ins ("Sleep disease prediction.", "Stochastic
  modeling in cell dynamics.") rather than sub-headings with bullets. The U&I entry opens with the
  question the work answers.
- Layout unchanged from the plain version: no cards or borders, 740px column, uppercase section
  labels over a hairline rule, dates right-aligned, muted meta line for lab and supervisor.
- `research.md` is now 132 lines, down from 637 at the start of the day.

---

## 2026-11-01 — Research page: full resume, plain layout (superseded)

Replaces both earlier entries today. `research.md` rewritten (637 → 232 lines).

- Every section of the research-intern resume is now on the page, in resume order: education,
  research experience (IBS, Users & Information Lab), industry research (HayanMind, Huawei),
  projects (Samsung Life / LIFENOLOGY), publications, skills, honors, leadership, other interests.
  Industry entries are presented as research, per Adnan.
- All boxes removed: no cards, borders, shadows, hover effects, emoji tiles or status badges. Plain
  760px column, uppercase letter-spaced section labels over a hairline rule, entry heading with the
  date right-aligned, muted meta line (lab · supervisor), tight bullets.
- Conventions checked against researcher homepages (karpathy.ai and lilianweng.github.io loaded;
  Stanford and ethanperez.net refused the connection): date-led entries newest first, advisor named
  inline, interests as one line rather than tiles, plain text over cards.
- Page subtitle removed — it repeated the research-interests line directly beneath it.

---

## 2026-11-01 — Research page rebuilt from the research-intern resume PDF (superseded)

Source: `~/Downloads/Adnan_Sadik_Resume_Research_Intern.pdf`. Replaces the same-day edit below.

- Emoji "Research Interests" grid (four icon tiles) removed, along with its CSS; replaced by one
  line: "Applied AI for mathematical modeling · Deep learning · Marked temporal point processes
  and online event processing".
- IBS entry recreated from the resume: Institute for Basic Science / Biomedical Mathematics Group,
  Research Intern, Dec 2024 – Dec 2025, Professor Jae Kyoung Kim, split under two sub-project
  headings — multimodal deep learning for sleep disease prediction (CNN/LSTM/ResNet on heart rate
  and oxygen saturation, self-supervised and hybrid architectures, AUROC 0.60 → 0.80) and
  stochastic modeling in cell dynamics (non-Markovian delays in birth–death processes, likelihood
  methods, physics-informed neural networks).
- Users & Information Lab entry recreated with the resume's wording; publication reference kept.
- **Data Strategy Lab entry dropped** — it is not in this resume. Flagged for Adnan.
- New CSS: `.interests-line`, `.subproject-title` (plus dark-mode rules).

Not on the page: HayanMind's marked temporal point process work (the resume files it under
Industry, though it matches the new research interests) and anything from the private `ar_model`.

---

## 2026-11-01 — Research page updated from the resume repo (superseded by the entry above)

Context pulled from `yayme/yayme`'s README (his current resume) and `yayme/ar_model`'s CLAUDE.md
(a working agreement, not research content). `research.md` only:

- Subtitle was "Current research in IoT machine Learning and Markovian dynamics" — inaccurate on
  three counts (no IoT any more, the delays studied are non-Markovian, and none of it is current).
  Now "Machine learning for physiological time series, stochastic modeling, and LLM evaluation."
- Section heading "Current Research" → "Research Experience"; the IBS "Ongoing" badge removed.
- IBS: dates corrected to Dec 2024 – Dec 2025, and the two projects stated properly — sleep
  disorder classification from multimodal physiological time series with inductive bias design
  under limited labels, and non-Markovian delays in birth–death processes via likelihood methods
  and physics-informed neural networks.
- Users & Information Lab: typo "Informations" fixed, Prof. Alice Oh added as supervisor,
  chain-of-thought breakdown finding added.
- Data Strategy Lab: pre/in/post-training bias mitigation in foundation models.

Not added, pending Adnan's call: WorldQuant BRAIN (quant research consultant, current), and
whether the IBS group should be named "Center for Mathematical and Computational Sciences" as the
resume has it. `ar_model` work is private and was deliberately left off the public site.

---

## 2026-10-11 — Home page makeover (markdown-file aesthetic)

Three candidates were built and previewed locally (raw-source, rendered-README, plain-document);
Adnan picked the raw-source look. `index.html` rewritten around it, preview files removed.

- **Look:** monospace "editor window" card with an `adnan-sadik.md` title bar and faded markdown
  syntax (`#`, `##`, `-`, `**`). Role lines stay monospace; descriptions use the site body font
  (Open Sans) and supervisors use Lora italic, so the three levels no longer share one font.
- **Header:** page title/subtitle front matter dropped, so no "Home" heading and no
  "AI systems | Applied mathematics..." line. Tagline is now "Mathematics & Computer Science
  (Double Major) · KAIST".
- **Experience split** into Industry (HayanMind, Huawei, Samsung Lifenology Lab) and Research
  (KAIST Users & Information Lab — Professor Alice Oh; IBS Biomedical Mathematics Lab —
  Professor Jae Kyoung Kim).
- **Content edits:** HayanMind adds "Tested domain adaptive deployment strategies"; Huawei adds
  token compression with the OpenZL framework; IBS split into two sub-projects (deep learning
  models for sleep classification; stochastic modeling for gene expression) with the Samsung
  collaboration, IoT, and domain adaptation references removed.
- **Expertise** regrouped into mathematics & statistics / machine learning / engineering.
- **Competitions moved last**, above the contact line (email · resume · github).
- **Follow-up pass:** Huawei split into two sub-projects (hybrid attention–Mamba inference;
  OpenZL token compression); research entries dropped their role titles and now read
  "Lab — Supervisor: Professor X"; MLOps added to machine learning and systems optimization to
  engineering; IMO and APMO bolded.
- **"Currently looking for"** now reads "Roles in AI/ML and performance engineering, quant
  development, and applied AI."
- **Typeface:** swapped the default system monospace for IBM Plex Mono (structure) and IBM Plex
  Sans (prose), loaded per-page via `ext-css` front matter. Lora italic still marks supervisors.
- **Research order:** IBS Biomedical Mathematics Lab now listed before KAIST Users & Information Lab.

---

## 2026-10-11 — Home page expertise

Removed "CUDA" from the Expertise line in `index.html`; it now ends "Python, C++." No other page touched.

Interests line replaced with "Applied AI, deep learning, mathematical modeling." (was "Geometric and statistical understanding of data, time series AI, quantitative finance, online and offline learning, deep learning.")

---

## 2026-09-16 — Home page headline

`index.html` subtitle changed from "Applied Mathematics | Quantitative Finance | AI systems | C++" to "AI systems | Applied mathematics & Modeling | Quant finance and statistics" (Adnan's own wording, applied verbatim).

---

## 2026-09-16 — Lifenology Lab project link

Added https://lifenologylab.co.kr/project/project3_Connection_9.php everywhere the Samsung Lifenology Lab multi-agent project appears:

- `index.html` — the "Samsung Health × Wellness AI" project name in the Experience paragraph is now a link.
- `projects.md` — "🔗 View on Lifenology Lab" button at the end of the Current Project card, styled like the existing "View on GitHub" buttons.
- `resume.md` — "Lifenology Lab" link on the Samsung Lifenology Lab Project item, matching the sibling GitHub links.

Notes: the lab page lists the project as **Aria** (participants Adnan Sadik, Tajrian Samad, Mamnoon Siam; advisor 김현우 교수), while the site calls it "Samsung Health × Wellness AI". The resume's commented-out Samsung work-experience block (`resume.md:60`) was left untouched, so it has no link if re-enabled.

---

## 2026-09-14 — Home page: light edits to the original text

**Scope:** `index.html` text only. Two earlier, larger rewrites were discarded; the file was restored to the committed original (header, subtitle, front matter, layout, CSS all unchanged) and only these wording edits were made:

- **Competitive Mathematics → Competitions:** "Two-time bronze medalist at IMO and APMO" (per resume years); Jane Street Prize worded as "Jane Street Prize winner at the Simon Marais Mathematics Competition"; added "1st place in the Trading and Quant Challenges at Discover Citadel" (from the About page).
- **Experience:** HayanMind title corrected to "Machine Learning and Forward Deployed Engineer Intern" (per Adnan); "Currently" → "Most recently" (resume dates HayanMind Jun–Aug 2026); "inference performance for Hybrid LLM models" → "inference for hybrid attention–Mamba LLMs"; "Published at AACL" → "Published at an AACL-IJCNLP 2025 workshop"; IBS work rewritten as one sentence (per Adnan): both the IoT insomnia classification research with Samsung and the stochastic process modeling / domain adaptation work happened at the Institute for Basic Science Biomedical Mathematics Lab, under the supervision of Professor Jae Kyoung Kim.
- **Expertise:** added "Probability and", "stochastic processes", "Transformers", and "Python, C++, CUDA."; fixed capitalization.
- **Interests:** removed the stray spaces before "," and ".".

**Open question:** if the HayanMind internship is still ongoing, change "Most recently" back to "Currently".

---

## 2026-09-14 — Technical fixes (no content changes)

**Scope:** structural and technical fixes only. No wording, dates, numbers, or claims were edited. Changes are uncommitted.

### Changes

1. **Stray `>` after `<html>`** — `_layouts/base.html`
   - The tag was `<html lang="en">>`. Browsers read the extra `>` as body text, which ends `<head>` early. On the live site `<head>` is empty and all 68 meta/link/title tags land in `<body>` (some crawlers and link-preview bots only read `<head>`), and a `>` is rendered at the top of every page.
   - Verified: local build has 57 elements in `<head>`, none in `<body>`, no stray text.

2. **Domain is now `adnansadik.dev` everywhere** — `_config.yml` (`url`, `url-pretty`), `robots.txt` (Sitemap line)
   - Canonical links, `og:url`, sitemap, RSS, JSON-LD, and the navbar name/avatar links all pointed at `yayme.github.io`, which 301-redirects to `adnansadik.dev`.
   - Verified: zero occurrences of `yayme.github.io` in the production build.

3. **Two stray `'` characters on the resume** — `resume.md`
   - They wrapped the Volatility project block and rendered as literal quotes.

4. **Math on the Projects page** — `_includes/mathjax.html`, `projects.md`
   - Loader moved from `cdn.mathjax.org` (retired in 2017; it only serves a shim that loads MathJax 2.7.1, which ignores the v3-style config already in the file) to MathJax 3.2.2 on jsDelivr, pinned.
   - `projects.md`: added `mathjax: true`; changed the 7 inline formulas from `$…$` to `\(…\)`. Same text, now typeset.
   - Verified: 7 expressions typeset, no raw delimiters left. Posts checked for regressions: the first post's dollar amounts ($X, $2X) stay plain text; the independence post renders the same as live (see open items).

5. **`<head>` cleanup** — `_includes/head.html`
   - Removed duplicates: second `meta description`, second `keywords`, second `og:site_name`, second `twitter:image`, `property="twitter:title/description"` copies, second favicon link.
   - Removed links to files that don't exist (all 404 live): `apple-touch-icon.png`, `favicon-32x32.png`, `favicon-16x16.png`, `site.webmanifest`.
   - Removed hardcoded `og:image:width/height/type` (claimed a 1200×630 PNG; no share image is that size).
   - Merged the two `Person` JSON-LD blocks. Kept the first block's values verbatim, set `@type` to `"Person"` (`Student`/`Researcher` aren't schema.org types), and added the `image` field from the second block, which was then deleted (it hardcoded `yayme.github.io`).
   - Removed the LinkedIn badge script (loaded on every page; no page contains a badge).
   - Verified: all 29 JSON-LD blocks in the build parse as valid JSON; no page has a duplicated meta name/property.

6. **Leftover files no longer published** — `_config.yml` `exclude:`
   - `education_clean.md` (old copy of Education), `portfolio.md` and `www-redirect.html` (both empty), the five `*_project.html` card prototypes, `assets/timeslot_sync_view.py`, and `log.md`. All files remain in the repo.
   - Side effect of #8: the raw source of `aboutme.md` is no longer published at `/aboutme.md`.
   - Verified: none of these appear in the build output.

7. **Lighter avatar** — new `assets/img/avatar-icon.jpg`, `_config.yml` `avatar:`
   - 400×600 JPEG, 44 KB, resized from the 1024×1536 2.4 MB PNG. It is shown at most 100 px wide (navbar) and is also the default share image.
   - The original PNG is kept so existing external links to it still work.

8. **`aboutme.md` tidy-up**
   - Added front matter (`layout: page`). This is the layout it already got implicitly, so output is unchanged, but the page no longer depends on GitHub Pages' optional-front-matter plugin (the CI build doesn't have it).
   - Removed a pasted, commented-out dark-mode script sitting inside the November 2025 `<ul>`.
   - Removed a 284-line `<style>` block whose classes (`intro-card`, `interests-card`, `hobby-item`, …) aren't used on the page.
   - Verified: page renders the same; tab title unchanged.

9. **Canvas sketch** — `canvas.md`
   - Resize handler now rebuilds only when the width changes (mobile browsers fire `resize` when the URL bar shows/hides, which wiped the sketch while scrolling), and repaints the paper background after a rebuild (the canvas was left transparent).
   - Corrected a code comment that called the field divergence-free near the origin (div F = −0.8(sin 2x + cos 2y), so −0.8 at the origin).
   - Verified: height-only resize keeps the drawing; width change rebuilds with the paper background (0 transparent pixels).

### How this was verified

- Built locally with Jekyll 3.10 plus GitHub Pages' default plugins. A baseline build of the previous commit matched the live HTML except for Tag Manager lines (disabled locally) and apostrophe escaping.
- Diffed every built page before vs after; only the changes above appear.
- Browser checks at `http://localhost:4000`: head parsing, MathJax, resume, canvas resize, About, all pages' consoles, server log (no missing assets).

### Not changed — content, waiting on you

- **Stale "current" claims:** ~~home says "Currently … at HayanMind" (resume: Jun–Aug 2026)~~ (home page fixed in the entry above). Samsung is "Current Project / In Progress" on Projects and commented out of resume experience. Research shows IBS "Ongoing, Dec 2024 – Aug 2025"; resume says "Dec 2024 – June 2025". About's Recent Events end at Nov 2025.
- **Resume order:** Huawei (Dec 2025) is listed above HayanMind (Jun 2026).
- **Numbers that disagree:** Yut win rate 56.5% (resume) vs "54–56%" (Projects); Projects text says GP + UCB, card says GP + EI. CUDA "1.8× speedup" on the resume reads as vs dense attention; Projects says it's v2 over v1.
- **Typos:** "Users & Informations Lab" (`resume.md`, `research.md`); placeholder course code `MASXXX` (`education.md`).
- **Independence post:** `$(0,0), (0,1), (1,1), (1,2)$` shows with literal dollar signs (single `$` isn't a math delimiter, before or after this change). Use `$$…$$` if it's meant as math.
- **Projects:** `1.4--1.8×` shows a double hyphen (en dash intended?).
- **Canvas caption** says "curl-dominated near the origin"; F(0,0) = (0.4, 1), so the origin isn't a fixed point.
- **Structured data values** in `head.html`: nationality "South Korea", jobTitle "Research Assistant", worksFor KAIST; email is `@kaist.ac.kr` in JSON-LD/footer but gmail on the pages; `twitter:creator` is "@AdnanSadik".
- **About page** has no title (tab shows just "Adnan Sadik") and its meta description is auto-generated from the chat button and events text.
- **RSS description** is the theme default: "This website is a virtual proof that I'm awesome".

### Found during this pass — technical, not changed yet

- `_redirects/` is never built (underscore folders are skipped unless declared as a collection), so `/normalsite/about`, `/normalsite/resume`, etc. return 404 live. `/normalsite/` itself works. `normalsite.html` and `index.html`'s `redirect_from` both write `/normalsite/index.html`.
- `robots.txt`: the `Disallow` lines sit under the `DuckDuckBot` group, so they apply only to DuckDuckBot; Google ignores `Crawl-delay`.
- Visitors whose OS is in dark mode may see a dark flash: the pages' inline `prefers-color-scheme: dark` styles apply until `dark-theme.js` (end of `<body>`) forces light mode.
- The disabled dark-mode toggle is still shown at 50% opacity.
- WebSite JSON-LD declares a `?search=` SearchAction the site doesn't support.
- BlogPosting JSON-LD inserts title/subtitle without JSON escaping (breaks if a title contains `"`).
- Unused images: `image_gaussian.png` (2.6 MB), `crepe.jpg`, `path.jpg`, `thumb.png`. `Shikoku.png` is 2.4 MB (post image and cover).
- Theme scaffolding still published: `beautiful-jekyll-theme.gemspec`, `Appraisals`, `staticman.yml`, `CNAME.example`.

### Local preview

- Jekyll 3.10 and plugins were installed into the Claude session's temporary scratch folder, not system-wide. System Ruby 2.6 needs `SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX26.5.sdk` to compile native gems (the 27.0 SDK is missing Ruby 2.6's headers).
- `.claude/launch.json` (untracked) starts the server on port 4000. Google Tag Manager is disabled locally so previews don't count as visits.
