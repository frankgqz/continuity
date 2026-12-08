# INDEX.md — the map (read first)

<!-- ROLE: the front door. Map only — thread STATE lives in the thread files;
     this list says what is live. Maintained by the agent in-session; the
     dream retires completed lines from Active threads and prunes aged thread
     entries (never the map half, never new entries). -→

## Map
- `MEMORY.md` — agent operating notes (hot; injected every session).
- `USER.md` — user profile (hot; injected every session).
- `cold-user.md` / `cold-memory.md` — middle tiers (read on demand; the
  dream's demotion sinks).
- `deep-user.md` — frozen deep tier (rarely read; the archive exception).
- `threads/` — conversation handoffs ("bubbles"): theme files, not folders.
  Naming: mirror the project folders where they exist (works.md <→ works/);
  remaining themes are topic-based. Dated titled entries with a STATUS
  (ACTIVE / PARKED / COMPLETED).
- `dreams/` — daily maintenance journals (the dream's diary, one file/day).
- `pending/` — the flagged queue (optional): deep questions and thorny
  topics that deserve a deeper pass than the day gave it. The dream sweeps
  a few per run, writes dated receipts in the diary, and pans handled items
  to an archive subfolder.
- **Thread file anatomy (threads files ONLY — project AGENTS.md + notes use
  plain markdown):** `**Key points:**` living digest at the top (scales with
  content); dated entries below as `##` headings — structure, never marked;
  their sub-points carry the marks (mark + one space; 1-space indents).
  Durable project detail → the project's AGENTS.md.
- **Marks:** `!` must-not-lose · `?` unknown / unsettled / friction /
  contested — settles only when a resolution is visible (a decision or
  completion; then `✓`, then prunable) · `→` next action · `✓` done
  (one-line resolution); also `-` spine (the rare line that must survive a
   skim). No mark = neutral, the default. Optional word-tags
  (`? contested: ...`). Shape rules: marks HANG at column 1 (mark field
  + one space = text at column 3); wrapped lines indent 1 = column 2 (the whisper
   column, never 6;
  4-space lead = code block); marks are positional — a glyph at column 2+
   is prose, and a wrap line never begins with one; `→` not `>` (blockquote); rank numbers `1:`
  not `1.` (list trigger steals the highlight). Arc: `?` → `✓`. Dream hygiene: nightly evidence-only
  correction of resolved-but-unmarked marks; a `?` never flips on silence.
  Never flags idleness.

## Active threads
- `threads/<name>.md` — what is live (one line each; completed drop off).