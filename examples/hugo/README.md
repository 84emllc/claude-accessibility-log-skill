# Hugo example — log-as-data model

One complete, worked instance of an accessibility statement whose changelog lives in a structured data file and is rendered by a template. Derived from 84em.com's live files.

**This is an illustration, not a template. Do not copy it verbatim.** The prose, the WCAG 2.2 AA conformance level, the known limitations, and every changelog entry are 84EM's and describe 84em.com. Copying them into another site would state false facts about that site. Adapt every line to the real site: its actual assessed conformance level, its actual known limitations, its actual shipped changes.

## The three coordinated files

| File | Role | Lives in a real Hugo project at |
|---|---|---|
| `index.md` | Statement prose (six sections). TOML front matter carries `lastmod`. | `content/accessibility-statement/index.md` |
| `accessibility_log.json` | The changelog as data: `intro` + `months[]`, each with `label` and `items[]` of `{tag, text}`. Newest-first. | `data/accessibility_log.json` |
| `accessibility-log.html` | Partial that renders the data file into the `#changelog` section the prose links to. | `layouts/partials/accessibility-log.html` |

## How they connect

- The prose's Conformance status and Known limitations sections link to `#changelog`.
- The layout that renders `index.md` invokes the partial, which emits `<section aria-labelledby="changelog"><h2 id="changelog">Changelog</h2>…</section>` — that `id` is the link target.
- The partial reads `hugo.Data.accessibility_log`, so editing the JSON is the only step needed to add an entry; the template loops it.

## The invariant this models

When accessibility work ships: add an entry to `accessibility_log.json` **and** bump `lastmod` in `index.md`. The statement promises review "after any significant change" — the log is the proof, and `lastmod` is the date of that review. One without the other makes the page lie.
