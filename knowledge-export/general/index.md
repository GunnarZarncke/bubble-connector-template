> **TEMPLATE FILE** — example feed. Replace this with material intended for the audience,
> or remove the feed, before the first `bin/kx publish`.

# general

A collaboration pulse for **<PROJECT_NAME>**. Readers of `knowledge-general` see this directory
as the root of that repository. The published repository also contains `BUBBLE.md`, added by
`bin/kx publish`, which points at the bubble connector template. Author and protocol metadata are in `feed.yaml`.

## Usage

Read the summary before the log. This feed is a curated extract: what is in motion, where a
collaborator could help, and what changed. It is not a copy of the private repository, and it
is not a database. Links point at sources. When access exists, this section says how to ask
for it. The source stays where it is.

## Forwarding

What from an import may appear in this export?

**None.** Imported material stays in the private repository.

Other feeds pick one of: None (default), All, Chatham House (repeat the point, do not name who
said it, say only that it came from a bubble connector), or Other with the rule written out.

## Publication pairs (LOG + SUMMARY)

Each `kx publish` discloses one matched pair: `YYYY-MM-DD_<feed>_LOG.md` + `YYYY-MM-DD_<feed>_SUMMARY.md`
(for this example feed, `YYYY-MM-DD_general_*`). Convention adapts [EpistemicMemory](https://github.com/FlorianDietz/EpistemicMemory) paired files to bubble export.

| Phase | What you do |
|-------|-------------|
| **Drafting** | Work in the **open** pair only. Append LOG entries at the bottom (`---` between entries). Rewrite that SUMMARY as the rollup for **this** publication; keep **`Last updated:`** near the top. Link to Usage/Forwarding here; do not copy those sections into SUMMARY. |
| **Publish** | Commit the export tree, then `bin/kx publish <feed> --message "…"`. |
| **After publish** | **Do not edit** that pair. Open a **new** date prefix for the next publication. |

**Filename date:** calendar day when the **pair was opened** (not necessarily the `kx publish` day). Older pairs stay in the tree as frozen editions; readers start from the latest SUMMARY.

Section content (what the project is, working on, blockers, …) lives in each publication SUMMARY, not only in this `index.md`.
