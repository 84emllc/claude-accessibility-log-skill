# AGENTS.md

Instructions for agents and human contributors working in this repository.

## What this repo is

A single agent skill (`SKILL.md`) for authoring and maintaining a website's accessibility statement page and its changelog, plus one worked example (`examples/hugo/`) showing the log-as-data model.

## Hard rules

1. **The statement and its log move together.** This is the skill's core invariant, and any change to the skill must keep teaching it: shipping accessibility work means adding a log entry and bumping the statement's `lastmod`, never one without the other. Do not weaken or remove this.

2. **Entry text stays plain and user-facing.** The house style forbids tool and spec jargon (`axe-core`, `aria-live`, `label-title-only`) in changelog entries, because the log is read by the public, including the people who filed a barrier. Keep examples and guidance in that voice. The tag vocabulary is exactly `Added` / `Fixed` / `Changed`; do not add tags.

3. **The example is an illustration, not a template.** `examples/hugo/` is derived from 84em.com's live files and describes 84em.com. Its "do not copy verbatim" warning must survive edits. If you update the example, keep it internally consistent (the prose links to `#changelog`, the partial emits that `id`, the JSON is valid and newest-first) but never present it as copy-paste-ready for another site.

4. **Do not hardcode a private environment.** This skill is public. Keep record-source examples generic (git, release notes, pull requests, issue trackers, docs). Reference a specific internal tool or path only as a clearly-labeled optional example, never as a required step.

5. **No emdashes** in authored files (`SKILL.md`, `README.md`, `AGENTS.md`, `CHANGELOG.md`). Use hyphens.

6. **Keep `SKILL.md` within budget.** Anthropic's skill-authoring guidance caps the body at 500 lines; this skill is far under. If it grows, split reference material into separate files rather than bloating the body. CI runs markdownlint on every push and PR.

## Conventions

- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`). Semantic Versioning. Keep a Changelog.
- GitHub Actions pinned to commit SHAs, not moving tags.
- Do not commit generated junk.
