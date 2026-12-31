# CLAUDE.md — longevity-command-center

Repo-local facts only. Everything else lives in
`G:\My Drive\Claude\BillSeery\00_Global\GLOBAL_INSTRUCTIONS.md` (ventures, naming, compliance)
and `RUNBOOK_MENU.md` (procedures). **Do not copy those files here — pointers only.**

Venture `05_Longevity`. Live at **https://longevitycommandcenter.com** (Netlify, auto-deploys
on push to `main`). `longevitycommandcenter.netlify.app` is a *different site* — never touch it.

## Compliance — non-negotiable, verify before any content change

- **Educational only, never medical advice.** Nothing on this site may claim to treat, cure,
  prevent or mitigate any condition.
- **Every page carries the LCC block from `00_Global/LEGAL_DISCLAIMERS.md`** at the top of its
  `<footer>`. 10/10 pages were compliant as of 2026-08-25 — keep it that way when adding a page.
- `finance.html` and `index.html` additionally carry the *not investment advice* block, because
  they show fund figures. **Any other page that shows fund or market figures carries it too**
  (Bill, 2026-11-24), e.g. `blog-biotech-mutual-funds-vs-longevity-funds.html`, in its footer
  right after the LCC block. Do not add it site-wide; a securities disclaimer on a page about
  senolytics is noise that makes every disclaimer easier to ignore.
- ⛔ **Never reference Bill's FL licences (insurance G164863, real estate 3333692) anywhere on
  this site.** Neither is a securities or medical licence.
- Never fabricate figures, studies or citations. Every number on the nutrition page is computed
  from `histamine_data.json`, not copied.

## No-touch zones

- **`finance.html` is machine-written** by `.github/workflows/weekly-update.yml` every Tuesday
  morning ET (cron `52 12 * * 2`; GitHub queues scheduled runs, so the time drifts). Do not
  hand-edit it, and always work from a freshly pulled clone — a stale local copy
  will clobber a week of updates.
- `VC_DATA` in `finance.html` (the private funds) is the one hand-maintained part of that page. Every
  claim carries its sources. `.github/workflows/funds-check.yml` re-checks it against published
  reporting every Wednesday and proposes changes as a `content/funds-check-<date>` PR, never a push.
- `news_data.json` is likewise written by the weekly update (public RSS via `feedparser`).
  To keep a hand-picked item through the weekly rebuild, add it to `pinned_news.json`
  (same 8 fields), never to `news_data.json` — a hand edit there lasts one week.
- ⚠️ **Do not add an `ANTHROPIC_API_KEY` secret.** The news path is RSS and needs no key. An
  earlier version silently skipped the news step for three weeks because that secret was assumed
  to exist. A successful run is one whose commit message reads `news refreshed (N items)` and
  which touches `news_data.json`.

## Conventions

- **LF line endings.** `.gitattributes` enforces `text=auto`; it was added 2026-08-29 after CRLF
  churn produced a 19,106-line diff that buried a real 68-line change. If every file shows as
  modified with symmetric insert/delete counts, run `git diff --ignore-all-space` — if it comes
  back empty it is line-ending churn, and the fix is to rewrite to LF, not to commit.
- **A nav change touches 9 pages plus `sitemap.xml`.** Never edit one page's nav alone.
- `og:image` must be an **absolute** URL on the custom domain, or every social card breaks
  silently.
- The Crosscheck Kitchen is self-hosted at `tools/histamine-kitchen/`. Its data is built, not
  hand-written — provenance in `tools/histamine-kitchen/build/usda/`. It was called the Histamine
  Kitchen until 2026-09-11; the rename is **display-name only** — the folder and the live URL
  `/tools/histamine-kitchen/` deliberately stay as they are, so no redirect is needed.
- `tools/histamine-kitchen/index.html` is **generated** from `build/histamine_kitchen_template.html`
  by `build/build_histamine_kitchen.py`. Any edit to the built file must be made in the template
  too, or the next build silently reverts it.

## Open work

Nothing outstanding as of 2026-09-11. Both items that used to sit here had already landed:
the netlify.app 301 is in `netlify.toml`, and the ketosis layer is complete — K data, the K
ceiling and badges in the tool, `nutrition.html` section 04, and both home cards.

One decision from that work is worth not re-litigating: the tool shows a net-carb **band, not
grams per serving**. Only 16 of 278 recipe ingredient rows carry a weight, so a per-serving
figure would have to be invented. The 55 entries marked **per 100 g** (cinnamon, bay leaf and
the like) show their real number but are excluded from the count of 52 foods that break
ketosis, because a threshold measured per 100 g describes the jar, not the spoonful.

## Working agreement

Draft, do not ship. Nothing goes public without Bill's explicit "ship it". Commits and pushes are
Bill's from GitHub Desktop or an approved Claude Code run — never through the Cowork device
bridge, which leaves a `.git/index.lock` GitHub Desktop cannot clear.

## Content auto-merge (GLOBAL §8a)

Who may merge is set by GLOBAL_INSTRUCTIONS §8a: a content-only PR merges itself once its
required checks pass; every other PR needs Bill. Never merge by hand, never use `--admin`.
One exception (Bill, 2026-12-31; GLOBAL core §8): the Thursday "Weekly SEO + hashtag + groups
review" task merges its own `seo-weekly-*` and `go-links-*` PRs once every check on the head is
green on GitHub and the PR is mergeable: metadata and wording only (titles, descriptions, H1,
intro) or new `/go/` redirect pages; squash, head SHA pinned, never `--admin`. Nothing else.
The gate is `.github/workflows/content-automerge.yml` (classification and the auto-merge
switch), `site-checks.yml` (`playwright`, `compliance-grep`) and `content-rules.yml`, with the
logic in `.github/checks/`. `python .github/checks/classify.py --git main HEAD` shows how a
branch would be classified. It stays off until `main` requires all four checks.

What keeps a post a content PR, learned from the classifier:
- **Start every new post from `_templates/blog-post.html.tpl`.** Its header comment lists the rules.
  (`netlify.toml` 404s `/_templates/*`; Python on Windows needs `PYTHONUTF8=1` to run the checks.)
- **No `BlogPosting` or other new JSON-LD.** Only a pure FAQPage block is content. Existing posts
  keep their BlogPosting blocks; don't touch them.
- **No per-post `<style>` or `<script>`.** Post styles live in `style.css` under `.post-page`
  (the template's `<main>` class). The Google tag snippet is site-wide and stays byte-for-byte.
- New pages need exactly one CTA, marked `data-cta` (the template's `.post-next` link; any class
  containing `cta`, a `btn` link or a form would count as another), the LCC block verbatim, and a
  `## Sourced figures` table in the PR body (`# | Figure | Source | Link`) listing every number.
- A new post's PR is the page, its `blog.html` card, its `sitemap.xml` entry and its OG image.
  These are code and go in their own PR: the `netlify.toml` 301 for `/blog-<slug>.html`, the
  `blog.html` ItemList JSON-LD entry, and the `pinned_news.json` item.
- Edits to existing pages stay out of `<head>`, `<nav>` and `<footer>`. `news_data.json`,
  `pinned_news.json`, `finance.html`, `tools/` and anything that takes money or markets
  PrecisionNutrition (GLOBAL §6a item 9) are code — Bill merges.
