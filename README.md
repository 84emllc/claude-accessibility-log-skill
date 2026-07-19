# Accessibility Log Skill

[![CI](https://github.com/84emllc/claude-accessibility-log-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/84emllc/claude-accessibility-log-skill/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/type-agent%20skill-8250df.svg)](https://agentskills.io/specification)

An agent skill for creating and maintaining a website's accessibility statement page and the changelog on it. It treats the changelog as the evidence behind the statement's public conformance claim: when accessibility work ships, the log gets an entry and the statement's `lastmod` moves with it, so the claim never drifts into an unbacked one. The skill covers three independent jobs: authoring the statement page from a canonical six-section structure, detecting accessibility work that shipped but was never logged by sweeping a project's durable records, and appending entries in a plain-language, user-facing house style.

Built by [84EM](https://84em.com) for use with Claude Code and other agent harnesses that load [Agent Skills](https://agentskills.io/specification).

## What is in here

| Path | What it is | License |
|------|------------|---------|
| `SKILL.md` | The skill: the statement/log concept, the three jobs (author, detect, append), the two data models (log-as-prose vs log-as-data), and the entry house style | MIT |
| `examples/hugo/` | One complete worked instance of the log-as-data model: statement prose (`index.md`), the log as a JSON data file (`accessibility_log.json`), and the partial that renders it (`accessibility-log.html`), plus a README explaining how the three files connect | MIT |

## Install

**Claude Code (personal skill):** clone and symlink into your skills directory.

```bash
git clone https://github.com/84emllc/claude-accessibility-log-skill.git
ln -sfn "$(pwd)/claude-accessibility-log-skill" ~/.claude/skills/accessibility-log
```

The skill is then discoverable by its `name` and `description` frontmatter. No build step is required.

## Usage

Invoke the skill when you are creating or maintaining an accessibility statement page or its changelog, when someone has shipped WCAG, contrast, focus, ARIA, keyboard, alt-text, or semantic changes that should be recorded, or when you need to answer whether recent accessibility work was ever logged. The skill routes to one of three jobs:

- **Author** a statement page with the six canonical sections: conformance status, how the site works toward accessibility, known limitations, feedback, how the site was assessed, and the changelog.
- **Detect** shipped-but-unlogged accessibility work by sweeping durable records (git history first, then release notes, pull requests, issue trackers, and docs) and diffing them against the log. Because accessibility often ships folded inside feature commits whose message carries no accessibility keyword, the skill has you read the diffs of a broad recent-commit window, not just keyword matches.
- **Append** entries in the house style: plain user-facing language (what a person gains, not the mechanism), the tags `Added` / `Fixed` / `Changed`, newest-first monthly blocks, then bump the statement's `lastmod`.

The worked example in `examples/hugo/` is an illustration derived from 84em.com's live files. It is not a template: adapt every line to the real site, including its actual assessed conformance level and its own shipped changes. Copying the entries verbatim would state false facts about a different site.
