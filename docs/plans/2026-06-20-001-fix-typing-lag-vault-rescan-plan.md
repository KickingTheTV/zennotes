---
title: "fix: Typing lag from self-write full-vault rescan"
type: fix
date: 2026-06-20
status: ready
depth: standard
origin: none (solo planning from in-session diagnosis)
---

# fix: Typing lag from self-write full-vault rescan

## Summary

Typing in a large vault (~20k notes) lags because every debounced note save echoes back through the file watcher and triggers a **full-vault `refreshNotes()`** — a recursive disk re-list, an IPC serialization of all ~20k note metadatas, a wholesale replacement of the `notes` array, and a re-run of the Sidebar/NoteList work — on **every typing pause**. The save is debounced (`PATH_SAVE_DEBOUNCE_MS = 350`) and the watcher adds `awaitWriteFinish` (~120ms), so each time you pause long enough for the save to fire, the echo lands ~120ms later and its main-thread work stalls the keystrokes that follow. Across a real editing session (which is full of sub-second pauses) this fires constantly. The work is entirely redundant: `persistNote` already patches the edited note's metadata synchronously from `writeNote`'s return value before the echo arrives.

This plan makes a note **content edit** do work proportional to the one changed file. It is scoped to **Option A** (renderer-side, contained, low-risk) and is deliberately structured so the larger **Option B** (main-process incremental index + delta IPC) drops in cleanly as follow-up. No editor, markdown-rendering, virtualization, or runtime-migration changes.

---

## Problem Frame

**Symptom:** Editing a note in a 20k-note vault stutters on a recurring ~350ms cadence. Obsidian (also Electron) handles the same vault smoothly, so the runtime is not the cause.

**Root cause (traced in-session):**

1. Keystroke → `EditorPane` `updateListener` → `updateNoteBody` schedules a debounced save (`PATH_SAVE_DEBOUNCE_MS = 350`). *(Fine.)*
2. `persistNote` calls `writeNote` → `fs.writeFile`, then **already patches the single note's metadata in place**: `notes.map(n => n.path === meta.path ? { ...n, ...meta } : n)` (`packages/app-core/src/store.ts`, `persistNote`, ~line 4141). After this, the in-memory `notes` array and the content buffer are authoritative.
3. chokidar is watching the vault and fires a `change` event for the file we just wrote (`apps/desktop/src/main/watcher.ts`, ~lines 119–121) — our own write echoes back.
4. The renderer's `applyChange` handler **unconditionally calls `refreshNotes()`** for any note event (`packages/app-core/src/store.ts`, `applyChange`, ~lines 3986–3987).
5. `refreshNotes()` → `listNotesFromBridge()` (`store.ts:194`, → `window.zen.listNotes()`): the main process walks the whole vault tree and serializes ~20k `NoteMeta` objects (title, excerpt, tags, wikilinks) back over IPC; the renderer then replaces the `notes` array (~lines 3863–3867), forcing the Sidebar tree rebuild + NoteList filter/sort over all entries.
6. The existing self-write guard (`store.ts`, ~line 4059, `lastWrittenByPath`) sits **after** `refreshNotes()` — it only prevents the content buffer from being clobbered; it does nothing to stop the rescan.

So the redundant full rescan, not the editor, is the lag. It is invisible at 100 notes and brutal at 20k because its cost scales with vault size while firing on the typing hot path.

---

## Requirements

- **R1** — A `change` event that is the echo of our own debounced save must not trigger a full-vault re-list (`window.zen.listNotes` / `listNotesPage`) or a wholesale `notes`-array replacement.
- **R2** — A genuine external `change` to a single note must keep the Sidebar entry for that note correct (title, excerpt, tags, mtime) without re-listing the whole vault — whether or not the note is open in a pane.
- **R3** — All existing correctness behaviors must be preserved: the don't-revert-last-keystroke echo guard, open-Tasks-tab rescan on change, and record-page database re-sync.
- **R4** — File-set–changing events (`add`, `unlink`), folder events, and `vault-settings` events keep their current full-refresh behavior (correct and off the hot path).
- **R5** — The change is confined to `packages/app-core/src/store.ts` `applyChange` plus tests; no new IPC, no new index structure (those belong to Option B).

---

## High-Level Technical Design

The fix restructures the **note `change`** branch of `applyChange`. Everything else in `applyChange` is unchanged.

Hot-path cost, before vs. after (per self-write echo, 20k vault):

| | Disk walk | IPC payload | `notes` array | Sidebar/NoteList |
|---|---|---|---|---|
| **Before** | full recursive re-list | ~20k `NoteMeta` | full replace | full rebuild |
| **After (self-write)** | none | none | untouched | no rebuild |
| **After (external 1-note)** | 1 file read | 1 `NoteContent` | 1 entry patched | re-render of affected rows only |

`applyChange` note-`change` decision flow after the fix:

```mermaid
flowchart TD
  A[applyChange: note change event] --> B[read the single changed note once]
  B --> C[run cheap side-syncs:<br/>Tasks rescan if Tasks tab open,<br/>DB re-sync if open DB references path]
  C --> D{self-write echo?<br/>lastWrittenByPath == disk body}
  D -- yes --> E[return — persistNote already synced<br/>content + metadata. No refresh.]
  D -- no --> F[targeted patch:<br/>update this note's entry in notes via map,<br/>update open buffer if note is open]
  F --> G[return — no full re-list]
```

`add` / `unlink` / `folder` / `vault-settings` / `database` / `comments` events do **not** enter this branch and retain their current handling (full `refreshNotes()` where applicable).

> Directional guidance for reviewers, not implementation specification — prose and the per-unit Approach fields are authoritative where they disagree.

---

## Key Technical Decisions

- **KTD1 — Fix in the renderer (`applyChange`), not the main process.** The self-write marker (`lastWrittenByPath`) already lives in the renderer and `persistNote` already patches metadata there, so the smallest correct surface is the renderer. Main-process echo suppression is deferred to Option B.
- **KTD2 — Reuse `persistNote`'s existing single-note patch pattern** (`notes.map(n => n.path === meta.path ? { ...n, ...meta } : n)`, `store.ts:~4141`) rather than introducing an index or map. Zero new abstractions; Option B is where an incremental index is introduced.
- **KTD3 — Scope the optimization to `change` events only.** Only `change` is the typing hot path (writing an existing file). `add`/`unlink` change the file set, are rare, and full refresh there is correct and cheap relative to frequency.
- **KTD4 — Source the external-change metadata from a single `readNote(path)`.** `NoteContent extends NoteMeta` (`packages/bridge-contract/src/ipc.ts:399`), so the one read `applyChange` already performs for open notes yields fresh metadata for free. A lighter meta-only IPC (`getNoteMeta`) is an Option B optimization; reading one file is negligible against a 20k re-list.
- **KTD5 — Preserve all existing side-syncs unconditionally.** The redundant work is exactly and only the full re-list; the echo guard, Tasks rescan, and database-page sync stay.
- **KTD6 — Render-time sort is unaffected.** NoteList sorts from metadata at render time (`packages/app-core/src/components/NoteList.tsx`, `orderedFiltered`/`orderRef`, which caches and only re-sorts on structural/view change), so patching an entry's `mtime` in place lets sorted views reorder correctly while manual (`noteSortOrder === 'none'`) order is preserved by in-place replacement.
- **KTD7 — A single-file `readNote` on each change event is necessary; only the full refresh is removed.** (Revised during implementation — the original "compare against the in-memory buffer to skip the read" idea is **unsafe**.) The watcher event carries no body, so the renderer cannot distinguish our own echo from a genuine external edit without comparing the *on-disk* body to `lastWrittenByPath`; comparing against the in-memory buffer would miss an external edit that arrives while the buffer happens to equal the last-written body. Reading one file is cheap; the cost eliminated is the whole-vault re-list + ~20k-meta IPC. Suppressing the echo at the source — the main process — is the Option B follow-up that removes even this single read.
- **KTD8 — The self-write marker is one-shot.** `lastWrittenByPath` is currently set but never cleared, and U2 removes the periodic full-refresh that used to eventually correct a wrongly-suppressed edit. So the fix clears the marker on a matched echo (`lastWrittenByPath.delete(path)`): it correctly drops exactly the one echo of our write, honors a *later* external edit that restores the same body, and bounds the map's memory growth. `awaitWriteFinish` coalesces a write into a single echo; the existing "disk differs from buffer" guard still protects against a stray duplicate.

---

## Scope Boundaries

**In scope (Option A):**
- Carve note `change` events out of the blanket `refreshNotes()` in `applyChange`.
- Self-write echoes short-circuit before the refresh.
- External single-note changes use a targeted metadata patch.
- Tests + a typing-burst regression guard.

### Deferred to Follow-Up Work (Option B — the clean follow-up this plan is shaped for)
- Main-process **incremental in-memory metadata index**: update only the affected entry on a watcher event; serve `listNotes` from cache.
- **Delta IPC events**: emit the changed `NoteMeta` (new event or extended `VaultChangeEvent`) instead of full-vault snapshots; renderer applies deltas.
- **Main-process self-write echo suppression**: don't emit watcher events for our own writes (removes the echo entirely; complements KTD1).
- Targeted handling for `add`/`unlink` (append/remove a single entry instead of full refresh).
- Dedicated lightweight `getNoteMeta(path)` IPC so external changes don't read the body (KTD4 optimization).

**Non-goals (outside this fix's identity):**
- Editor/CodeMirror or markdown-rendering pipeline changes.
- Sidebar/NoteList virtualization changes.
- Changing the save debounce interval.
- Any runtime migration (Tauri/Swift). The diagnosis is explicit that the runtime is not the bottleneck.

---

## Implementation Units

### U1. Short-circuit self-write watcher echoes before the full vault refresh

**Goal:** Eliminate the typing-lag storm — a note `change` event that is the echo of our own debounced save must not trigger `refreshNotes()`. (R1, R3)

**Requirements:** R1, R3, R5

**Dependencies:** none

**Files:**
- `packages/app-core/src/store.ts` — `applyChange` (restructure the note-`change` branch; the blanket `refreshNotes()` is at ~lines 3986–3987, the existing echo guard at ~line 4059)
- `packages/app-core/src/store.test.ts` — new tests

**Approach:** Divert at the **top of the note-handling section** — do not "fall through" to the existing flow. Today a single `Promise.all([get().refreshNotes(), …vault-settings…])` (`store.ts:~3986`) runs for every note event, then `const state = get()` (~3999) is read *after* the refresh, and the side-syncs + `open` guard + buffer update follow as one entangled linear flow. Restructure so: `vault-settings` keeps its `Promise.all` arm; `add`/`unlink`/`folder`/`database`/`comments` keep their current handling; and note `change` events take a **new branch that does not call `refreshNotes()`**.

In that branch: (1) read the single changed file once and compare its on-disk body to `lastWrittenByPath.get(ev.path)` (per KTD7) to tell our own echo from a genuine external edit. (2) Capture `const state = get()` here, with no preceding `refreshNotes()`; the `folders`/`paneLayout` rewrite the old refresh performed is a no-op for a content-only `change` (no file-set change), so the side-syncs see an unchanged view. (3) Run the existing cheap side-syncs unconditionally — record-page database re-sync (the `Object.entries(state.databases)` loop, ~4006–4010) and Tasks rescan when a Tasks tab is open (`rescanTasksForPath`, ~4016–4024). (4) On a matched self-write echo: clear the marker (`lastWrittenByPath.delete(ev.path)`, per KTD8) and **return** — no refresh, no buffer overwrite (`persistNote` already synced content and the `notes[]` entry). (5) In this unit, a non-self-write (external) `change` still calls `refreshNotes()` (external behavior unchanged; U2 replaces this with the targeted patch).

**Patterns to follow:** the existing echo guard at `store.ts:~4059` (`lastWrittenByPath`); the side-sync blocks already present in `applyChange` (~lines 4006–4024).

**Execution note:** Characterization-first — write the failing `listNotes`-not-called test below before restructuring `applyChange`, to lock the don't-revert-last-keystroke and side-sync behaviors.

**Test scenarios:**
- **Self-write echo skips the rescan (core bug).** Open a note, edit it (`updateNoteBody`), persist (`persistNote`; `writeNote` mock returns fresh meta), then fire `applyChange({ kind: 'change', path, scope: 'content' })` with `readNote` returning the just-written body → `window.zen.listNotes` is **not** called; the `notes[]` entry retains the metadata `persistNote` already set; the editor buffer is unchanged (no last-keystroke revert).
- **Echo while the user kept typing.** Buffer diverges from the written body after save; echo arrives carrying the older on-disk body (== `lastWrittenByPath`) → buffer is **not** clobbered (preserves the `store.ts:~4063` guard) and `listNotes` is not called.
- **Tasks tab open during a self-write echo.** With a Tasks tab open, `scanTasksForPath(ev.path)` is still called exactly once; `listNotes` is not called.
- **Open database references the changed record-page note.** `syncDatabaseFromDisk(csvPath)` is still invoked for the linked database on a self-write `change`.
- **Marker is one-shot (KTD8).** After a self-write echo is consumed for a path, `lastWrittenByPath` no longer contains it; a subsequent *external* `change` restoring the exact previously-written body is honored (not silently dropped). Guards against the never-cleared-marker drop that U2 would otherwise make permanent.
- **Open database references the changed record-page note.** A self-write `change` to a note backing an open database's record page still triggers `syncDatabaseFromDisk`, with no full re-list.
- **Regression — file-set events unaffected.** `applyChange` with `kind: 'add'` and with `kind: 'unlink'` still calls the full refresh (`window.zen.listNotes` called).

**Verification:** With a Tasks tab and a linked database open, a self-write `change` event performs the Tasks/DB syncs but issues zero `listNotes`/`listNotesPage` calls; the unit tests above pass.

---

### U2. Targeted single-note metadata patch for external `change` events

**Goal:** Remove the remaining full-vault refresh from the external-edit `change` path so an external edit to one note updates only that note's Sidebar entry. (R2) Also de-risks shared-vault/web-edit propagation and sets up Option B. (The `add`/`unlink` full-refresh behavior R4 governs is *preserved*, not implemented, here — its regression test lives below.)

**Requirements:** R2, R5

**Dependencies:** U1 (builds on the restructured note-`change` branch)

**Files:**
- `packages/app-core/src/store.ts` — `applyChange` (replace the external-`change` `refreshNotes()` with a targeted patch)
- `packages/app-core/src/store.test.ts` — new tests

**Approach:** In the non-self-write arm of the U1 branch, replace `refreshNotes()` with a targeted patch built from the single note already read: patch the matching `notes[]` entry via `notes.map(n => n.path === ev.path ? { ...n, ...meta } : n)` (mirror `persistNote:~4141`), and, when the note is open in a pane, update the content buffer using the existing logic (`store.ts:~4060–4071`, including the disk-differs dedup at ~4063). The patch must run whether or not the note is open, so the Sidebar reflects external title/excerpt/tag changes for closed notes too. The single-file `readNote` happens only on this external arm; the self-write hot path (U1, KTD7) detects echoes via the in-memory buffer and performs no read. Keep `add`/`unlink`/`folder`/`vault-settings` on the full `refreshNotes()` path.

**Patterns to follow:** `persistNote` single-note patch (`store.ts:~4141`); existing `change`-branch buffer update (`store.ts:~4060–4071`).

**Execution note:** Test-first for the external-change contract (open and closed notes).

**Test scenarios:**
- **External change to an OPEN note.** `readNote` returns a new body + metadata; `window.zen.listNotes` is **not** called; the `notes[]` entry gains the new title/excerpt; the open buffer updates; `noteDirty[path]` is false.
- **External change to a CLOSED note** (not in any pane). `listNotes` is not called; the `notes[]` metadata still updates so the Sidebar reflects the new title/excerpt; no buffer is created.
- **mtime change reorders sorted views.** The patched entry carries the new `mtime`; under `noteSortOrder === 'none'` array order is preserved (in-place replace), and the test asserts the entry's metadata updated (render-time sort owns reordering).
- **Read fails (note moved in the same tick).** `readNote` rejects → error is swallowed, no crash, `notes[]` unchanged, `listNotes` not called.
- **Regression — `add`/`unlink` still full-refresh (guards R4).** Unchanged from U1.

**Verification:** An external single-note `change` updates exactly that note's Sidebar metadata with zero `listNotes`/`listNotesPage` calls; `add`/`unlink` still re-list; tests pass.

---

### U3. Typing-burst regression guard

**Goal:** Lock in the fix so a future change can't silently reintroduce a full re-list on the typing path. (R1)

**Requirements:** R1

**Dependencies:** U1, U2

**Files:**
- `packages/app-core/src/store.test.ts` — new system-level regression test

**Approach:** Drive a realistic typing burst against a large in-memory `notes` array (e.g. a few thousand entries via `installZen({ listNotes })` + `useStore.setState({ notes })`): repeatedly `updateNoteBody` → `persistNote` → fire the matching self-write `change` event, simulating sustained typing. Assert that across the whole burst `window.zen.listNotes` (and `listNotesPage`, if mocked) is called **zero** times, and that **neither** `recordRendererPerf('store.refreshNotes.fetch', …)` **nor** `…('store.refreshNotes.apply', …)` is emitted during the burst (spy on `recordRendererPerf` from `packages/app-core/src/lib/perf.ts`). Asserting both matters: the apply phase builds a `Map`+`Set` over all notes and runs `mergeNotesPreservingOrder` — a renderer-side cost independent of the IPC `fetch` timer, so a `.fetch`-only assertion would miss it. This is a higher-level net than the per-unit tests: it catches a regression that reintroduces a refresh via any code path, not just the one edited.

**Patterns to follow:** existing `applyChange`/refresh tests in `store.test.ts` and `store-note-integrity.test.ts`; the `installZen`/`loadStore`/`flushAsyncWork` harness (`store.test.ts:43–80`).

**Execution note:** none beyond the assertions above.

**Test scenarios:**
- **Sustained typing burst issues no full re-list.** N cycles of edit→persist→self-write-echo over a large `notes` array → `listNotes`/`listNotesPage` called zero times; neither `store.refreshNotes.fetch` nor `store.refreshNotes.apply` perf event recorded.
- **Sanity floor.** A single `add` event in the same harness *does* call the full refresh (proves the guard asserts absence of the hot-path rescan, not absence of all refreshes).

**Verification:** The burst test fails on `main` (pre-U1) and passes after U1+U2; the sanity-floor assertion passes throughout.

---

## Risks & Dependencies

- **Stale Sidebar metadata if a derived field is missed.** Mitigated by reusing the authoritative `{ ...n, ...meta }` spread from `writeNote`/`readNote` (same shape `persistNote` already trusts); U1/U2 tests assert title/excerpt update.
- **Sorted-view reordering.** Mitigated by KTD6 — NoteList sorts at render time from metadata; U2 covers the mtime case.
- **Multi-client / shared-vault propagation.** External edits must still reach the UI; U2 keeps them flowing via targeted patch and `add`/`unlink` still full-refresh. Covered by the closed-note external-change test.
- **Coincidental body match (addressed in this plan).** `lastWrittenByPath` is currently set but never cleared (`store.ts` has no `delete`), so a genuine external edit restoring the exact last-written body is dropped for the rest of the session — and U2 removes the periodic full-refresh that used to eventually correct it for `change` events, which would make the drop **permanent**. KTD8/U1 close this by making the marker **one-shot**, with a test asserting a later external edit restoring that body is honored. This also bounds the map's memory growth.
- **Concurrent external write during a self-write (shared/multi-client vaults).** An external write to the same note can interleave with our save+echo. UI-propagation cases are covered by U2's tests, but file-level last-writer-wins conflicts are out of scope (Option B / sync layer). Add a test firing an external `change` between `persistNote`'s marker-set and the echo to pin the propagation behavior.
- **`writeNote` meta shape must equal `readMeta`.** The targeted patch trusts `writeNote`'s returned `NoteMeta`. Verify it carries every field NoteList/Sidebar reads (title, excerpt, tags, wikilinks, mtime, sibling/manual order); if `writeNote` (`apps/desktop/src/main/vault.ts`) returns a leaner meta than `listNotes`'s `readMeta`, the sidebar entry would silently degrade after the first save. Cheap to confirm; do it in U1.
- **Folder-derived display staleness.** The dropped `refreshNotes()` also skipped `listFolders()` on `change`. Confirm nothing in `state.folders` depends on per-note content/mtime (folder counts are client-derived from `notes`, which is patched); if something does, patch it or keep a cheap folder refresh.
- **Dependency ordering:** U2 depends on U1's restructure; U3 depends on both. U1 is independently shippable and delivers the lag fix on its own.

---

## System-Wide Impact

`applyChange`/`refreshNotes` live in `packages/app-core/src/store.ts`, shared by **both** `apps/desktop` and `apps/web`, so the fix benefits both surfaces. The web app reaches notes through a remote workspace client rather than chokidar; its change events still funnel through `applyChange`. **Verification item (not a blocker):** confirm the web/remote-workspace change path still surfaces external edits after U2 (it routes through the same targeted patch). No IPC contract changes in Option A, so no main↔renderer version coupling.

---

## Verification Strategy

- `npm test` (turbo → vitest) green, including the new `store.test.ts` cases.
- `npm run typecheck` clean.
- Manual / instrumented: with a large vault, type continuously and confirm `store.refreshNotes.fetch` / `store.refreshNotes.apply` perf events (`recordRendererPerf`, `packages/app-core/src/lib/perf.ts`) **stop firing on keystrokes**. The existing perf scripts (`tooling/scripts/perf-runtime-repeat.mjs`, `tooling/scripts/perf-large-vault.mjs`) can anchor a before/after comparison.
- **Outcome gate (not just intervention).** Counting `listNotes` calls proves the rescan stopped, not that the lag is gone. On a real ~20k vault, capture `store.refreshNotes.fetch`+`.apply` event counts **and** p95 keystroke input-to-paint latency over a ~30s typing session, before vs after. Target: zero `refreshNotes` events during typing and p95 keystroke latency in the smooth range (≈≤16ms).
- **Confirm the diagnosis first (see OQ1).** Profile a continuous burst (no pauses) vs typing with natural pauses. This fix targets the at-pause refresh; if stutter also appears during an uninterrupted burst, a co-dominant keystroke-path cost (CodeMirror live-preview / `updateNoteBody`) is implicated and is out of scope for this fix.

---

## Open Questions

- **OQ1 — Confirm the premise before relying on the fix as complete.** Profile at-pause vs during-burst on a 20k vault (see Verification Strategy). Confidence is high — the refresh does heavy main-thread work (disk re-list + 20k-meta IPC + renderer `Map`/`Set`/merge over all notes) and fires during typing gaps — but a flame profile would disconfirm a co-dominant keystroke-path cost. **Non-blocking for U1** (a strict improvement regardless); it decides whether further work is warranted after.
- **OQ2 — Renderer fix vs main-process echo suppression.** Decided: **renderer-side (Option A)**, with the one-shot marker (KTD8) closing its main correctness hole. Main-process write-then-suppress (emit no watcher event for our own writes) is simpler at the source and removes the marker bookkeeping entirely; it is the recommended first slice of the Option B follow-up.

---

## Sources & Research

In-session code trace (no external research — root cause fully localized in-repo):
- `packages/app-core/src/store.ts` — `applyChange` (~3954–4076), the blanket `refreshNotes()` (~3986), `refreshNotes` (~3810–3886), `persistNote` single-note patch (~4136–4144), `listNotesFromBridge` (~194–215), `updateNoteBody` debounce (~4084–4114).
- `apps/desktop/src/main/watcher.ts` — chokidar change events forwarded with no self-write suppression (~46–125).
- `packages/bridge-contract/src/ipc.ts` — `NoteContent extends NoteMeta` (399), `VaultChangeEvent`/`VaultChangeScope` (604–612).
- `packages/app-core/src/store.test.ts` — `installZen`/`loadStore`/`flushAsyncWork` harness (43–80), existing `applyChange` tests (~119–139).
- Perf infrastructure: `packages/app-core/src/lib/perf.ts` (`recordRendererPerf`), `tooling/scripts/perf-*.mjs`.
