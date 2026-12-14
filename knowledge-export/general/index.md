> **TEMPLATE FILE** — example feed. Replace this with material intended for the audience,
> or remove the feed, before the first `bin/kx publish`.

# general

A collaboration pulse for **<PROJECT_NAME>**. Readers of `knowledge-general` see this directory
as the root of that repository. The published repository also contains `BUBBLE.md`, added by
`bin/kx publish`, which points at the bubble connector template. Author and protocol metadata are in `feed.yaml`.

## Usage

Read `SUMMARY.md` first. `CHANGELOG.md` lists what the owner wants readers to notice; git history shows every change. This feed is a curated extract: what is in motion, where a
collaborator could help, and what changed. It is not a copy of the private repository, and it
is not a database. Links point at sources. When access exists, this section says how to ask
for it. The source stays where it is.

## Forwarding

What from an import may appear in this export?

**None.** Imported material stays in the private repository.

Other feeds pick one of: None (default), All, Chatham House (repeat the point, do not name who
said it, say only that it came from a bubble connector), or Other with the rule written out.

## Files: SUMMARY + CHANGELOG

[`SUMMARY.md`](SUMMARY.md) is the current state: rewrite it in place when something changes and
keep **`Last updated:`** near the top. Link to Usage and Forwarding here; do not copy those
sections into it. [`CHANGELOG.md`](CHANGELOG.md) is optional: one running, append-only file for
the whole feed, where an entry the owner chose goes at the bottom before a publish (`---` between
entries) saying what readers should notice. It is a selection, not a complete record, so a
missing entry means nothing. Git history keeps every published edition, so readers can diff any
two of them.
The current-state SUMMARY follows [EpistemicMemory](https://github.com/FlorianDietz/EpistemicMemory); `CHANGELOG.md` is almost an EpistemicMemory LOG, but a selection rather than the complete record.

To publish, commit the export tree, then run `bin/kx publish <feed> --message "…"`.

A long SUMMARY may be split into several files by topic, linked from `SUMMARY.md`. Do not split
by audience: everyone who can read this feed sees every file in it. Material for a different
audience needs its own feed.

Section content (what the project is, working on, blockers, …) lives in `SUMMARY.md`, not only in this `index.md`.
