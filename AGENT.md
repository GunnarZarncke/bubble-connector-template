# Agent entry point

Read **`AGENT_INSTRUCTIONS.md`** and follow it. That file is the source of truth for this
knowledge base — folder layout, LOG/SUMMARY convention, git workflow, and privacy rules.

---

## Extend this file (optional)

Add project-specific rules below. The project may be one person's or a shared one. Keep Bubble
Connector behavior in `AGENT_INSTRUCTIONS.md`; use this file for how the agent should work in
general (coding style, verification, scope discipline).

**Suggested starting point — Karpathy's four principles** (from
[Andrej Karpathy's observations on LLM coding pitfalls](https://x.com/karpathy/status/2015883857489522876);
packaged e.g. in [andrej-karpathy-skills](https://github.com/jason-wjs/andrej-karpathy-skills)):

1. **Think before coding** — state assumptions, surface tradeoffs, ask when confused.
2. **Simplicity first** — minimum code that solves the problem; nothing speculative.
3. **Surgical changes** — touch only what you must; no drive-by refactors.
4. **Goal-driven execution** — define success criteria; loop until verified (e.g. tests pass).

<!-- Paste or adapt Karpathy-style guidelines here when you extend this file. -->

## Fork decisions

<!-- Sharing knowledge is sensitive: record choices here only after the owner explicitly answers
     or confirms fast path — never infer from install alone.
     Until the answers are written here, ask before changing these instructions
     and before the first kx create, kx publish, or kx add-reader.

     Write the block in the same turn you receive the answer, and tell them this filename.
     If they switch path, replace the old Path line in that same turn.
     A fast-path confirmation records the publishing defaults in one pass.
     An import-only answer records the feed, when to refresh, and epistemic integration,
     and not the publishing choices, until they later pick walk through or fast path.

     Shape to fill in:
     - Path: Import only, Walk through, or Fast path
     - Feed: the URL, for an import
     - Refresh: start of a conversation, when you update this project,
       only when they ask, or the moment they named
     - Epistemic integration: Keep separate, Draft, I maintain it, or Other
       Draft is the default. Draft follows Draft rules in AGENT_INSTRUCTIONS.md.
     - Instructions changed: their answer, or "no changes"
       `bin/kx import` and `bin/kx refresh` commit locally and do not push.
     - Publishing, if they chose it:
       - Integration: Copy, Submodule, Fork and clone, or Custom
       - When to refresh imports (same four answers)
       - When to save and publish exports (ask for both, save then ask before publish,
         fully automatic, or other)
       - Which export sections are in (working on, blockers, ideas, insights, updates,
         conversation extracts, and any others they selected)
       - Forwarding: None, All, Chatham House, or Other
-->
