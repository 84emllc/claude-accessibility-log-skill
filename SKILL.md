---
name: accessibility-log
description: Use when creating or maintaining a site's accessibility statement page or its changelog, when someone ships WCAG/contrast/focus/ARIA/keyboard/alt-text/semantic changes that should be recorded, or when asked whether recent accessibility work was ever logged. Triggers include "accessibility statement", "a11y changelog", "accessibility log", "log an accessibility fix", "update the accessibility page", "did we log that a11y change".
---

# Accessibility Log

## Overview

An accessibility statement is a public conformance claim: the site targets a standard (e.g. WCAG 2.2 AA), is partially conformant, has known limitations, and invites reports. The **changelog on that page is the evidence** for the statement's promise to review "after any significant change." A statement whose log has gone stale is a claim without proof, and drifts into a false claim.

**Core invariant:** the statement's `lastmod` and its changelog move together. Ship accessibility work → add a log entry → bump `lastmod`. Never one without the others.

## Three jobs

Pick by what the request needs. They are independent.

### 1. Author — scaffold the statement page

A complete statement has six sections, in this order:

1. **Conformance status** — target level, a partial-conformance sentence, a link to the changelog.
2. **How we work toward accessibility** — bulleted practices (semantic HTML, heading order, text alternatives, keyboard access, contrast, visible focus).
3. **Known limitations** — honest gaps, plus how to get the content another way.
4. **Feedback** — the contact path for reporting a barrier.
5. **How this site was assessed** — self-assessment vs third-party audit, and review cadence. Distinguish a documented *intent* (a project rule saying "target WCAG 2.2 AA") from an actual *assessment* (a scan or audit was run). Intent alone is not conformance: write "self-assessment, partially conformant" and never claim a tested-AA result the site never tested.
6. **Changelog** — the log, newest-first, grouped by month.

Prose lives in the page. The log lives wherever the format renders best (a data file for Hugo, inline for plain Markdown). See `examples/`.

### 2. Detect — find shipped-but-unlogged accessibility work

Sweep the project's **durable records** for accessibility changes newer than the log's most recent entry, then diff against what the log already contains. **If no log exists yet (greenfield), the baseline is the full history** — drop the `--since` bound and sweep everything.

- **Git history (always):**
  ```bash
  git log --all -i --since="<newest log entry date>" \
    --grep='accessib\|a11y\|wcag\|contrast\|aria\|focus\|keyboard\|screen reader\|alt text\|semantic\|label' \
    --pretty=format:'%h %ad %s' --date=short
  ```
  Read the diffs of matches — a commit message mentioning "contrast" may be marketing copy, not an AA fix. Confirm before logging.
  **The grep list alone will miss real work.** Accessibility ships inside feature commits whose message carries no a11y token ("paginate results", "listing feedback widget", "state grouping"). The grep cannot match those. So also **diff a broad recent-commit window** — `git log --all --since="<date>" --pretty=format:'%h %s'` then `git show` the feature/fix commits — and grep the added lines for a11y markers (`aria-`, `role=`, `tabindex`, `:focus`, `alt=`, `prefers-reduced-motion`, target-size rules). Grep hits are a starting set, not the whole set.
- **Other stores, if present:** CHANGELOG, release notes, GitHub releases and merged PR descriptions, the issue tracker (GitHub issues, Trello, Jira, Linear), build/day summaries, `docs/`. If the project has an MCP-backed knowledge base or docs store (for example a KB or docs search tool exposed over MCP, if your environment has one), sweep that too. These are also where an accessibility log might *already* live outside the repo — check before concluding none exists.

Two failure modes to guard against, both seen in real audits: (1) accessibility work ships folded inside a feature or fix commit ("fix: header icons visible on mobile" is a contrast fix; "paginate results" adds `aria-current` and target sizing) — the message won't say "a11y", so read the diffs of nearby commits, not just grep hits. (2) The record you're checking may itself be stale, so "not in the changelog" is not proof "not shipped" — trust the git history over the log.

Report the gap: which accessibility changes shipped but were never logged.

### 3. Append — write entries in house style

- **Plain language, user-facing.** Say what a person gains, not the mechanism. "Site search now announces results to screen readers," never "added `aria-live` to the Pagefind drawer." No tool or spec jargon (`axe-core`, `aria-live`, `label-title-only`) in entry text.
- **Tag vocabulary:** `Added`, `Fixed`, `Changed`. Nothing else.
- **Newest-first**, grouped in month blocks (`June 2026`). New month → new block at the top.
- **One shipped change = one entry.** Collapse several related commits into a single user-facing line.
- After writing entries, **bump the statement's `lastmod`** to the edit date.

## Quick reference

| Task | Do |
|---|---|
| New site needs a statement | Author: six sections + empty/seed log |
| "Did we log the July a11y work?" | Detect: git-grep since newest entry, diff against log |
| Shipped an AA fix | Append: one plain-language entry, correct tag, bump `lastmod` |
| Entry wording | User benefit, not mechanism; `Added`/`Fixed`/`Changed` only |

## Common mistakes

- **Jargon in entries.** The log is read by the public, including the people who filed the barrier. Mechanism names help no one.
- **Logging without bumping `lastmod`** (or vice versa) — breaks the statement↔log integrity the whole page rests on.
- **Logging a commit without reading its diff.** "contrast" in a message is not proof of an AA fix.
- **Treating git as the only record.** Accessibility work is often described in a build summary or KB doc and never spelled out in a commit message.
- **Inventing a conformance level.** Match what the site actually assessed against; don't claim AA the site never tested. A documented "we target AA" rule is intent, not a passed audit.

## Two data models

The output markup is the same everywhere (a heading per month, a list of entries). What differs is where the log lives:

- **Log-as-prose** — statement and log in one file, log hand-authored. Portable; use for docs, READMEs, a plain Markdown or static-HTML page. The whole pattern:
  ```markdown
  ## Changelog

  ### June 2026

  - **Fixed** Color contrast raised to AA across the site.
  - **Added** Accessibility statement page.
  ```
- **Log-as-data** — prose in the content file, log in a structured data file, a template renders it. Use when the build separates content from templates (Hugo, Eleventy, most static-site generators). **Default to this model when the repo already centralizes shared content in a data directory** (a `data/` dir, `_data/`, a `site.json`) — match the convention already in the repo rather than introducing a one-off prose page. Getting the content-vs-template separation right is the thing agents get wrong; the worked example covers it. In a multi-site or multi-page build, one data file rendered by one shared partial keeps every surface in sync. **Split prose from log across sites:** the statement *prose* is site-facing content, so it lives per site (each site's `content/` and nav/menu); the *log* stays shared as one data file, unless a site's known limitations genuinely differ, in which case that section is per-site too.

## Example

`examples/hugo/` is one complete, worked instance of the log-as-data model, derived from 84em.com's live files: TOML front-matter prose (`index.md`), the log as `accessibility_log.json`, and the partial that renders it (`accessibility-log.html`).

**It is an illustration, not a template. Do not copy it verbatim.** The prose, conformance level, known limitations, and log entries are 84EM's and describe 84em.com. Adapt every line to the actual site: its real assessed conformance level, its real limitations, its real shipped changes. Copying the entries verbatim would state false facts about a different site.
