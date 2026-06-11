# KOReader UX Redesign: One Settings Home, Global Comfort, Reader-First

## 1. Executive Summary

**The one root cause: KOReader's information architecture is organized by which engineer/module shipped each feature, not by what the reader is trying to do — and its single most-changed settings (the reader's comfort) default to per-document instead of global.** Every surface audited (top menu, config bars, gestures, library, lookup, navigation, highlights, footer, onboarding, online content) suffers the same five pathologies because of this: configuration scatters across 4+ tabs and two copy-pasted order files, long unranked scroll-lists hide the answer below the first painted screen, body settings silently reset every book, knobs-about-knobs sit at top altitude, and the Reader/FileManager menus drift apart on every edit. The thesis of this redesign is therefore structural, not cosmetic: **reorganize the IA by user goal into a small set of pure-verb tabs plus ONE shared Settings home, and flip body-setting persistence to global by default.** This is cheap to do because the menu is already data-driven — one declarative `*_menu_order.lua` per app and `*options.lua` tables — so most of the win is reordering tables and re-tagging persistence scope, not rewriting widgets. The bar is Kindle/Apple-grade invisible: great defaults, the UI gets out of the way, and depth stays available exactly when the reader reaches for it.

## 2. Design Principles (Project Tenets)

These are the tenets every future menu/feature decision is measured against. They are written to be quoted in code review.

**T1 — The e-ink cost model inverts mobile UX.** *"A predictable tap one level deeper is cheap; a long scroll is expensive; a wrong guess that forces a back-out is the most expensive thing of all."* Converting a scroll into a few predictable taps is a **win**, not a regression. Optimize for "the answer is on the first painted screen."

**T2 — Organize by the reader's GOAL, not by which module built the feature.** *"Tabs are either verbs you run or one Settings home you configure — never a junk drawer named after a plugin boundary."* If a reader has to know which engineer shipped a setting to find it, the IA has failed.

**T3 — Knob discipline: a control earns top-level only if ALL three are true.** *(a) readers genuinely differ, (b) there is no good universal default, (c) it's changed more than once.* Otherwise: **SETTING** (one deep, set-once), **ADVANCED** (good default visible, override buried), or **DELETE** (a correct answer exists — hard-code it). *"'It's just one more option' is the lie that produced the bloat."*

**T4 — Body settings persist globally; book settings persist per-document.** *"Settings about the reader's eyes and hands — font, size, margins, spacing, light, contrast — follow the reader, not the file. Only a fix for THIS broken document stays with the document."*

**T5 — Couple defaults; bury the split.** *"When sub-controls move together (left/right margins), the default control moves them together. Independent control is the buried 'more options', never a peer toggle."* A toggle whose only job is to change how another knob behaves (a knob-about-a-knob) is a smell — make the common case silent.

**T6 — Rank every list; never paint an unsorted scroll.** *"Pin the 3-5 likely answers above the fold — recents, document language, frequency — then the long tail below. A 249-item alphabetical list starting at 'Abkhaz' is a bug, not a feature."*

**T7 — One source of truth, rendered identically.** *"Shared settings come from one shared module included by both Reader and Library. Two copies guarantee drift; there must be no second copy to diverge."*

## 3. Current-State Severity Map

| Surface | Worst sin | Severity | One-line fix |
|---|---|---|---|
| Top menu IA | Settings scattered across 4+ tabs, 2 junk drawers | critical | One goal-grouped Settings tab from a shared module; remaining tabs are pure verbs |
| EPUB config bar | Body settings persist per-document | critical | Write font/size/margins/spacing to `G_reader_settings` by default |
| PDF/scanned config | Reflow mis-filed under "Text Size"; per-doc persistence | critical | First panel = Reflow/Fit/Contrast; body settings global |
| Gestures/input | 203 actions across 7 opaque code-owner sections, no search | critical | Flat searchable action picker + pinned "Common" bucket |
| Library/file manager | Home is a raw folder, not a recency-ranked library | critical | Default `Start with` = recency Library; merge History/Favorites/Collections |
| Dictionary/translate | Translate excluded from default card; 249-item language scroll | critical | Translate in default layout; ranked recents-pinned language picker |
| In-book navigation | Bookmark settings buried inside the TOC settings menu | high | Pull nav config into one "Navigation" settings page |
| Highlights | One feature, four menu homes; "Highlight prompt" knob | high | One Highlights home (Look + Long-press); delete the prompt knob |
| Status bar/footer | Default is a destructive 7-state cycling toggle | critical | `all_at_once=true`, stable 2-3 items, non-destructive tap |
| Onboarding | Forced multi-screen English manual; no empty-state | critical | One welcome card (language → add-book); real empty-library state |
| Defaults/Advanced tier | 104-key alphabetical raw editor reachable from settings | high | Move behind dev gate; categorize; flip body settings global |
| Search | In-book search is 8th below 7 lookup tools; no ranked results | critical | Search to top of tab; rank all result lists |
| Feedback/dialogs | No severity model — errors look like successes | critical | Typed `InfoMessage.error/.success/.info`; retained error log |
| Frontlight/warmth | Night mode exiled from the light popup | high | Add night-mode row to FrontLightWidget; pull auto-warmth out of "Screen" |
| Online content | OPDS in Search, rest in Tools; duplicate "Cloud storage+" | critical | One "Get content" home; delete duplicate; global download folder |

## 4. The Redesign — New Information Architecture

**Design law.** Every non-Settings tab is a list of **verbs** (things you run) and fits one painted page (≤10 leaf items). There is exactly **one Settings home**, goal-grouped, fed by **one shared module** included by both order files. Body settings persist globally; the per-document override is a buried long-press, inverted from today.

### READER context — 5 tabs

```
TEXT      (verb: "make this comfortable to read")
  Font face · Size · Bolder/Lighter · Line spacing · Contrast
  Margins (L/R coupled · T/B coupled)        ── all BODY, all GLOBAL-persist
  › More text options (hinting, kerning, word-spacing) ........ ADVANCED
  › Fix this document's layout (render mode, CSS, fonts, reflow)  BOOK-only

GO TO     (navigation verbs only)
  Contents · Bookmarks & Notes · Page/Location · Skim ·
  Book map · Page browser · ◄ Back / Forward ►

LOOK UP   (ranked, dictionary first — never a config bucket)
  Dictionary · Wikipedia · Translate · Search in book ·
  Vocab builder · Lookup history (unified)

SETTINGS  (ONE config home, shared module, goal-grouped)
  › Display   (light+warmth+night, screen, rotation, refresh)
  › Reading   (footer, status bar, view mode, page-turn behavior, highlights)
  › Controls  (taps/swipes/keys — by input type, searchable actions)
  › Languages & Lookup  (UI lang, dictionaries, translate, wiki, search)
  › Network & Sync · › Storage · › Advanced (dev, patches, raw keys)

APP       (lifecycle + this-book info)
  Book info · Reading stats (one home) · Mark status · Export highlights ·
  History/Recents · Collections · Update · Help · Exit
```

The **bottom config bar** (`readerconfig.lua`) deep-links into the SAME `TEXT` surface, so "change the text" has one destination from either gesture — font face (today exiled to the top `typeset` tab) and font size (today in the bottom bar) finally co-locate.

### LIBRARY context — 5 tabs

```
LIBRARY      (DEFAULT landing — recency-ranked, not a folder)
  Tabs: Recent · Shelves(Collections+Favorites) · All files · By series
  Filter chips: status · author · series · language
  Empty state: "Transfer a book here → /watched/path"  [Get content]
  ── merges History+Favorites+Collections+Bookmark-browser into ONE ──

GET CONTENT  (new top-level "inbox" verb)
  Catalogs (OPDS) · Read-it-later (Wallabag) · News/RSS · Cloud storage
  [Save by URL] · one global "Downloaded content" folder · one "Sync now"
  ── OPDS pulled OUT of Search; "Cloud storage+" duplicate DELETED ──

FIND         (search verb — ranked)
  Search files (exact/prefix ranked first) · Search in catalogs

SETTINGS     (IDENTICAL shared module as Reader)
  Same Display/Reading/Controls/Languages/Network/Storage/Advanced
  + Library-only: Start-with, display mode (ONE global), items-per-page

APP          (lifecycle)
  Reading stats · Plugin management · Update · Help · Exit · USB storage
```

**Shared spine.** `SETTINGS` and `APP` are the same module included by both `reader_menu_order.lua` and `filemanager_menu_order.lua`. Only the document-scoped tabs (`TEXT`/`GO TO`/`LOOK UP`) versus library-scoped tabs (`LIBRARY`/`GET CONTENT`/`FIND`) differ. This kills the Reader/FileManager drift (FM today drops `coverimage`, `status_bar`, truncates gestures) by construction — there is no second copy to diverge.

**Orphan handling.** Replace `menusorter.lua`'s "append into the first tab with a `NEW:` prefix" behavior (`menusorter.lua:184-185`) with a single visible "More" list at the bottom of `APP`, ranked last — never interleaved into a reading tab.

## 5. The Five Core Journeys Redesigned

### Journey 1 — Getting a book/article in

**Today (friction).** First run forces a brand-new user to page through a multi-screen English prose manual (`quickstart.lua:51-384`); no language picker (`quickstart.lua:19`), so a non-English reader is told *in English* the 3-level path to change language. They're then dumped into raw Android external storage (`reader.lua:289`); an empty library paints zero rows with no message (`menu.lua:1226`). Content sources are split by plugin across two tabs — OPDS under Search (`filemanager_menu_order.lua:166`), Wallabag/News/Cloud under Tools — and every non-OPDS source is a credential wall typed on the e-ink keyboard, with two near-identical "Cloud storage" vs "Cloud storage+" entries.

**Proposed (Kindle-grade).** First screen is one non-scrolling welcome card: **language → [Add a book] → opt-in [Read the guide]**. The full manual stays under Help. An empty library shows a centered "Transfer a book here: /Books" panel with a Transfer action. Every launch after that lands on the recency-ranked **Library**. One top-level **Get content** home groups all four sources as predictable rows with one global download folder, one "Sync now" verb, and a "Save by URL" action (generalized from the existing Wallabag link hook). The duplicate "Cloud storage+" is deleted.

### Journey 2 — Opening a book and just reading

**Today (friction).** The footer defaults to a 7-state cycling toggle (`all_at_once=false`, `readerfooter.lua:501`): one tap walks to the next item, up to 6 refreshes to reach the readout you want, and one tap too far blanks the bar (`2488-2504`). Long-press-to-skim is off (`readerfooter.lua:535`). Configuration is spread across 7 code-owner tabs; "statistics" lives in three places (`statistics.koplugin`, `readerstatus.lua`, `systemstat.koplugin`).

**Proposed (Kindle-grade).** `all_at_once=true` with a curated default (page X/Y + percentage + thin bar) that never changes meaning under your thumb. Tap-on-bar skims (`skim_widget_on_hold=true`); single-mode cycling is demoted to ADVANCED. All reading stats + book status live under one **APP › Reading stats** home — one predictable tap, not a three-way guess. Configuration lives in one Settings tab.

### Journey 3 — Fixing a messy PDF

**Today (friction).** Reflow — the #1 fix for a bad scan — is the last row of the "Text Size" tab (tab 5 of 7, `koptoptions.lua:471`), with dependent knobs scattered across four tabs. Rotation owns the prime first tab (`koptoptions.lua:42`). Every knob persists per-document (`readerconfig.lua:20`); the tabs are unlabeled icon glyphs entered via an invisible screen zone.

**Proposed (Kindle-grade).** The first tab is a **"Make this readable"** panel surfacing exactly **Reflow / Fit (page vs crop-to-content) / Contrast**, with all reflow-dependent knobs grouped under Reflow. Body settings (contrast, reflow preference, font scale, white threshold) persist **globally**; manual crop/straighten/this-scan's-threshold stay per-document. Rotation and the combinatorial Zoom maze (8-way direction, rows/columns/overlap) are ADVANCED. Tab icons get labels (Crop/Fit/Contrast) and a one-time entry+gesture hint.

### Journey 4 — Looking up a word / crossing languages

**Today (friction).** Single-word hold → definition is Kindle-grade (`readerhighlight.lua:1568`), but **Translate is excluded from the default card** (`readerdictionary.lua:114-117`) — the cross-language reader must rebuild button rows. Language pickers are long lexical scrolls (249 for translate, `translator.lua:27`; Wikipedia is raw ISO codes typed on the keyboard, `readerwikipedia.lua:148-173`). Settings split across four owners; source language is a 4-toggle truth-table (`translator.lua:378-431`).

**Proposed (Kindle-grade).** **Translate joins the default card** beside Dictionary and Wikipedia. Both long language lists and the Wikipedia code box are replaced by **one ranked picker** (UI + document + recent languages pinned on top). The four settings islands collapse into one **Languages & Lookup** group. The source-language toggle soup becomes one **"Translate from: [Auto]"** picker; fuzzy-search becomes a silent global default (delete the ★ MultiConfirmBox, `readerdictionary.lua:1888-1921`); the CIA World Factbook loses catalog slot #1 (`dictionaries.lua:5-12`).

### Journey 5 — Adjusting comfort (light / font / margins)

**Today (friction).** KOReader's deepest failure. Body settings persist per-document (`readerconfig.lua:192-194`, `configurable.lua:40,45-56`): set font size in book A, open book B, it reverts — the only escape is a hidden long-press "Set as default" (`configdialog.lua:1392-1419`). Font controls split across non-adjacent tabs ("bigger" in tab 4, "bolder" in tab 5). T/B margins are three rows including a "Sync T/B Margins" knob-about-a-knob — though L/R already couples correctly in the same file (`creoptions.lua:134-177`). Night mode is exiled to a flat checkbox; auto-warmth/auto-dim are buried under a "Screen" junk drawer (`reader_menu_order.lua:147,153`).

**Proposed (Kindle-grade).** Body settings persist **globally** by default; plain tap = "for all my reading", buried long-press = "just this book" (inverted from today). Font controls regroup into one **TEXT** panel by goal; hinting/kerning/dpi demote to ADVANCED. **T/B margins couple** like L/R; `sync_t_b_page_margins` is deleted. **Night mode joins the FrontLightWidget popup**; auto-warmth/auto-dim move out of "Screen" to live with the light goal.

## 6. Defaults & Advanced Policy

### What SURFACES (top-level, frequent, fix the default/placement)
Font size, weight, line spacing, contrast, coupled L/R + T/B margins; brightness + warmth + **night mode** together in the light popup; Reflow + Fit + Contrast on the PDF first panel; Dictionary/Wikipedia/**Translate** on the lookup card; "Translate to" as a ranked picker; in-book search at the top of its tab; an always-show 2-3 item footer; a recency-ranked Library home; first-run language + add-book; a unified "Get content" home.

### What persists GLOBALLY (body settings — the highest-impact flip)
Every body knob currently writes to per-doc `doc_settings`/`.sdr` and reverts on the next book. **Flip all to `G_reader_settings` by default:** font_size, font_base_weight, h/t/b margins, line_spacing, font_gamma/contrast, font_hinting, font_kerning, PDF contrast/reflow-preference/font-scale/white-threshold, highlight color/style/look. Frontlight/warmth/night-mode and footer verbosity already persist globally — keep them; they are the proof the codebase can do this right (`devicelistener.lua:26`).

**Stay BOOK-scoped (correct):** render mode, embedded_css, embedded_fonts, djvu_render_mode, style_tweaks, manual crop bbox, auto-straighten angle, per-scan white-threshold override.

### What gets BURIED (ADVANCED — good default visible, one tap to override)
font_hinting (auto), font_kerning (best), render_dpi, smooth_scaling, word_spacing/expansion, block_rendering_mode, the PDF zoom combinatorial maze, dewatermark/background-cleanup/auto-straighten, rotation, independent margin split, the full 203-action dispatcher catalog, the multiswipe glyph catalog, regex/case search, AutoWarmth expert mode + schedules, plugin/patch management, the 104-key raw editor (dev-gated, categorized not flat-alpha), per-feed CSS filters, per-source download-folder overrides.

### What gets DELETED (correct answer exists, or knob-about-a-knob)
`sync_t_b_page_margins` (couple silently); the "Highlight prompt" knob; "Also show default highlight color"; the fuzzy ★ MultiConfirmBox; the translate source-language toggle trio; "Show all results on text selection"; "Results per page" coupled to "Max lines"; "Use this mode everywhere"; the Execute tri-state default; "Turn on multiswipes" as a top-level row; the two-drawer tools/more_tools split; the `NEW:`-into-first-tab orphan behavior; the copy-pasted setting blocks across two order files; the duplicate "Cloud storage+"; dead `auto_frontlight` lines (`reader_menu_order.lua:193`); `mem_usage` from the footer list; `defect_size`/`detect_indent` dead rows; CIA World Factbook from catalog slot #1; the three split lookup histories; the three-places statistics hunt; the duplicate Alt status bar toggle set; the config-panel notification toast; the free-form InfoMessage icon string (replace with typed `.error/.success/.info`); the device-branched quickstart duplication; `all_at_once=false` as the footer default.

## 7. Prioritized Roadmap

### Quick wins — days, LOW RISK (data/ordering only; the menu is data-driven)
These touch `*_menu_order.lua` and `*options.lua` tables, not widget code, so they're reversible one-liners:
1. **Footer default flip** — `all_at_once=true` + curated items + `skim_widget_on_hold=true` (`readerfooter.lua:501,535`).
2. **Reorder LOOK UP / Search tabs** — dictionary first, in-book search to top; move `search_settings` out (`reader_menu_order.lua:204-227`).
3. **Add Translate to the default lookup layout** (`readerdictionary.lua:114-117`).
4. **Delete dead/duplicate entries** — `auto_frontlight`, `mem_usage`, `defect_size`/`detect_indent`, "Cloud storage+".
5. **De-rank the dict catalog** — CIA World Factbook out of slot #1 (`dictionaries.lua:5-12`).
6. **Couple T/B margins; delete `sync_t_b_page_margins`** (`creoptions.lua:178-193`) — the coupled control already exists underneath.
7. **Pin recents/document-language atop the language pickers** (`translator.lua`).

### Structural — weeks, MEDIUM RISK (IA reorg)
1. **Extract one shared `SETTINGS` + `APP` module** included by both order files (kills drift; root-cause fix).
2. **Collapse the 7 tabs into 5 verb-tabs + one Settings home** per the IA above; dissolve tools/more_tools; route orphans to a single "More" list.
3. **Unified Library home** — default `Start with` = recency view; merge History/Favorites/Collections (`filemanager.lua:1319`).
4. **"Get content" home** — pull OPDS out of Search; global download folder; "Sync now"; "Save by URL".
5. **PDF "Make this readable" first panel** — promote Reflow/Fit/Contrast; demote Rotation/Zoom (`koptoptions.lua`).
6. **One Highlights home; one Navigation settings page** — bookmark settings out of the TOC menu.

### Deep — interaction model changes, HIGHER RISK
1. **Flip body-setting persistence to global** — tag each `creoptions.lua`/`koptoptions.lua` option as body/book; body writes to the global `copt_` layer, book stays per-doc (`configurable.lua:40,45-56`); invert the long-press to "just this book." *(Highest reader impact; needs a migration so existing per-doc values aren't lost.)*
2. **Flat searchable Dispatcher action picker** + pinned "Common" bucket replacing the 7 code-owner sections (`dispatcher.lua:1067-1075`); give physical keys the same picker.
3. **Severity-typed message API** on a shared Dialog base — `InfoMessage.error/.success/.info`; route errors to a retained "Messages & errors" log; collapse the four duplicated popup scaffolds into one base.
4. **Welcome-card onboarding + empty-library state** replacing the manual wall (`quickstart.lua`, `menu.lua:1226`).

## 8. Risks & Tradeoffs

**Who this annoys, honestly:**

- **Power users who rely on per-document settings.** The body-settings-global flip is the most contentious change. A reader who deliberately sets a huge font for one large-print book and small for another will feel the inversion. **Mitigation:** the per-document override is not removed — it becomes a buried long-press ("just this book"), the mirror of today's gesture. The behavior is preserved; only the default flips. A one-time migration must promote each reader's *current* most-common per-doc value to the new global default so nobody opens book #2 to a surprise reset in the *other* direction.

- **Tinkerers who have memorized the current tab layout.** Collapsing 7 tabs into 5 verb-tabs + Settings breaks muscle memory. **Mitigation:** the existing menu-search escape hatch (`onMenuSearch`) is promoted to a persistent magnifier on every settings page, so a displaced power user types the setting name instead of hunting — and the data-driven substrate means a community "classic layout" order file is trivial to ship as an opt-in.

- **Users of the 203-action gesture catalog and the 104-key raw editor.** Demoting these to ADVANCED/dev-gated could read as "features removed." **Mitigation — progressive disclosure is the whole defense:** nothing is deleted that has a genuine use; it's relocated behind one predictable tap. The e-ink cost model says one tap deeper is *cheap*. The full 203 actions remain below the searchable picker; the raw editor remains behind the developer gate. The tinkerer loses zero capability and gains a searchable front door.

- **Plugin authors** who relied on orphan auto-placement into the first tab. **Mitigation:** require a goal-bucket declaration; un-tagged plugins land in the visible "More" list, ranked last — predictable, never silently injected into a reading tab.

**The core tradeoff, stated plainly:** this redesign optimizes for the **median reader who wants to read**, accepting that a small number of tinkerers must learn a new map and use search. That is the correct trade. KOReader's depth is a genuine gift and none of it is being thrown away — it is being *demoted behind a predictable tap* so that the 95% case (resize text, look up a word, find my book, fix this scan, get comfortable) is invisible and global, while the 5% case stays one reach away. Give no credit for "it's configurable"; the bar is whether a normal reader who just wants to read is delighted rather than taxed. This architecture moves KOReader from "a power-user IDE with a reader bolted on" to "a Kindle-grade reader with a power-user IDE one tap beneath it" — which is what its vastly-superior feature set deserved all along.


---

# Appendix A — Cross-cutting themes & proposed IA

This is a synthesis task. I have all the evidence I need in the critiques. Let me produce the cross-cutting analysis and new IA directly.

---

# KOReader IA Redesign: Cross-Cutting Diagnosis + New Architecture

## PART 1 — THE FIVE CROSS-CUTTING DISEASES

Eleven surfaces were audited independently. The same five pathologies recur in nearly every one. They are not eleven problems; they are five problems wearing eleven masks.

### Disease A — Configuration scattered by code-ownership, not user goal
The single most pervasive finding. "Where does setting X live?" is answered by "which module wrote X," never "what is the user trying to do."
- **Top menu**: settings in 4+ tabs (`setting`, `navi_settings`, `typeset`, `search_settings`), no single Settings home.
- **Typography**: font *family* in the top `typeset` tab, font *size* in the bottom config bar — same intent, two surfaces (`reader_menu_order.lua:49-68` vs `readerconfig.lua`).
- **PDF reflow**: one fix scattered across 4 tabs (Text Size / Page View / Settings).
- **Lookup**: one goal split across Dictionary/Wikipedia/Translation settings + a 4th home in Highlight settings (`reader_menu_order.lua:221-227`).
- **Highlights**: appearance in `Typeset`, behavior in `Settings`, export in a plugin (`readerhighlight.lua:397-739` vs `742-874`).
- **Navigation**: bookmark settings nested *inside the TOC settings menu*; settings across 5 homes.
- **Light**: night mode exiled from the frontlight popup; auto-warmth/auto-dim buried under `Screen`.
- **Online content**: OPDS under `Search`, Wallabag/News/Cloud under `Tools` — content acquisition split across two tabs by plugin.

**Root cause is structural**: `menusorter.lua` merges flat plugin items by a `sorting_hint` that defaults to "first tab," and the two order files (`reader_menu_order.lua`, `filemanager_menu_order.lua`) are hand-maintained copies. Code ownership leaks directly into IA because nothing forces a goal-based home.

### Disease B — Long, unranked scroll-lists (Cardinal Sin #1)
The answer is never on the first painted screen because nothing is ranked.
- 249-language translate list, alphabetical from "Abkhaz" (`translator.lua:27`).
- 238-bucket dictionary catalog led by *CIA World Factbook* (`dictionaries.lua:5-12`).
- 203 Dispatcher actions across 7 opaque sections, no search (`dispatcher.lua:1067-1075`).
- 35 multiswipe arrow-glyph entries (`main.lua:411-447`).
- 22-item footer toggle list with `mem_usage` (a dev debug readout) mid-list (`readerfooter.lua:1449-1477`).
- 104-key alphabetical `advanced_settings` editor (`filemanagersetdefaults.lua:85`).
- 14-option Sort menu with 3 near-identical "percent" variants (`booklist.lua:18`).
- No search result list (file/menu/full-text) is relevance-ranked (`readersearch.lua:659-663`).
- The onboarding manual itself is an 8-section scroll at the worst possible moment (`quickstart.lua:51-384`).

### Disease C — Body settings stuck per-document (wrong persistence scope)
The setting every reader expects to be global — their eyes' comfort — defaults per-book.
- Font size, margins, line spacing, weight, contrast all save to `doc_settings` (`readerconfig.lua:192-194`; `configurable.lua:40,45-56`).
- The *only* global path is an undiscoverable long-press "Set as default" (`configdialog.lua:1392-1419`), applied one option at a time.
- Same disease in PDF (`readerconfig.lua:20`), highlights (`readerhighlight.lua:413`), per-source download folders (4 plugins each re-ask).
- The codebase *can* do this right — frontlight/warmth/night-mode persist globally (`devicelistener.lua:26`) — proving it's a default-assignment bug, not an architecture limit.

### Disease D — Knobs-about-knobs surfaced as peers (the bloat tell)
Toggles whose only job is to change how another knob behaves, sitting at the same altitude as real controls.
- `sync_t_b_page_margins` (`creoptions.lua:178-193`) — coupling toggle for T/B margins; L/R already couples silently.
- `all_at_once=false` default turns the footer into a destructive 7-state cycler (`readerfooter.lua:501`).
- Translate's 4-toggle source-language soup (`translator.lua:378-431`).
- Highlight "prompt" knob deciding which pickers pop up (`readerhighlight.lua:379-384`).
- Fuzzy-search hold-to-set-default `★` MultiConfirmBox (`readerdictionary.lua:1888-1921`).
- Search "Results per page" greyed out by "Max lines per result" (`readersearch.lua:165-167`).
- AutoWarmth "Expert mode" (`autowarmth main.lua:632-654`); footer chapter-marker pixel-width knobs.
- The "Use this mode everywhere" toggle that exists only to undo a divergence the code itself created (`coverbrowser main.lua:142-153`).

### Disease E — Reader/FileManager drift + no severity/empty-state model
Two copy-pasted order files guarantee divergence on every edit (FM drops `coverimage`, `status_bar`, truncates gestures). Same-concept verbs labeled three ways (Sync/Download/Update). And the feedback layer has no severity model — 387 `InfoMessage` sites, only 20 mark a warning, so errors look like successes (`infomessage.lua:65`); no empty-library state (`menu.lua:1226`); no error history.

**The meta-diagnosis**: KOReader makes *everything* a top-or-near-top sibling. There is no altitude discipline, so every concept competes for the first screen, and the IA's organizing principle is "which engineer shipped it." Fixing altitude (what's SURFACE/SETTING/ADVANCED) and organizing principle (goal, not module) at the top level cascades fixes into every surface below.

---

## PART 2 — THE NEW INFORMATION ARCHITECTURE

**Design law**: Tabs are either VERBS (things you run) or one Settings home (things you configure). Never mix. Every tab fits one painted page (≤10 leaf items). One shared Settings subtree feeds both Reader and Library, rendered identically. Body settings persist GLOBALLY by default; the per-document override is a buried long-press inverted from today.

### READER context — 5 tabs

```
┌─ TEXT ─────────── (the #1 reader verb: "make this comfortable to read") ─┐
│  [Aa] Font face · Size · Bold/Lighter · Line spacing · Contrast          │
│  [▢] Margins (L/R coupled · T/B coupled)                                 │
│  ── one painted page, all BODY, all GLOBAL-persist ──                    │
│  › More text options (hinting, kerning, word-spacing) ........ ADVANCED  │
│  › Fix this document's layout (render mode, CSS, fonts, reflow) BOOK-only│
└──────────────────────────────────────────────────────────────────────────┘

┌─ GO TO ────────── (navigation verbs only) ──────────────────────────────┐
│  Contents (TOC) · Bookmarks & Notes · Page/Location · Skim ·            │
│  Book map · Page browser · ◄ Back / Forward ►                           │
└──────────────────────────────────────────────────────────────────────────┘

┌─ LOOK UP ──────── (the #2 reader verb; ranked, never a config bucket) ──┐
│  Dictionary · Wikipedia · Translate · Search in book · Vocab builder ·  │
│  Lookup history (unified) · Full-text search                            │
│  ── dictionary FIRST, not search_settings ──                            │
└──────────────────────────────────────────────────────────────────────────┘

┌─ SETTINGS ─────── (ONE config home, shared module, goal-grouped) ───────┐
│  › Display    (light+warmth+night, screen, rotation, refresh)           │
│  › Reading    (footer, status bar, view mode, page-turn behavior)       │
│  › Controls   (taps/swipes/keys — by input type, searchable actions)    │
│  › Languages & Lookup  (UI lang, dictionaries, translate, wiki)         │
│  › Network & Sync · › Storage · › Advanced (dev, patches, raw keys)     │
└──────────────────────────────────────────────────────────────────────────┘

┌─ APP ──────────── (lifecycle + this-book info) ─────────────────────────┐
│  Book info · Reading stats (one home) · Mark status · Export highlights │
│  History/Recents · Collections · Update · Help · Exit                   │
└──────────────────────────────────────────────────────────────────────────┘
```

The **bottom config bar** (`readerconfig.lua`) deep-links into the SAME `TEXT` surface, so "change the text" has one destination from either gesture. Font face and font size finally co-locate.

### LIBRARY context — 5 tabs

```
┌─ LIBRARY ──────── (DEFAULT landing; recency-ranked, not a folder) ──────┐
│  Tabs: Recent · Shelves(Collections+Favorites) · All files · By series  │
│  Filters as chips: status · author · series · language                  │
│  ── merges History+Favorites+Collections+Bookmark-browser into ONE ──   │
│  Empty state: "Transfer a book here → /watched/path" + [Get content]    │
└──────────────────────────────────────────────────────────────────────────┘

┌─ GET CONTENT ──── (new top-level "inbox" verb) ─────────────────────────┐
│  Catalogs (OPDS) · Read-it-later (Wallabag) · News/RSS · Cloud storage  │
│  [Save by URL] · one global "Downloaded content" folder · one "Sync now"│
│  ── OPDS pulled OUT of Search; "Cloud storage+" duplicate DELETED ──     │
└──────────────────────────────────────────────────────────────────────────┘

┌─ FIND ─────────── (search verb, ranked) ────────────────────────────────┐
│  Search files (exact/prefix match ranked first) · Search in catalogs    │
└──────────────────────────────────────────────────────────────────────────┘

┌─ SETTINGS ─────── (IDENTICAL shared module as Reader) ───────────────────┐
│  Same Display/Reading/Controls/Languages/Network/Storage/Advanced       │
│  + Library-only: Start-with, display mode (ONE global), items-per-page  │
└──────────────────────────────────────────────────────────────────────────┘

┌─ APP ──────────── (lifecycle) ──────────────────────────────────────────┐
│  Reading stats · Plugin management · Update · Help · Exit · USB storage │
└──────────────────────────────────────────────────────────────────────────┘
```

**Shared spine**: `SETTINGS` and `APP` are byte-identical modules included by both order files. Only `TEXT`/`GO TO`/`LOOK UP` (document-scoped) vs `LIBRARY`/`GET CONTENT`/`FIND` (library-scoped) differ. This kills Disease E (drift) by construction — there is no second copy to drift.

---

## PART 3 — MAPPING NOTE: where today's scattered features land

| Today's location (evidence) | New home | Altitude |
|---|---|---|
| `typeset` tab font/typography (`reader_menu_order.lua:49-56`) + bottom config font size | **Reader › TEXT** (unified) | SURFACE, global-persist |
| `tools` + `more_tools` junk drawers (`reader_menu_order.lua:176-203`) | dissolved → statistics→APP, profiles→Settings, content→GET CONTENT, share/export→APP | per-item |
| statistics (3 homes: `statistics/main.lua:1049`, `readerstatus.lua:18`, `systemstat/main.lua:317`) | **APP › Reading stats** (one home); system stats → Settings›Display›About | SURFACE / SETTING |
| `navi_settings` + bookmark settings nested in TOC (`reader_menu_order.lua:32-47`) | **Settings › Reading**; GO TO tab keeps verbs only | SETTING |
| `search_settings`/`fulltext_search_settings` (`reader_menu_order.lua:221-227`) | **Settings › Languages & Lookup** (one page) | SETTING |
| PDF reflow scattered 4 tabs (`koptoptions.lua:471`) | **TEXT › Fix layout**, first control = Reflow | SURFACE (book) |
| 203 Dispatcher actions / 7 sections (`dispatcher.lua:1067`) | **Settings › Controls** — flat searchable picker + pinned "Common" | SETTING + ADVANCED |
| Night mode flat toggle (`common_settings_menu_table.lua:266`) + autowarmth/autodim under Screen | **Settings › Display** — light popup gains night-mode row + "Automatic…" | SURFACE / ADVANCED |
| OPDS under Search; Wallabag/News/Cloud under Tools | **Library › GET CONTENT** | SURFACE |
| Raw file folder as home (`filemanager.lua:1319`) | **Library** recency view default | SURFACE |
| Highlight appearance/behavior/export 4 homes (`readerhighlight.lua:397/742`) | **Settings › Reading › Highlights** (Look + When-I-long-press); export = APP verb | SETTING |
| `advanced_settings` 104 keys, `developer_options`, patch mgmt | **Settings › Advanced** (categorized, dev-gated) | ADVANCED |

**DELETE / hard-code (no real difference, correct answer exists):** `sync_t_b_page_margins` (couple silently), the "Highlight prompt" knob, "Use this mode everywhere," the fuzzy-`★` MultiConfirmBox, "Show all results on selection" toggle, "Cloud storage+" duplicate, dead `auto_frontlight` lines (`reader_menu_order.lua:193`), `mem_usage` from the footer user list, the `all_at_once=false` default (flip to true), and the free-form per-call icon string (replace with `InfoMessage.error/.success/.info`).

**The one move that cascades:** extract a single shared, goal-grouped `SETTINGS` subtree fed by one definition, flip body-setting persistence to global, and make every non-Settings tab a pure verb list capped at one page. That single structural change — using the IA's own already-good data-driven order-file substrate — simultaneously resolves Disease A (scatter), E (drift), most of C (persistence), and removes the junk drawers feeding B and D.


---

# Appendix B — North-star Kindle-grade journeys

This is a writing task — synthesizing the brief into a North Star document. No tool calls needed; I have the design framework and all 14 surface critiques. Let me write it directly.

---

# THE NORTH STAR: What "Just Read" Feels Like

The whole product reduces to one sentence: **a reader reaches for their book, and everything they need is already where their hand expects it — depth exists, but only when they reach for it.** Below are the five journeys that matter, each contrasting today's KOReader friction against the Kindle-grade target, with the specific changes that close the gap.

---

## 1. First launch & getting a book/article in

**Target.** The reader installs, opens the app, and the very first painted screen is a single non-scrolling welcome card: pick your language, then one big **[Open / Add a book]** button, with a quiet **[Read the guide]** link below it. They tap their language; nothing downstream is ever shown in the wrong one. They tap Add-a-book and land on actual content (or a one-tap import from Downloads). If their library is empty, they see a centered panel — *"Put your EPUB/PDF files here: /Books"* with a **[Transfer a book]** action — never a silent blank list. After that first run, every launch drops them straight onto a **recency-ranked Library** of cover art ("continue the book I'm reading" is the first thing on screen), with the raw folder browser one tap away for the tinkerer.

**Today's friction.** First run forces a brand-new user to *page through a multi-screen English prose manual* (`quickstart.lua:51-384`) — a Table-of-Contents of 8 sections as the literal first screen, each fact buried paragraphs deep behind page-turn refreshes. There's no language picker (defaults to `en`, `quickstart.lua:19`), so a non-English reader is handed English help that *tells them, in English, the 3-level menu path to change language* (`quickstart.lua:183-185`). After that they're dumped into raw Android external storage (`reader.lua:289`) amid `Download/DCIM` junk, and an empty library paints zero rows with no message, no CTA (`menu.lua:1226`). And "home" is whatever folder you last poked (`filemanager.lua:1319`) — not your books.

**Changes that close the gap.**
- Replace the forced manual with a one-screen welcome card: **language first, [Add a book] second, [Read the guide] opt-in third.** Manual stays under Help → Quickstart for who reaches for it.
- Add a real empty-state to `menu.lua`'s `#item_table==0` case naming the watched folder + a Transfer action.
- Change the default `Start with` off the raw file browser onto a **recency-ranked Library**, and merge History + Favorites + Collections into ONE "Library" home with Recent / Shelves / All-files tabs.
- Create one top-level **"Get content"** home grouping OPDS / Wallabag / News / Cloud as predictable rows (pull OPDS out of the *Search* tab, delete the duplicate "Cloud storage+" entry), with a global "Save by URL" action so adding an article is one paste, not a credential wall.

---

## 2. Opening a book and just reading

**Target.** Tap a cover, the book opens to where you left off, and the page is *clean* — no junk-drawer of controls. A thin, **always-visible footer** shows page X/Y + percentage + a slim progress bar, and it never changes meaning under your thumb. Tapping the progress area **navigates** (skim/jump); it never cycles itself into oblivion. Tap-right advances, tap-left goes back, swipe turns the page — the Kindle baseline, working out of the box. Every control you'd reach for is either on the page already or exactly one predictable tap deeper.

**Today's friction.** The footer's *default* is a 7-state cycling toggle (`all_at_once=false`, `readerfooter.lua:501`) that shows ONE item and walks to the next on each tap — up to 6 refreshes to reach the readout you want, and one tap too far blanks the bar entirely (`2488-2504`). The genuinely useful "long-press progress bar to skim" is OFF by default (`skim_widget_on_hold=false`, line 535), so the bar's only default gesture is the destructive cycle. Configuration is scattered across 7 top-level tabs organized by *which engineer shipped the feature*: settings live in 4+ places, "statistics" in 3 (`statistics.koplugin`, `readerstatus.lua`, `systemstat.koplugin`), and two explicitly-named junk drawers ("tools" + "more_tools") spill to a second page.

**Changes that close the gap.**
- Flip `all_at_once=true` with a curated 2-3 item default (page + percentage + thin bar); make tap-on-bar non-destructive (skim, with `skim_widget_on_hold=true`); demote single-mode cycling to ADVANCED.
- Collapse configuration into **ONE goal-organized "Settings" tab** (Display / Reading / Device / Languages / Network), sourced from a single shared module so Reader and FileManager stop drifting. Remaining tabs become **pure verbs** (Read/Navigate, Look-up, Add-content, App).
- Co-locate all reading stats + book status under one **"Reading"** home so "how's my reading going" is one predictable tap, not a three-way guess.

---

## 3. Fixing a messy PDF

**Target.** Reader opens a bad Internet-Archive scan. It's already fitted to the screen and auto-cropped of blank margins. They tap a clearly-**labeled** Aa/Layout button and the first panel is "Make this readable": a single **Reflow** toggle (the #1 fix for tiny/multi-column scans), a two-way **Fit** (page vs crop-to-content), and **Contrast**. Flip Reflow on and the text reflows like an EPUB. If they always want higher contrast on cheap scans, **it persists globally** — set once, every scan inherits it. Cleanup tools (straighten, dewatermark, background) live together under "Clean up scan", one predictable group.

**Today's friction.** Reflow — the single most powerful fix — is the *last row of the "Text Size" tab* (tab 5 of 7, `koptoptions.lua:471`), and its dependent knobs are scattered across 4 tabs (font size in Text Size, line spacing in Page View, columns/direction in Settings). Rotation owns the prime first tab (`koptoptions.lua:42`) though it's almost never the first thing reached for. **Every knob persists per-document** (`readerconfig.lua:20`), so the reader re-sets contrast and reflow on every single book; the only global path is an undiscoverable long-press → "Set as default". The entry point is an invisible screen zone and the 7 tabs are icon-only glyphs — pure trial-and-error, each wrong guess a refresh in and out.

**Changes that close the gap.**
- Make the **first tab a "Make this readable" panel** surfacing exactly Reflow / Fit / Contrast; group every reflow-dependent knob under the Reflow toggle.
- **Flip BODY settings (contrast, reflow preference, font scale, white threshold) to persist GLOBALLY by default**; keep manual crop/straighten/this-scan's-threshold per-document; keep hold-to-set as the per-book *override*.
- Demote Rotation and the entire combinatorial Zoom maze (8-way direction, rows/columns/overlap) to ADVANCED; lean on the existing pinch=page / spread=content gestures.
- **Label the tab icons** (Crop / Fit / Contrast, not glyphs) and surface the entry + gestures with a one-time hint.

---

## 4. Looking up a word / crossing languages

**Target.** Long-press a word and a definition card appears instantly with **Dictionary / Wikipedia / Translate as three peer buttons**, all present with zero setup. The target language is inferred from your content and device; changing it is one tap to a **ranked picker** where your UI language, the document's language, and your last-few targets sit pinned at the top. A multilingual reader never scrolls, never types ISO codes, never hunts for a Translate button that should have been there on day one.

**Today's friction.** Single-word-hold → definition is genuinely Kindle-grade (`readerhighlight.lua:1568`). But **Translate is excluded from the default card layout** (`readerdictionary.lua:114-117`) — the cross-language reader, the *median user of this surface*, must discover "Customize buttons" and rebuild their rows. Language pickers are long lexical scroll-lists — *249 languages* for translate, *238 buckets* to download, alphabetical from Abkhaz (`translator.lua:27`); Wikipedia language is *raw space-separated ISO codes typed on the e-ink keyboard* (`readerwikipedia.lua:148-173`). Settings for this one goal are split across four owners (Dictionary / Wikipedia / Translation panels + the single-word default in Highlight settings). Translation source is a 4-toggle truth-table (`translator.lua:378-431`).

**Changes that close the gap.**
- **Put Translate into the default card layout** beside Dictionary and Wikipedia — zero customization.
- Replace both long language lists *and* the Wikipedia free-text code box with **ONE ranked picker** (UI + document + recent languages pinned on top, full list below).
- Consolidate the four settings islands into one **"Lookup"** settings group (Dictionaries / Translation / Wikipedia / Behavior); move the single-word-hold default here.
- Collapse the source-language toggle soup to one **"Translate from: [Auto]"** picker; make fuzzy-search a silent global default (delete the ★ MultiConfirmBox knob-about-a-knob); de-rank the CIA World Factbook out of catalog slot #1.

---

## 5. Adjusting comfort (light / font / margins)

**Target.** The reader makes the text bigger, the screen warmer, the margins roomier — once — and **every book obeys forever.** All light controls (brightness, warmth, **night mode**) live in ONE popup, one tap from the gear, with "Auto warmth at night" right there. All text controls (size, weight, contrast, line spacing) live in ONE "Text" panel grouped by *how it looks*, not by which module owns the widget. Margins couple by default (one control moves both sides); splitting them is the buried exception. This is the heart of the brief: comfort settings are about the reader's eyes and hands — they are **BODY settings and persist globally**, never re-fought per book.

**Today's friction.** This is KOReader's deepest, most consistent failure. **BODY settings persist per-document** (`readerconfig.lua:192-194`, `configurable.lua:40,45-56`): set your font size in book A, open book B, it reverts — the single most-changed setting silently fails to stick, and the only escape is a hidden long-press "Set as default" (`configdialog.lua:1392-1419`). Font controls are split across non-adjacent tabs ("bigger" in tab 4, "bolder" in tab 5). T/B margins are *three* rows including a "Sync T/B Margins" knob-about-a-knob — though L/R margins are already correctly coupled in the same file (`creoptions.lua:134-177`, the reference pattern). Night mode is exiled to a flat menu checkbox instead of the light popup; auto-warmth/auto-dim are buried two levels deep under a "Screen" junk drawer (`reader_menu_order.lua:147,153`). Rare typographic internals (hinting, kerning, render_dpi) clutter the bar the reader swipes every session.

**Changes that close the gap.**
- **Persist BODY settings globally by default** — font size, weight, margins, line spacing, contrast, brightness, warmth write to `G_reader_settings`; only document-fixes (render mode, embedded CSS, crop) stay per-doc. **Invert the gesture**: plain tap = "for all my reading", buried long-press = "just this book."
- Regroup font controls into **ONE "Text" panel** by goal (size / weight / contrast / spacing); demote hinting/kerning/dpi/word-expansion to an ADVANCED sub-page.
- **Couple T/B margins** like L/R (one control, split buried); delete the `sync_t_b_page_margins` toggle.
- Add **Night mode into the FrontLightWidget popup** and pull auto-warmth/auto-dim out of the Screen junk drawer to live with the light goal.

---

## The one structural move underneath all five

Every journey above is blocked by the same two root causes, and fixing them is mechanically cheap because the IA is already data-driven (one declarative order file per app):

1. **Organize by the user's GOAL, not by which module/plugin built the feature.** One Settings home, verbs in verb-tabs, content-sources in one "Get content" home, stats in one "Reading" home, light in one popup. This kills the wrong-guess refresh tax, the junk drawers, and the Reader/FileManager drift in a single structural pass.

2. **BODY settings (eyes/hands — font, size, margins, spacing, light, contrast, reflow preference) persist GLOBALLY by default; BOOK settings (render-fix, crop) stay per-document.** This is the difference between "a thing you re-fight every book" and Kindle-grade invisible.

The north star is not *fewer features* — KOReader has vastly more than Kindle, and that depth is a gift to the reader who reaches for it. The north star is that the **median reader who just wants to read never pays the e-ink wrong-guess tax to find the obvious thing**, and never has to set their comfort twice.


---

# Appendix C — Defaults & knob audit

This is a synthesis task. I have all the data I need in the audit JSON. Let me produce the consolidated knob audit directly.

# Consolidated Knob Audit — KOReader (e-ink defaults & knob discipline)

Grouped by verdict bucket. Each row gives the knob, its current home/behavior, the proposed default, and the one-line rationale (3-question test / body-vs-book / e-ink cost).

---

## SURFACE — earns top-level, frequent personal control (keep, but fix default/placement)

| Knob | Current state | Proposed default | Why it earns SURFACE |
|---|---|---|---|
| **Font size** | Bottom config bar, per-doc | Live; **persist GLOBALLY** | Most-changed setting; users differ; no universal size. (`creoptions`/`readerconfig.lua:192-194`) |
| **Font weight ("Bolder/Lighter")** | tab 5 (contrast), per-doc | Relabel plain-language; global | Daily comfort dial; relabel from `font_base_weight` |
| **L/R margins (coupled)** | Already one buttonprogress ✓ | Keep; persist global | Reference-correct coupling (`creoptions.lua:134-177`) |
| **T/B margins (coupled)** | THREE rows + sync toggle | **ONE coupled buttonprogress**; global | Collapse to match L/R; split→ADVANCED |
| **Line spacing** | per-doc | Live; global | Daily comfort dial |
| **Contrast / font_gamma** | tab 5 / KOPT contrast | Live; global | Core knob for messy scans |
| **Brightness + Warmth + Night mode** | Brightness/warmth in popup; **night mode exiled to flat checkbox** | **All three in FrontLightWidget popup**; already global ✓ | Three siblings about light → one home (`common_settings_menu_table.lua:266-272`) |
| **Reflow on/off (PDF)** | Last row of "Text Size" tab 5 | **Promote to first "Make readable" panel**; global | #1 fix for bad scans (`koptoptions.lua:471`) |
| **Fit: page vs content (PDF)** | Buried in Zoom maze | Two-choice toggle, first panel | The only zoom choice most readers need |
| **Dictionary / Wikipedia / Translate** on lookup card | **Translate excluded from default layout** | **Add Translate to default row** `[prev,highlight,next]/[wiki,translate,close]` | Median user is cross-language (`readerdictionary.lua:114-117`) |
| **"Translate to" language** | 249-item alpha radio | **Ranked picker** (UI lang + doc lang + last-N pinned) | Convert long scroll → one tap (`translator.lua:27`) |
| **In-book full-text search** | 8th in Search tab below 7 lookup tools | **Top of Search tab** | Search tab's job; rank by verb (`reader_menu_order.lua:204-219`) |
| **Status bar: always-show 2-3 items** | `all_at_once=false`, 7-state cycling tap | **`all_at_once=true`** w/ page+%+thin bar | Footer's one job is "where am I"; cycling can blank it (`readerfooter.lua:501`) |
| **Library home (recency-ranked)** | Opens raw filesystem folder | **Recent-first book view** as default `Start with` | Median goal = resume/recent (`filemanager.lua:1319`) |
| **First-run: language + open-a-book** | English manual wall | **Welcome card, 2 taps** | Setup not documentation (`quickstart.lua:51-384`) |
| **"Get content" home** | OPDS in Search, rest in Tools | **One top-level "Get content"** (Catalogs/Wallabag/News/Cloud) | One inbox concept (`filemanager_menu_order.lua:122-167`) |

---

## SETTING — one level deep, set-once, GLOBAL persistence (consolidate, demote from top)

| Knob | Current state | Proposed default | Note |
|---|---|---|---|
| **ONE unified "Settings" tab** | Config scattered across 4+ tabs, 2 copy-pasted order files | Single goal-grouped Settings (Display/Reading/Device/Languages/Network) from one shared module | Root-cause fix; kills Reader/FM drift |
| **ONE "Lookup settings"** | Dictionary + Wikipedia + Translation in 3 sibling panels + single-word-hold in Highlight settings | Collapse to one group w/ Dict/Translation/Wiki/Behavior sub-taps | (`reader_menu_order.lua:221-227`) |
| **ONE "Search settings"** | `search_settings` + `fulltext_search_settings` (registered in two places) | Single page; no double registration | (`reader_menu_order.lua:221-227`) |
| **ONE "Navigation" config page** | TOC/bookmark/bookmap/pagebrowser/skim settings across 5 homes | Co-locate; bookmark settings OUT of TOC menu | (`reader_menu_order.lua:32-47`) |
| **view_mode (page vs scroll)** | per-doc surfaced | Set-once global | |
| **Status bar style / position** | Footer + duplicate Alt header | One "position: bottom/top" re-targeting same items | Delete Alt parallel toggle set (`readerfooter.lua:1088`) |
| **Auto-warmth at night (on/off)** | 20-40 knob forest under Screen | Single on/off w/ sun-based defaults | (`autowarmth.koplugin/main.lua:611-688`) |
| **Global "Downloaded content folder"** | 4 separate per-plugin dirs | One global default; per-source = ADVANCED override | Body-scope "where reading lands" (`opdsbrowser.lua:906` etc.) |
| **"Start with", home folder, items-per-page, mosaic cols×rows** | OK kind of knob | Keep as SETTING ✓ | Already correct discipline |
| **Gesture intervals/timings, invert/swap page-turn buttons** | Scattered input homes | One "Controls" home by input-type | (`gestures main.lua:669-866`) |
| **Notifications: Off/Important/All** | 7 source-bit toggles named by emitting module | One 3-way setting, default "All" | (`screen_notification_menu_table.lua:53-59`) |
| **Export target** | Disabled until manually toggled | **Default Markdown→Highlights folder enabled** | Export must work on first press (`exporter.koplugin/main.lua:143-150`) |

---

## ADVANCED — real but rare; good default visible, override buried one tap

| Knob | Proposed default (visible) | Where it goes |
|---|---|---|
| **font_hinting** | `auto` (2) | Rendering sub-page (`creoptions.lua:630`) |
| **font_kerning** | `best` (3) | Rendering sub-page (`creoptions.lua:645`) |
| **render_dpi / Zoom factor** | 96 | Rendering / manual-zoom |
| **smooth_scaling, word_spacing, word_expansion** | defaults | Rendering sub-page |
| **block_rendering_mode / Render Mode (4-way)** | web(new)/legacy(opened) ✓ | "Fix this book's layout" group, relabel plain-language (`readertypeset.lua:51-64`) |
| **embedded_css, embedded_fonts, djvu_render_mode, style_tweaks, set_render_style** | book-scoped, stay per-doc ✓ | These are genuine BOOK exceptions |
| **PDF zoom: columns/rows/factor/overlap/8-way direction** | fit-page / fit-content as the two surfaced modes | Manual-zoom ADVANCED (`koptoptions.lua:160-336`) |
| **PDF dewatermark, background cleanup, auto-straighten, white threshold, writing dir, max_columns** | per defaults | "Clean up scan" group (`koptoptions.lua:548,561,139`) |
| **Rotation (PDF)** | demote from tab #1 | Fold into "Page" tab (`koptoptions.lua:42`) |
| **Independent T-vs-B and L-vs-R margins** | coupled is default | "more options" DoubleSpinWidget (already exists) |
| **Full 203-action dispatcher catalog** | Common bucket on top | Below searchable picker (`dispatcher.lua:1067-1075`) |
| **Custom multiswipe recorder; 3-4 segment multiswipes** | 8 cardinal on first page | "More multiswipes (advanced)" (`gestures main.lua:411-447`) |
| **Anchor QuickMenu, Always active, Execute-one-by-one** | off | "More options" row, off primary path |
| **Per-book dict priority (SortWidget), per-book fuzzy-off** | global fuzzy-on default | Buried override (`readerdictionary.lua`) |
| **Raw ISO-code Wikipedia language entry** | picker is front door | Buried text escape hatch (`readerwikipedia.lua:148-173`) |
| **Per-book highlight color/style; per-char boundary nudge; write-into-PDF** | global highlight look default | Buried (`readerhighlight.lua:413`) |
| **Regex search, case-sensitivity, words-in-context** | off / sane | Behind "more" on search dialog (`readersearch.lua:311-324`) |
| **plugin_management, patch_management, terminal, developer_options, advanced_settings (104-key editor)** | hidden, device-gated | Single "Developer" page; categorized index not flat alpha (`filemanagersetdefaults.lua:85`) |
| **doc_setting_tweak → "Use these settings for this folder"** | one-tap from folder long-press | Raw-Lua editor buried (`docsettingtweak.koplugin`) |
| **AutoWarmth expert mode, twilight types, schedules, FL-off-during-day, R/G/B Configure** | single on/off visible | Behind "More options" (`autowarmth main.lua:632`) |
| **Wallabag/News/Dropbox credentials, per-feed filter/block CSS, app-key flow** | minimal | One SETTING screen + per-feed Advanced (`wallabag main.lua`, `feed_config.lua`) |
| **Single-mode footer cycling, chapter-markers on/off, presets** | always-show is default | Buried (`readerfooter.lua`) |

---

## DELETE — no real per-user difference, or a correct answer exists → hard-code; and knobs-about-knobs to bury

### Knobs-about-knobs (bury the coupling, make common case silent)

| Knob | Verdict | Hard-coded behavior |
|---|---|---|
| **sync_t_b_page_margins** | DELETE | Coupling is the silent default (`creoptions.lua:178-193`) |
| **"Highlight prompt" (none/style/color/both)** | DELETE | Highlight applies current look silently; per-highlight edit popup is the override (`readerhighlight.lua:379-384`) |
| **"Also show default highlight color"** | DELETE | Pick universal behavior, hard-code (`readerbookmark.lua:229-242`) |
| **"Use highlight color for selection" / "Show reminder on book opening"** | DELETE→ADVANCED | (`readerhighlight.lua:489-501,667`) |
| **Fuzzy-search MultiConfirmBox (hold-to-set-global ★)** | DELETE | Fuzzy-ON silent global default; per-book disable = plain ADVANCED toggle (`readerdictionary.lua:1888-1921`) |
| **"Translate from book language" + "Auto-detect source" + explicit "Translate from"** | DELETE trio | One `Translate from: [Auto]` picker (`translator.lua:378-431`) |
| **"Show all results on text selection" (search)** | DELETE | Button label ("All" vs arrows) already decides (`readersearch.lua:96-104`) |
| **"Results per page" coupled to "Max lines per result"** | DELETE | Flexible-height silent default (`readersearch.lua:165-167`) |
| **"Use this mode everywhere" (CoverBrowser)** | DELETE | One universal display-mode default across all 3 surfaces (`coverbrowser main.lua:142-153`) |
| **Execute / Execute-one-by-one / Show-as-QuickMenu tri-state** | DELETE as default | "Execute all" implicit; choice only when >1 action (`dispatcher.lua:1120`) |
| **"Turn on multiswipes" top-level row** | DELETE from top | First-use ConfirmBox already gates (`gestures main.lua:873`) |
| **"Swipes always active"** | DELETE/bury | No universal-default failure (`page_turns.lua:107`) |
| **Bind-chapter-nav-to-ticks + chapter-titles-from-ticks** | DELETE→ADVANCED | Collapse behind tick-ignore (`readertoc.lua:1311-1341`) |
| **Footer marker-width / min-bar-width / lock-width / initial-position marker** | DELETE | Pick good fixed pixel values; fail 3-question test (`readerfooter.lua:1382-1440`) |
| **Wallabag mark-as-read 5-toggle fan-out (keep 1), history-removal toggles, 4 network-timeout values** | DELETE from UI | Hard-code; timeouts to config file only (`wallabag main.lua:205-589,430-489`) |
| **News per-feed: hand-edit feed_config.lua as UI** | DELETE as UI | One field "paste URL"; CSS fallback silent (`feed_config.lua:1-57`) |

### Items with a correct answer that exists (hard-code / remove)

| Item | Verdict | Action |
|---|---|---|
| **"tools" + "more_tools" two-drawer split** | DELETE | Collapse into goal-based homes (no "tool" concept exists) |
| **"NEW:"-prefix orphan-into-first-tab behavior** | DELETE | Route to dedicated "More" home, ranked last (`menusorter.lua:184-185`) |
| **Duplicate copy-pasted setting blocks across 2 order files** | DELETE | Single shared source of truth |
| **Duplicate "Cloud storage" vs "Cloud storage+"** | DELETE one | Keep superset, title "Cloud storage" (`cloudstorage.koplugin/main.lua:16`) |
| **Dead `auto_frontlight` menu lines** | DELETE | Purged plugin, no table (`reader_menu_order.lua:193`, `filemanager_menu_order.lua:139`) |
| **mem_usage in footer items list** | DELETE | Dev-only; gate behind debug flag (`readerfooter.lua:1467`) |
| **defect_size, detect_indent (PDF)** | DELETE | Already `show=false`; remove dead table rows (`koptoptions.lua:671,683`) |
| **CIA World Factbook as dict catalog slot #1** | DELETE from #1 | Language-rank the catalog (`dictionaries.lua:5-12`) |
| **Three separate lookup histories (dict/wiki/vocab)** | DELETE split | One "Lookups" history keyed by word |
| **Three-places "statistics" hunt (Tools/Main/Help)** | DELETE split | Co-locate book_status + stats under one "Reading" home |
| **Duplicate Alt status bar toggle set** | DELETE | One item set, position setting re-targets it (`readercoptlistener.lua:373-460`) |
| **Notification toast on every config-panel Set\*** | DELETE when panel-originated | Panel widget is the feedback (`readerfont.lua:208-274`) |
| **Free-form InfoMessage icon string as severity mechanism** | DELETE | Typed `.error{}/.success{}/.info{}` constructors; errors hard-code no-timeout/no-any-key-dismiss (`infomessage.lua:65`) |
| **Device-branched 2-3× quickstart content** | DELETE as onboarding | Collapse to single reference doc under Help |

---

## The persistence-scope flips (book → global body-settings) — the single highest-impact theme

Every BODY knob below currently writes to per-doc `doc_settings`/`.sdr` and silently reverts on the next book; the only escape is an undiscoverable long-press "Set as default". **Flip all to write `G_reader_settings` (global) by default; invert the long-press to mean "just this book".**

| Body knob | Current scope | Proposed | Evidence |
|---|---|---|---|
| font_size, font_base_weight | per-doc | **GLOBAL** | `configurable.lua:40,45-56`; `readerconfig.lua:192-194` |
| h/t/b margins, line_spacing, font_gamma | per-doc | **GLOBAL** | same |
| font_hinting, font_kerning | per-doc | **GLOBAL** (as ADVANCED defaults) | `creoptions.lua:630,645` |
| PDF contrast, reflow preference, font scale, white threshold | per-doc | **GLOBAL** | `readerconfig.lua:20`; `koptinterface` |
| Highlight color/style/look | per-doc | **GLOBAL** | `readerhighlight.lua:413` vs `:417` |
| Footer items/verbosity | already global ✓ | keep | `readerfooter` (one place KOReader gets it right) |
| Frontlight/warmth/night_mode | already global ✓ | keep | `devicelistener.lua:26` (the other place it's right) |

**Stay BOOK-scoped (correct as-is):** render mode, embedded_css, embedded_fonts, view_mode (debatable→global), djvu_render_mode, style_tweaks, manual crop bbox, auto-straighten angle, per-scan white threshold override.

---

## Top 5 structural moves (each collapses many rows above)

1. **Flip body-settings persistence to global** (`configurable.lua:40,45-56`) — fixes the single most-felt frustration; eliminates the one-at-a-time "Set as default" ritual.
2. **One goal-organized Settings tab from one shared module** — kills the 4-tab scatter, the 2-file copy-paste drift, and the wrong-guess refresh tax.
3. **Couple T/B margins like L/R; delete sync toggle** — template already exists at `creoptions.lua:134-177`.
4. **Flat searchable action picker + "Common" bucket** replacing 7 dispatcher sections (`dispatcher.lua:1067-1075`) — every gesture/key flow funnels through it.
5. **Status bar `all_at_once=true` + non-destructive tap** (`readerfooter.lua:501,535`) — footer answers "where am I" on first paint with zero refresh-cost taps.


---

# Appendix D — Full per-surface findings (15 surfaces)


## Top-level menu information architecture (KOMenu top menu: tab bar + nested touch menus) in Reader and FileManager

**Top fix:** Collapse configuration into ONE goal-organized 'Settings' tab sourced from a single shared module, and make the remaining tabs pure verbs (Read/Navigate, Look-up, Add-content, App). Today 'where does setting X live' is answered by 'which module wrote it' across 4+ tabs and 2 copy-pasted order files -- that is the root cause feeding every other sin here (the wrong-guess refresh tax, the junk drawers, the Reader/FM drift, the three-places statistics hunt). One Settings home with goal-based groups, fed by one shared definition rendered identically in Reader and FileManager, eliminates the duplication-drift AND the categorization guessing in a single structural move, using the IA's own already-good data-driven order-file substrate.

**What works:**
- Data-driven IA: the entire tree is one declarative order file per app (reader_menu_order.lua, filemanager_menu_order.lua) merged with flat items by menusorter.lua. The IA can be redesigned by editing one list without touching callbacks (readermenu.lua:348-351). This is exactly the right substrate to FIX the problems below cheaply.
- Pagination, not infinite scroll: touchmenu.lua:653-665 computes perpage and breaks long tabs into discrete pages with Page X of Y chevrons rather than ghosting free-scroll. This degrades gracefully on e-ink (each page is one clean refresh) instead of the smear of a long scroll-list. It does not FIX over-long tabs, but it is the least-bad rendering of them.
- One-tap-deeper sub-bucket grouping (Setting > Device, Setting > Network) is the correct e-ink move: a predictable label opens a fresh page rather than forcing a scroll. Depth here is cheap and used correctly. The failure is upstream (which tab owns the concept), not the descent itself.
- Per-context tab memory (readermenu_tab_index per-document, filemanagermenu_tab_index global) and the onMenuSearch escape hatch (search_menu) are genuine mitigations: a user who keeps returning to one tab lands there, and search bypasses the hunt. Good instincts, applied as bandaids over a structural problem.
- Last-used tab restore plus separators (----) inside tabs show someone tried to impose visual grouping; the bones of intent are there.

**Problems:**

- **[CRITICAL · long-scroll-list]** The 'tools' tab is an explicitly-named junk drawer: 12 unrelated plugins listed in no discernible rank order (read_timer, calibre, exporter, statistics, progress_sync, cloudstorage, move_to_archive, wallabag, news_downloader, text_editor, profiles, qrclipboard), immediately followed by a second drawer 'more_tools' hiding 9 more. At perpage cap of 10 this tab ALONE spills to page 2. The order is not alphabetical, not frequency-ranked, not grouped by purpose.
  - *Evidence:* reader_menu_order.lua:176-203; touchmenu.lua:471 (max_per_page_default=10) forces 12 items onto 2 paginated pages
  - *Fix:* This is cardinal sin #1 + #2 fused. There is no universal 'tool' concept a reader holds in their head; these are unrelated VERBS. Split by goal, not by 'is-a-plugin': move statistics to a Reading/Progress home, profiles is configuration not a tool (SETTING), wallabag/news_downloader/calibre/cloudstorage/opds are all 'get content in' (a single 'Add content' home), qrclipboard/exporter are share/export. Rank whatever remains by actual launch frequency. Hard-target: no tab exceeds one painted page (<=10 leaf items). Delete the 'more_tools' second drawer entirely by absorbing its contents into proper homes (plugin_management/patch_management/terminal/developer_options are ADVANCED, buried once).

- **[CRITICAL · wrong-guess-IA]** Settings are scattered across 4+ tabs with no single Settings destination. A reader who wants to 'change a setting' must already know which module wrote it: eye/device settings in 'setting', ToC display in navi>navi_settings, font/typography/render in 'typeset', dictionary/wiki/translate config in search>search_settings, and in FileManager additionally filemanager_settings + tools>advanced_settings/developer_options.
  - *Evidence:* reader_menu_order.lua:69-86 (setting), 32-48 (navi_settings), 49-68 (typeset), 221-227 (search_settings); filemanager_menu_order.lua:12-22, 149-150
  - *Fix:* Cardinal sin #2 at the top level. Kindle has ONE settings home. The wrong-guess cost is paid as a full e-ink refresh per wrong tab. Consolidate every 'thing you configure' under one 'Settings' tab grouped by the user's goal (Display, Reading, Device, Dictionaries/Languages, Network). Tools tab becomes pure VERBS (things you run). navi_settings and search_settings move under Settings; the parent tabs keep only verbs (ToC/bookmarks under navigation; dictionary lookup under search).

- **[HIGH · wrong-guess-IA]** 'Reading statistics' lives in three different code locations feeding three different tabs/paths, so a reader hunting for their stats must guess among Tools, Main, and Help. statistics plugin -> Tools; book_status -> Main; system_statistics -> Main>Help.
  - *Evidence:* plugins/statistics.koplugin/main.lua:1049-1051 (menu_items.statistics, registered into tools), frontend/apps/reader/modules/readerstatus.lua:18-20 (menu_items.book_status into main), plugins/systemstat.koplugin/main.lua:317-319 (menu_items.system_statistics into help)
  - *Fix:* Three wrong-guess refreshes for one mental concept ('how's my reading going'). The split is by code ownership (a plugin vs a core module vs another plugin), not user intent. Co-locate book_status + reading statistics under one 'Reading' home (a verb the reader runs about THIS book and overall). system_statistics is a different concept (device/battery) and correctly belongs under Device/About, but it should not be labeled 'statistics' in a way that competes.

- **[HIGH · inconsistency]** Reader and FileManager menus are copy-pasted then hand-diverged, so the SAME conceptual setting is present, absent, or relocated depending on which app you opened the menu from. FM 'screen' drops coverimage; FM 'setting' drops status_bar; FM 'taps_and_gestures' is truncated to a single item (loses follow_links/page_turns/scrolling/long_press); FM 'document' adds document_metadata_location_move; FM 'main' drops book_status/book_info.
  - *Evidence:* reader_menu_order.lua:144-147 vs filemanager_menu_order.lua:96-98 (coverimage missing); reader 85 (status_bar) absent in FM setting 23-39; reader taps_and_gestures 161-174 vs FM 112-121 (truncated); FM document 42 adds document_metadata_location_move; reader main 237-238 vs FM 172-186
  - *Fix:* Two literal copies of the same blocks (network/device/navigation are byte-identical) guarantee drift on every edit. Body settings (frontlight, screen, device, network, gestures) are about the reader's eyes/hands and do NOT differ by app context -> they must come from ONE shared source of truth rendered identically in both. Only genuinely document-scoped items (typeset, ToC) legitimately disappear when there's no document. Extract the shared 'Settings' subtree into a single module both order files include; the app difference is purely which document-scoped tabs are appended.

- **[HIGH · wrong-guess-IA]** Typesetting has two homes: the top-menu 'typeset' tab (change_font, typography, set_render_style, style_tweaks) AND the separate bottom config menu (readerconfig.lua) where font size/margins/line-spacing live. The same act -- 'change how the text looks' -- is split across two entirely different surfaces with no cross-reference, and the split follows code structure (top KOMenu vs bottom readerconfig), not any user distinction.
  - *Evidence:* reader_menu_order.lua:49-68 (typeset tab: change_font, typography, render style) vs frontend/apps/reader/modules/readerconfig.lua:1,61-86 (separate bottom config menu owns font SIZE/margins/spacing)
  - *Fix:* A reader thinking 'make the text bigger / change the font' has a 50/50 chance of opening the wrong surface -- and on e-ink that wrong guess plus back-out is two refreshes. Font family (typeset) and font size (bottom config) are the same intent fractured by which module owns the widget. At minimum, the typeset tab's font/typography entries should be the SAME surface the bottom bar opens (or deep-link to it), so there is one 'Text appearance' destination reachable from either gesture.

- **[HIGH · wrong-persistence-scope]** Body settings (font, typography, render style, style tweaks) sit in the document-scoped 'typeset' tab and default to per-document, so a reader who sets a comfortable font must re-fight it per book, while truly global eye settings (frontlight, night_mode) correctly sit global at the top of 'setting'. The structural placement itself signals the wrong persistence scope.
  - *Evidence:* reader_menu_order.lua:49-56 (typeset = document-scoped font/typography) vs 72-73 (frontlight/night_mode global in setting)
  - *Fix:* Per the BODY-vs-BOOK rule: font family, size, typography, line spacing, margins are about the reader's eyes and should persist GLOBALLY by default; only a render-fix for a specific broken EPUB is BOOK-scoped. Putting font under the document tab teaches the wrong default. Move font/typography to the global 'Display' settings home (persist globally), and leave a buried per-document override ('use different appearance for this book') as ADVANCED. style_tweaks / set_render_style / djvu_render_mode are the genuinely BOOK-scoped exceptions and stay document-scoped.

- **[MEDIUM · discoverability]** Orphaned plugin entries auto-append into the FIRST tab with a literal 'NEW: ' text prefix when no order entry or sorting_hint matches. Any plugin can silently inflate whichever tab happens to be first (navi in Reader, filemanager_settings in FM), pushing a long tab even longer and dropping an item into a wrong, unpredictable home.
  - *Evidence:* menusorter.lua:14 (orphaned_prefix 'NEW: '), 168-169 (prepend prefix), 184-185 (table.insert into menu_table['KOMenu:menu_buttons'][1] when no sorting_hint)
  - *Fix:* Best-effort placement into 'the first tab' is unpredictable categorization by construction (sin #2). The default dumping ground should be a dedicated 'Tools/More' verb home, never tab index 1, and never the navi (reading-navigation) tab. Better: require every registered item to declare a goal-bucket; orphans go to a single visible 'More' list, ranked last, not interleaved into a reading tab with a NEW: badge that never sorts.

- **[MEDIUM · wrong-guess-IA]** The 'main' tab is itself a mixed junk drawer: navigation (history, open_previous_document, favorites, collections, bookmark_browser), document-info (book_status, book_info), device action (mass_storage_actions), and app-lifecycle (ota_update, help, exit_menu) all share one tab. A reader looking to exit, to see book info, or to open a recent book all land in the same grab-bag.
  - *Evidence:* reader_menu_order.lua:229-246
  - *Fix:* Three unrelated goals (resume/open content, info about this book, quit/update the app) crammed under one icon. Split by goal: recents/favorites/collections belong with content access; book_status/book_info belong in the 'Reading' home alongside statistics; exit/restart/ota are app-lifecycle and can stay as a final 'main/app' home. Rank within whatever remains by frequency (history first -- most-used).

- **[MEDIUM · wrong-default]** The search tab mixes a settings submenu with verbs, and the Reader vs FM verb sets diverge (Reader has translate_current_page, vocabbuilder, fulltext_search, bookmark_search; FM has file_search, opds, no translate). The first item in the tab is search_settings (a config bucket), not the most common verb (dictionary lookup).
  - *Evidence:* reader_menu_order.lua:204-227 (search_settings listed FIRST at 205, before dictionary_lookup at 207); filemanager_menu_order.lua:152-171 (divergent verb set, opds/file_search)
  - *Fix:* The answer a reader wants 95% of the time (look up a word) should be on the first painted line; a config bucket should not lead the list. Move search_settings out to the unified Settings home (Dictionaries/Languages group). Rank the tab by frequency: dictionary lookup first, then wikipedia, translate, then fulltext. This is a one-line reorder in the order file -- cheapest high-value fix on this tab.

**Kindle gap:** Kindle/Apple Books present ONE settings destination and a tiny set of always-visible reading controls (font/size, brightness, Go To, dictionary-on-tap). A reader never guesses which 'module' owns a setting because the IA is organized by the reader's goal, not by which engineer shipped the feature. KOReader instead exposes 7 tabs organized by code ownership, scatters configuration across 4+ of them, fractures 'change the text' across a top menu and a separate bottom menu, and offers two explicitly-named junk drawers (tools, more_tools) plus a 'NEW:'-prefixed orphan dumping ground. Where Kindle makes the right thing the default and demotes depth behind one predictable tap, KOReader makes EVERYTHING a top-or-near-top sibling and lets the reader pay the e-ink wrong-guess tax (a refresh each way) to find anything. The gap is not features -- KOReader has vastly more -- it is that the median reader's two most common acts (resize/restyle text, look up a word) and most common lookup (their reading stats) each require knowing internal module boundaries, which a Kindle reader never does.

**Defaults verdict:** SURFACE (top-level, frequent): dictionary lookup, font/size/brightness (unify with bottom config), Go To / ToC, reading progress+stats (one home), recents/history. SETTING (one deep, set-once, GLOBAL persistence): all device/screen/network/gesture/language config consolidated into ONE Settings tab grouped by goal; font/typography persisted globally not per-doc. ADVANCED (real but rare, buried, good default visible): plugin_management, patch_management, terminal, developer_options, advanced_settings, style_tweaks/render-style per-document overrides, the orphan 'More' list. DELETE/hard-code: the 'tools' vs 'more_tools' two-drawer split (collapse to goal-based homes), the duplicate copy-pasted setting blocks across the two order files (single source of truth), the 'NEW:'-into-first-tab orphan behavior (route to a dedicated More home instead), search_settings/navi_settings as separate per-tab config buckets (fold into Settings).

## Reading config panel for EPUB/reflowable (CRE bottom-bar quick settings)

**Top fix:** Make BODY settings persist GLOBALLY by default. Right now font_size, margins, line_spacing, contrast and weight save into doc_settings (readerconfig.lua:192-194) and revert on the next book unless the reader discovers the hidden long-press 'Set as default' (configdialog.lua:1392-1419). Split the configurable table so eye/hand knobs write to G_reader_settings (carry everywhere) while document-fix knobs (render mode, embedded CSS/fonts, view mode) stay per-document — and invert the gesture so a plain TAP means 'for all my reading' (the actual goal) with 'just this book' as the buried exception. This single change converts the panel from 'a thing you re-fight every book' to Kindle-grade invisible, and it fixes the most-changed setting first.

**What works:**
- L/R margins coupling is the reference-correct pattern: ONE buttonprogress moves both sides together (creoptions.lua:134-177), with independent L/R demoted to a 'more options' DoubleSpinWidget. This is exactly how coupled defaults should work and proves the codebase CAN do it right.
- cjk_width_scaling is correctly demoted to hidden (show=false, creoptions.lua:543), reachable only via Word Expansion's other_button. Proof the team understands DELETE/ADVANCED demotion when they choose to apply it.
- Render Mode default logic is genuinely smart: new books default to 'web', previously-opened books are pinned to 'legacy' to keep existing highlights valid (readertypeset.lua:51-64). The DEFAULT is well-reasoned even though the surfaced control is bad.
- Tabs-as-icons-at-bottom is the right e-ink IA primitive: switching tab = one clean page transition (CHEAP per the cost model), far better than one giant scroll list. The container structure is sound; it's the contents/labels that fail.
- Font FACE picker is correctly kept OUT of this quick panel (it's a long radio list, an e-ink anti-pattern) — keeping it elsewhere is defensible. The problem is only that it lives in a DIFFERENT menu than every other font knob, not that it's excluded here.
- hide_on_apply on margins/line-spacing (4 options) is a nice e-ink touch: panel closes so you immediately see the re-rendered result without a second refresh to dismiss it.

**Problems:**

- **[CRITICAL · wrong-persistence-scope]** BODY settings (font size, margins, line spacing, contrast, weight — pure eye/hand settings) persist PER-DOCUMENT, not globally. ReaderConfig:onSaveSettings writes the entire 'configurable' table into doc_settings. Set your font size in book A, open book B, it reverts to default. The ONLY escape is a hidden long-press 'Set as default' gesture (onMakeDefault) with no visible affordance.
  - *Evidence:* readerconfig.lua:192-194 (saveSettings -> doc_settings); configdialog.lua:1392-1419 (onMakeDefault is the sole global path, triggered only by long-press)
  - *E-ink cost:* The cost isn't one refresh — it's that the median reader re-does font size on EVERY new book forever, each adjustment being a full re-render + Notification toast. The single most-changed setting silently fails to stick, which is the opposite of Kindle-grade invisible.
  - *Fix:* PERSIST BODY SETTINGS GLOBALLY by default. Split the configurable table: body knobs (font_size, h/t/b margins, line_spacing, font_gamma, font_base_weight) save to G_reader_settings; book knobs (block_rendering_mode, embedded_css, embedded_fonts, view_mode) stay per-document. Invert the long-press: tapping = set globally (the common goal); a buried 'just this book' override is the exception.

- **[HIGH · knob-about-knob]** T/B margins are THREE top-level peer rows: sync_t_b_page_margins (a toggle), t_page_margin, b_page_margin. sync_t_b_page_margins is a textbook 'knob about a knob' — its entire job is to change whether the other two move together.
  - *Evidence:* creoptions.lua:178-193 (sync toggle), 194-246 (t_page_margin), 248-298 (b_page_margin). Both t/b already share a 'more options' DoubleSpinWidget via names={t_page_margin,b_page_margin} (lines 232, 284) — the coupled control already EXISTS underneath.
  - *E-ink cost:* Three rows where one belongs means more vertical real estate, and the sync toggle invites a wrong-guess detour: reader wanting 'a bit more top breathing room' must first reason about a coupling toggle before touching a margin. Each wrong tap = a refresh each way.
  - *Fix:* COUPLE BY DEFAULT exactly like L/R: replace all three rows with ONE 'Top/Bottom Margins' buttonprogress that moves both together. Move independent T-vs-B into the already-existing 'more options' DoubleSpinWidget. DELETE sync_t_b_page_margins as a surfaced knob — coupling becomes the silent default, splitting becomes the buried exception.

- **[HIGH · wrong-guess-IA]** Font controls are split across two NON-ADJACENT tabs. Size / word-spacing / word-expansion live in tab 4 (textsize); weight / hinting / kerning / contrast live in tab 5 (contrast). A reader who wants 'make the text bolder/darker' must guess which of two tabs owns it.
  - *Evidence:* creoptions.lua:412-565 (tab 4 font) vs 567-663 (tab 5 contrast+weight). Grouping follows code-owner comments (-- ReaderFont) not a coherent user goal; 'bolder' (font_base_weight, line 596) and 'bigger' (font_size, line 416) are in different tabs.
  - *E-ink cost:* Wrong-guess categorization is explicitly the expensive cardinal sin on e-ink: guess tab 5, it's not there, back out (refresh), try tab 4 (refresh). 'How dark/big/bold is my text' is ONE goal split across two refreshes.
  - *Fix:* Regroup by GOAL not module. One 'Text' tab = everything about how glyphs look: size, weight, contrast, line spacing. Demote hinting/kerning/word-expansion/word-spacing/render_dpi to an ADVANCED sub-page (they fail the 3-question test — see below). First painted screen of one tab should answer 'bigger/bolder/darker/more airy'.

- **[MEDIUM · over-knobbed]** Multiple knobs occupy prime bottom-bar real estate despite failing all three knob-discipline questions (users don't meaningfully differ, a correct universal default exists, changed ~never): font_hinting (default auto), font_kerning (default best), smooth_scaling/Image Scaling, render_dpi/Zoom, word_expansion.
  - *Evidence:* creoptions.lua:630 (font_hinting default 2/auto), 645 (font_kerning default 3/best), 719 (smooth_scaling), 331 (render_dpi), 500 (word_expansion). All are set-once-or-never typographic internals. cjk_width_scaling at 543 is already correctly hidden — the same demotion treatment is warranted here.
  - *E-ink cost:* Each surfaced rare knob pushes the actually-wanted knob further down/across, and on e-ink every extra row is ghosting surface. They dilute the 'first painted screen has my answer' goal.
  - *Fix:* DEMOTE all five to an ADVANCED sub-page (good default visible, override buried), same treatment cjk_width_scaling already got. They keep working for the tinkerer; they stop taxing the median reader's bottom bar.

- **[MEDIUM · wrong-guess-IA]** Render Mode is surfaced as a raw 4-way toggle 'legacy / flat / book / web' in the quick panel with zero plain-language meaning. It's a per-document book-FIX knob (correctly defaulted) sitting next to body settings as if it were a daily reading control.
  - *Evidence:* creoptions.lua:316-330. Toggle labels are literal engine internals; the only explanation is a long-press help_text. Default logic (readertypeset.lua:51-64) is good but the surfaced control is opaque.
  - *E-ink cost:* A reader fixing a broken EPUB's layout can't tell which of legacy/flat/book/web to pick without reading help, so they tap blindly — multiple full re-renders (Render Mode forces a full reflow) to brute-force a guess.
  - *Fix:* This is a book-fix VERB, not a body setting. Move it out of the quick body-settings flow into a 'Fix this book's layout' grouping with the other per-document fixes (embedded_css, embedded_fonts). Relabel in plain language (e.g. 'Compatibility / Standard / Strict / Web') or hide behind a single 'Layout engine (advanced)' entry.

- **[LOW · other]** Every Set* handler fires a transient Notification toast on top of the live re-render. Rapid experimentation (the whole point of a quick panel) means toast + full-screen refresh per tap.
  - *Evidence:* readerfont.lua:208,217,225,233,241,249,257,265,274 — every handler ends with Notification:notify(...).
  - *E-ink cost:* On e-ink a toast is an extra partial/full refresh stacked on the re-render. Nudging font size up 4 notches = 4 re-renders + 4 toasts. Experimentation, the panel's core loop, is made visibly expensive.
  - *Fix:* Suppress the toast when the change originates from the config panel (the value is already shown on the widget). Reserve notifications for changes made via gesture/dispatcher where there's no visible widget. The panel itself is the feedback.

**Kindle gap:** Kindle / Apple Books expose ~4 body controls (font face, size, line spacing, margins, plus brightness/warmth) on ONE screen, all GLOBAL by default — you set your reading comfort once and every book obeys it forever. KOReader inverts both axes: it surfaces ~22 knobs across 6 code-owner-shaped tabs, and the body ones silently reset per book. The two things a Kindle user assumes are free — 'my text looks the way I like in every book' and 'the font controls are all in one place' — are precisely what's broken here. On Kindle, 'change the font' means one tap to a face picker that sits beside size and spacing; in KOReader the face picker is exiled to a different (top) menu entirely (readerfont.lua:340-353), so the most common font intent isn't even in the font panel. The gap is not features — KOReader has vastly more — it's that the median reader pays a tax (re-set every book, guess which tab) that the Kindle reader never sees.

**Defaults verdict:** SURFACE (keep top-level, body settings, global-persist): font_size, font_base_weight (relabel 'Bolder/Lighter'), one coupled L/R margin, one coupled T/B margin, line_spacing, font_gamma/Contrast. These pass the 3-question test and are the daily comfort dials. | SETTING (one deep, set-once, global): view_mode (page vs scroll), status_line/Alt Status Bar. | ADVANCED (real but rare, default visible/override buried): font_hinting (auto), font_kerning (best), render_dpi/Zoom, smooth_scaling, word_spacing, word_expansion, block_rendering_mode/Render Mode (move to a per-book 'fix layout' group), embedded_css, embedded_fonts, nightmode_images. | DELETE as surfaced knobs: sync_t_b_page_margins (it's a knob-about-a-knob — coupling becomes the silent default), and the separate t_page_margin/b_page_margin rows (folded into one coupled control + buried split). cjk_width_scaling is already correctly DELETE-d from the surface (show=false) — apply that same treatment to the rest of the ADVANCED list.

## PDF / scanned / messy-source handling (crop, page-fit/zoom, reflow, contrast) — the bottom KOPT config menu for paged documents

**Top fix:** Rebuild the first panel around the reader's actual goal and make body-settings global. Concretely: (1) make the first tab a 'Make this readable' panel that SURFACES exactly three things — Reflow on/off (pulled out of Text Size, koptoptions.lua:471), a two-way Fit (page vs crop-to-content), and Contrast; (2) flip BODY settings (reflow preference, contrast, font scale, white threshold) to persist GLOBALLY by default instead of per-document (readerconfig.lua:20 / the configurable load), keeping the existing hold-to-set per-document as the override; and (3) demote Rotation and the entire Zoom combinatorial maze to ADVANCED. This single change converts a 7-tab, 35-knob, per-book scavenger hunt into one predictable first screen that remembers your choices — the Kindle-grade 'just read' outcome — and it removes the most expensive e-ink cost (wrong-guess tab-hopping and per-book re-tuning) in one move.

**What works:**
- There IS a smart default that fires with zero user action: trim_page=1 ('auto') crops blank margins on open (defaults.lua:80; koptinterface.lua:192-194), and getAutoBBox has a real safety fallback — if the detected content box is <10% of the page it reverts to the full page so a bad scan can never blank the screen (koptinterface.lua:223-229). This is exactly the Kindle-grade 'it just works on open' behavior the rest of the surface lacks.
- Default zoom resolves sensibly to page/pagewidth (readerzooming.lua:66; readerkoptlistener.lua:22), so a fresh PDF fills the screen without the user touching the Zoom maze.
- Live, in-place application: tapping a toggle applies immediately with a partial refresh rather than an OK/Apply round-trip. On e-ink, see-the-result-instantly is the correct model and KOReader does it.
- Per-control HOLD-for-help (name_text_hold_callback -> optionsutil.showValues) means every cryptic glyph has an escape hatch to a plain-language explanation. The help_text strings are genuinely good (e.g. the trim_page help at koptoptions.lua:113-120 explains none/auto/semi-auto/manual clearly).
- Two genuinely-broken knobs (defect_size 'might eat content', detect_indent 'does not work') are correctly hard-hidden with show=false (koptoptions.lua:671,683) rather than shipped as live foot-guns. That is the right Delete instinct, even if executed by leaving dead code in the table.
- Tab-per-domain with last_panel_index memory (readerconfig.lua:11) means re-opening the menu returns you to the tab you were last in — good on e-ink where re-navigating costs refreshes.

**Problems:**

- **[CRITICAL · wrong-guess-IA]** 'Reflow' — the single most powerful fix for a messy/tiny-text/multi-column PDF — is buried as the LAST row of the Text Size tab (tab 5 of 7), not on Crop, not on its own tab, and not on the first painted screen. A reader whose mental model is 'this scan is unreadable, make the text flow' has no reason to look under a tab whose icon reads 'text size'. They must guess wrong across tabs.
  - *Evidence:* koptoptions.lua:471-482 (text_wrap lives under icon appbar.textsize, koptoptions.lua:421); reflow-dependent knobs are then scattered across Text Size, Page View (line_spacing 377, justification 391), and Settings (writing_direction 645, max_columns 700)
  - *E-ink cost:* Visiting 4 tabs to assemble one fix = up to 4 wrong-guess tab transitions, each a full or partial e-ink refresh in and back out. The cardinal-sin-#2 tax is paid in literal screen flashes.
  - *Fix:* Reframe the whole surface around the user's GOAL, not the module. Promote a single top-level 'Reflow' toggle to SURFACE on the very first panel (it is the most-reached-for fix for messy sources). Group ALL reflow-dependent knobs (font size, line spacing, alignment, word gap, columns, writing direction) under it as the 'when reflow is on' cluster, so fixing one bad scan is one tab, not four.

- **[CRITICAL · wrong-persistence-scope]** EVERY knob persists PER-DOCUMENT by default, including pure BODY settings (contrast, reflow preference, font scale, white threshold). A reader who always wants higher contrast on cheap scans, or always wants reflow on, must re-set it on every single book. The only path to global persistence is an undiscoverable long-press-the-value -> ConfirmBox 'Set as default'.
  - *Evidence:* readerconfig.lua:20 loads into per-doc self.configurable; the sole global path is onMakeDefault hold-gesture writing G_reader_settings (configdialog.lua:1392-1426). Nothing in the UI advertises that a hold promotes to global.
  - *E-ink cost:* Re-setting the same 3 knobs per book = repeated menu-open + multi-tab navigation + refreshes on every new document, forever. The persistence model manufactures recurring e-ink cost out of a once-and-done preference.
  - *Fix:* Split by BODY vs BOOK. BODY settings (contrast, reflow on/off, font scale, brightness-like prefs) should persist GLOBALLY by default — set once, applies everywhere. BOOK settings (manual crop bbox, auto-straighten angle, this scan's white threshold) stay per-document. Invert the default for the body cluster; keep the hold-gesture as the per-document OVERRIDE, not the only path to global.

- **[HIGH · wrong-default]** Rotation occupies tab #1 — prime, leftmost, first-painted real estate — ahead of Crop and Zoom. Rotation is a set-rarely body/device setting; for a reader fixing a scan it is almost never the first thing reached for. The thing they DO want (make this readable) is pushed right.
  - *Evidence:* koptoptions.lua:42 (appbar.rotation is the first entry in KoptOptions, therefore the first/leftmost tab via MenuBar:init configdialog.lua:733-755)
  - *E-ink cost:* First painted screen does not contain the answer -> guaranteed extra tab transition (refresh) to reach Crop/Fit. Violates 'the answer should be on the first painted screen'.
  - *Fix:* Re-rank tabs by frequency-of-real-use: Crop/Fit and Reflow first, Contrast next, Rotation demoted to the right or folded into a 'Page' tab. Rotation passes (a) users differ and (c) changed sometimes, but it is not the median first action on a messy PDF, so it should not own the first tab.

- **[HIGH · over-knobbed]** The Zoom tab is a combinatorial maze: zoom_mode_genus x Fit type x 8-way Direction x horizontal overlap x vertical overlap x zoom factor x rows/columns, with five rows mutually show_func-gated on the selected genus so the panel reflows as you poke it. The 8-way Direction icon row (LRTB...RLTB) is power-user-only yet sits in the default zoom panel.
  - *Evidence:* koptoptions.lua:160-336 — zoom_overlap_h/v (161,182), Fit (203), rows/columns (220), zoom_factor (251), zoom_mode_genus (279), 8-way zoom_direction (301-336), all gated by show_func on genus
  - *E-ink cost:* A panel that reflows its own rows as you select a genus means each poke can repaint the whole tab (full refresh) and move the control you were aiming at — the worst e-ink interaction pattern, ghosting plus a moving target.
  - *Fix:* Apply knob discipline. SURFACE only the two zoom modes a normal reader uses: 'fit page' and 'fit content (crop margins)'. Demote columns/rows/factor/overlap/direction to ADVANCED behind a 'manual zoom' affordance. Direction fails the 3-question test for the median reader (no universal default needed; not changed repeatedly) -> ADVANCED at most. The gesture affordances (pinch=page, spread=content) already cover the common case — lean on them and shrink the panel.

- **[HIGH · discoverability]** Discoverability of the entire surface is zero. There is no labeled button — the user must know to tap or swipe an invisible bottom-center screen zone, and the 7 tabs are icon-only glyphs (crop/fit/contrast guessed from tiny pictures). The good gestures (pinch=fit page, spread=fit content, double-tap=free zoom) are completely unadvertised.
  - *Evidence:* readerconfig.lua:47-126 (entry is an invisible DTAP_ZONE_CONFIG zone); tabs are icon-only (appbar.* icons, MenuBar:init configdialog.lua:744-752); gesture handlers readerzooming.lua:274-311 with no UI hint
  - *E-ink cost:* Icon-guessing forces speculative tab taps to find the right panel — each wrong guess is a refresh in and a refresh back. Hidden entry zone means users open the menu by trial, repainting the page each miss.
  - *Fix:* Add text labels (or label-on-hold) to the tab icons — a Kindle user reads 'Crop / Fit / Contrast', not glyphs. Surface the existence of the menu once (first-open coachmark) and the pinch/spread/double-tap gestures in a one-time hint. This is pure SURFACE-the-affordance work; no new knobs.

- **[MEDIUM · wrong-guess-IA]** A scattered, related fix-set forces tab-hopping for a single conceptual task: removing background gunk from a bad scan. 'Dewatermark' and 'Background Cleanup' live on Contrast, 'Auto Straighten' on Crop, 'Document Columns'/'Writing Direction' on Settings — yet all are part of 'clean up this messy source'.
  - *Evidence:* page_opt Dewatermark (koptoptions.lua:548) and background_cleanup (561) on Contrast; auto_straighten (139) on Crop; max_columns (700)/writing_direction (645) on Settings
  - *E-ink cost:* Same multi-tab refresh tax as the reflow scatter — the user pays a transition per related sub-fix that should have been co-located.
  - *Fix:* Organize by the user's goal: a single 'Clean up scan' grouping (straighten + dewatermark + background cleanup + white threshold) so a reader fixing one ugly Internet-Archive PDF stays on one panel. Group by VERB-goal, not by which code module owns the knob.

- **[MEDIUM · knob-about-knob]** Hidden coupling presented as a dead/greyed knob: Dewatermark is only ENABLED when White Threshold == 255. A user who lowered white threshold finds Dewatermark inexplicably greyed out with no stated reason, a knob-about-a-knob relationship surfaced as silent disablement.
  - *Evidence:* koptoptions.lua:554-556 enabled_func requires white_threshold==255; the dependency is invisible in the UI (only discoverable by reading help or experimenting)
  - *E-ink cost:* User toggles, nothing happens, re-opens, hunts — speculative refreshes chasing an invisible precondition.
  - *Fix:* Make the common case a silent default and stop surfacing the coupling as a greyed knob. Either auto-reset white_threshold when Dewatermark is chosen (couple them), or state the dependency inline. Do not present a disabled control whose disabled-ness is unexplained.

- **[LOW · over-knobbed]** The 8-step Margin buttonprogress and several contrast/zoom rows each expose a third depth level (more_options SpinWidget) layered as a popup over the menu. Fine numeric control is reasonable as ADVANCED, but it is currently a peer affordance (a star) on many rows rather than a clearly-buried override, adding visual noise to every panel.
  - *Evidence:* more_options/more_options_param on page_margin (koptoptions.lua:132), auto_straighten (146), zoom rows (167,188,233,262), contrast (502), white_threshold (541), page_gap (369) — ~12 rows
  - *E-ink cost:* Minimal — a popup-over-menu is one transition. Flagged only for consistency, not as a primary offender.
  - *Fix:* Keep the SpinWidget as the ADVANCED override (good that depth-3 exists and is cheap on e-ink), but the buttonprogress + star should read as 'coarse default here, precise hidden behind the star' consistently. Acceptable as-is; lowest priority. Do not add more.

**Kindle gap:** On Kindle/Apple Books a scanned or fixed-layout PDF opens fitted to the screen, with a labeled, discoverable Aa/layout button and at most a handful of choices (fit width, fit page, brightness/contrast). Reflow ('Enhanced/Reflow view') is a single named, top-level toggle — the one thing you reach for on a bad scan — not the last row of a 'text size' panel. Crucially, those few preferences are GLOBAL/account-level: set contrast or font scale once and every book inherits it; you do not re-tune per document. KOReader inverts all three: the entry point and tabs are unlabeled icon/gesture guesses; the most important fix (Reflow) is mis-filed under Text Size and split across 4 tabs; and every preference defaults to per-document so the reader re-sets the same knobs on every book. The plumbing is far more powerful than Kindle's, but the median reader who just wants this PDF to be readable is handed a 35-knob, 7-tab combinatorial console with no labels and no memory across books — the opposite of invisible.

**Defaults verdict:** SURFACE (first panel, frequent personal control): Reflow on/off; a two-choice Fit (page vs content/crop-margins); Contrast. SETTING (one deep, set-once, but GLOBAL by default): white threshold, font scale for reflow, line spacing, alignment. ADVANCED (good default visible, override buried): manual/semi-auto crop bbox, auto-straighten angle, zoom factor/rows/columns/overlap, 8-way Direction, dewatermark, background cleanup, render quality, dithering, forced OCR, writing direction, max columns. DELETE / keep-hidden (correct answer exists or broken): defect_size and detect_indent (already show=false — finish the job and remove from the table); collapse the dewatermark/white_threshold coupling so it is not a greyed knob-about-a-knob. Rotation: demote from tab #1 to ADVANCED-ish placement; it is real but not the median first action.

## Gestures & input model (tap zones, swipes, holds, multiswipe, physical/volume keys, Dispatcher actions)

**Top fix:** Replace the 7 code-owner action sections (dispatcher.lua:1067-1075) with a single searchable action picker fronted by a short pinned 'Common actions' bucket. This is the highest-impact fix because EVERY binding flow in the surface funnels through this exact picker — taps, swipes, multiswipes, and (once keys get parity) physical keys all call Dispatcher:addSubMenu. Fixing the one wrong-guess IA here simultaneously kills Cardinal Sin #2 across every gesture type and removes the deepest, most refresh-expensive guess on e-ink. It turns 'guess which of 7 opaque modules owns Toggle Bookmark, refresh in, refresh out, guess again' into 'type book, tap Toggle bookmark' — converting the surface's worst long-scroll/wrong-guess path into the predictable few-taps that e-ink rewards.

**What works:**
- Zero-config baseline genuinely works for the core read loop. DTAP_ZONE_FORWARD w=3/4 (defaults.lua:64) means a new user taps almost anywhere to advance, narrow left strip to go back; swipe-to-turn and tap-top-to-open-menu work with no config. A reader who never opens the gesture manager can read, page, menu and look up a word. This is the Kindle-grade invisible default the rest of the surface fails to live up to.
- Per-gesture editor always shows the factory default inline as a radio ('%1 (default)', main.lua:309-325) plus a 'Pass through' option. Resetting one gesture is one tap, and the user always sees what they're deviating from. This is the correct way to expose an override.
- Defaults are split on the RIGHT axis: gesture_fm vs gesture_reader (defaults.lua:5/72), and reader-only gestures gated by ges_mode (main.lua:385-389). This is the body-vs-context separation the rest of KOReader gets wrong; here it's a reference pattern.
- Gesture overview (main.lua:590-667) is a genuinely good e-ink citizen: a single read-only KeyValuePage of every bound gesture, grouped by shape, right-aligned values, no editing. One page, one refresh, answers 'what's mapped' without entering the editor. This is exactly the e-ink-friendly shape the editor itself should aspire to.
- Multitouch-only gesture shapes (two-finger tap/swipe, pinch/spread, rotate) are condition-gated by Device:hasMultitouch() (main.lua:915-932), so non-multitouch e-ink devices don't see dead menu entries. Correct capability gating.

**Problems:**

- **[CRITICAL · wrong-guess-IA]** Binding ONE action forces a wrong-guess through 7 opaque code-owner sections. To map 'Toggle bookmark' you must guess it lives under 'Reader' not 'General' or 'Device'; 'Toggle Wi-Fi' is under 'Device'; 'Increase font' is under 'Reflowable documents'. These section names (General/Device/Screen and lights/File browser/Reader/Reflowable/Fixed-layout) are KOReader's internal module taxonomy, not anything a reader thinks in. ~203 actions are scattered across them with no search and no 'most common' shortcut.
  - *Evidence:* dispatcher.lua:1067-1075 section_list rendered identically for every gesture; ~203 actions in settingsList (dispatcher.lua:56-114)
  - *Fix:* These are VERBS the user runs, so flatten them. Replace the 7 code-owner sections with a flat searchable action picker (a text filter at top, the way menu search already exists elsewhere) plus a short pinned 'Common' bucket (Bookmark, ToC, Bookmarks list, Font +/-, Brightness, Dictionary, Wi-Fi) that covers ~90% of real bindings. The full 203 stay reachable below the search box for the rare case. First tap must land on something predictable, not a guess between 'Reader' and 'Reflowable documents'.

- **[HIGH · long-scroll-list]** Deepest path to bind one action is ~6 taps through nested TouchMenu pages: gear -> Taps and gestures -> Gesture manager (page 1 OR 2 of 11+) -> gesture shape -> screen position -> per-gesture submenu -> action category -> action. On e-ink that's 6 full-page refreshes one way, 6 back, every one a chance to guess wrong. The Gesture manager top level itself spills to a second page (max_per_page=11, main.lua:872).
  - *Evidence:* main.lua:868-932 (11+ shape categories, max_per_page=11 forces page 2); genMenu nesting main.lua:306-382
  - *Fix:* Depth is cheap on e-ink ONLY if each tap is predictable; here it isn't, and the count is too high. Collapse: the per-gesture submenu's pre-action rows (Default, Pass through, Anchor QuickMenu, Always active) should not sit between the user and picking an action. Lead the per-gesture screen with the action picker; demote Anchor/Always-active to a 'More' row. And fold the 11 shape categories so the top level fits one page (e.g. Taps / Swipes / Two-finger, with multiswipes inside Swipes).

- **[HIGH · long-scroll-list]** The multiswipe DIRECTION list is a 35-entry scroll of arrow glyphs (➡⬅⬆ etc.) with zero ranking. Picking which multiswipe to bind means scrolling past 35 near-identical arrow sequences, several of them 4-segment paths almost no human can reliably perform. This is the textbook cardinal-sin-1 long unranked list, and arrow glyphs ghost badly on e-ink.
  - *Evidence:* genMultiswipeMenu multiswipe_list, main.lua:411-447 (35 entries)
  - *Fix:* Rank and truncate. Surface only the ~8 single-corner/cardinal multiswipes (the ones with sane defaults already: west_east, north_east=ToC, north_west=bookmarks) on the first page; bury the 3- and 4-segment combinations behind 'More multiswipes (advanced)'. Better: demote the whole pick-from-list flow in favor of the recorder ('perform the gesture you want') so the user never scrolls a glyph catalog at all.

- **[HIGH · inconsistency]** Input config is fragmented across 5 unrelated menu homes organized by which module built each piece, not by user goal: Gesture manager (plugin), Page turns (page_turns.lua), Physical buttons (physical_buttons.lua), Activate menu (menu_activate.lua), Gesture intervals (main.lua:669-866). A reader who wants to change 'what a tap does' must know that tap-to-page-turn lives in Page turns but tap-a-corner lives in Gesture manager. Same verb, two homes. The hosting section taps_and_gestures (reader_menu_order.lua:161-175) is itself a junk drawer mixing config, the 'Gesture overview' verb, and unrelated body settings (menu_activate, scrolling, long_press).
  - *Evidence:* reader_menu_order.lua:161-175; page_turns.lua; physical_buttons.lua; menu_activate.lua; main.lua:669-866
  - *Fix:* One home: 'Controls' grouped by INPUT TYPE the user touches, not by module. Taps (page-turn zones + corner actions together), Swipes (page-turn swipes + edge/multiswipe together), Physical keys, Two-finger. The built-in page-turn tap zones (page_turns.lua) and the corner-tap bindings (gesture manager) are the SAME gesture family and must merge. Move 'Gesture overview' out — it's a verb, it belongs in Tools, not nested under config.

- **[MEDIUM · knob-about-knob]** Knob-about-a-knob toggles are surfaced at the top of binding flows instead of buried. 'Always active' and 'Anchor QuickMenu' (main.lua:345-380) sit in EVERY per-gesture submenu; the Execute / Execute-one-by-one / Show-as-QuickMenu tri-state (dispatcher.lua:1120-1178) plus 'Keep QuickMenu open' appear for every multi-action binding; 'Turn on multiswipes' master toggle is item #1 of the Gesture manager (main.lua:873); 'Swipes always active' (page_turns.lua:107-119). Every one of these only modifies how another binding behaves. They inflate the surface a median reader never wanted.
  - *Evidence:* main.lua:345-380; dispatcher.lua:1120-1178; page_turns.lua:107-119; main.lua:873-881
  - *Fix:* Pick silent defaults and bury the exceptions. 'Execute' (run all actions) is the universal default — make it implicit and only show the QuickMenu/one-by-one choice on a 'More options' row that appears once a gesture has >1 action. 'Always active' and 'Anchor QuickMenu' belong on the same buried 'More' row, not inline on every gesture. 'Turn on multiswipes' should not be a top-level menu row competing with actual bindings — the first-multiswipe ConfirmBox (main.lua:1352) already handles enablement; keep the toggle in Advanced only.

- **[MEDIUM · discoverability]** Physical/volume keys are second-class with no parity. Page-turn keys are hard-coded in readerpaging.lua:61-85; the only key UI (physical_buttons.lua) just inverts/swaps page-turn buttons and disables key-repeat. There is no 'bind this hardware key to this dispatcher action' path the way there is for every tap. Android volume-key remap is exiled to a SEPARATE menu item (android_volume_keys) in the navigation section (reader_menu_order.lua:125), nowhere near the gesture manager. On an e-ink device with physical page buttons, hardware keys are a primary input — they deserve the same Dispatcher binding surface as taps.
  - *Evidence:* physical_buttons.lua:1-79 (invert/swap/repeat only); readerpaging.lua:61-85 hard-coded key_events; android_volume_keys at reader_menu_order.lua:125
  - *Fix:* Give physical keys the SAME Dispatcher action picker as taps. Under the unified 'Controls' home, a 'Physical keys' section should list each available key and let the user bind any action, reusing the exact action picker from the tap flow. Fold the Android volume-key remap in here too — it's the same job. Invert/swap become defaults presets within that, not the whole feature.

- **[MEDIUM · discoverability]** Default reader bindings are nearly all nil/Pass-through with no in-context discovery. Corners, edges, two-finger taps ship unbound (defaults.lua:77-98). The two bindings that DO exist (tap top-left = page flipping, tap top-right = toggle bookmark) have no on-screen hint; a reader who taps top-right and suddenly bookmarks a page has no idea why, and a reader who wants a bookmark gesture can't discover one exists. The only proactive discovery anywhere is the first-multiswipe ConfirmBox (main.lua:1352), which fires only AFTER an accidental multiswipe.
  - *Evidence:* defaults.lua:72-137 (most slots nil); main.lua:1352-1367 (only proactive hint, post-hoc); tap_top_right_corner default toggle_bookmark defaults.lua:74
  - *Fix:* Two fixes. (1) The default tap top-right=bookmark is surprising and undiscoverable — either drop it or, better, make it visible via a brief on-action toast the first time it fires ('Bookmarked — tap top-right to toggle'). (2) Since Gesture overview already renders the perfect read-only 'what's bound' page, surface it: a one-time 'See what gestures do' prompt on first book open, and promote it out of the config junk drawer into Tools so a curious reader can find it.

**Kindle gap:** Kindle and Apple Books expose essentially ZERO of this. Kindle's entire input model is: tap right two-thirds to advance, tap left third to go back, tap top for the toolbar, long-press a word for the dictionary/translation, swipe to turn. There is no gesture manager, no 203-action catalog, no multiswipe glyph list, no 7 code-owner sections, no per-gesture Anchor/Always-active toggles. The reader never thinks about input — it's invisible. KOReader nails the baseline (the 3/4 forward tap zone is literally Kindle's model) but then bolts a power-user IDE on top and files BOTH layers under the same 'Taps and gestures' junk drawer organized by which module wrote the code. The gap isn't that KOReader is more configurable — that's fine and even welcome for the tinkerer. The gap is that the configurable layer is built BY-CODE-MODULE (guess which of 7 sections, 6 taps deep, scroll 35 glyphs) instead of BY-GOAL, so even the reader who occasionally wants to bind one thing (say, a corner to open the ToC) is dropped into a wrong-guess maze. Apple's bar: the median user's one real customization should be 2-3 predictable taps with a searchable action list, and the 200-action firehose should be demoted to Advanced, not be the only path.

**Defaults verdict:** SURFACE (top level, per-input-type): the built-in page-turn tap zones and corner-tap bindings, merged into one 'Controls' home grouped by Taps / Swipes / Physical keys / Two-finger — these are body-level input prefs a reader sets once and wants to persist globally. SETTING (one deep, set-once): gesture intervals/timings (main.lua:669-866), invert-reading-order, swap page-turn buttons — set once, persist globally, no need to be top-level. ADVANCED (real but rare, default visible, override buried): the full 203-action catalog beyond the Common bucket, custom multiswipe recorder, Anchor QuickMenu, Always active, Execute-one-by-one. DELETE / hard-code as silent default: 'Execute' tri-state radio (running all actions is the only sane default — make it implicit, dispatcher.lua:1120), 'Turn on multiswipes' as a top-level menu row (the first-use ConfirmBox already gates this), and the per-gesture inline 'Always active'/'Anchor QuickMenu' rows (move off the primary path). 'Swipes always active' (page_turns.lua:107) is a knob-about-a-knob with no universal-default failure — bury or delete.

## Library / file manager / book browsing (FileManager + History + Collections/Favorites + CoverBrowser display modes)

**Top fix:** Make the default home a unified, recency-ranked Library, not a filesystem folder. Concretely: flip the default 'Start with' off the raw file browser onto a most-recent-first book view (extend History or a flat library list), and merge History + Favorites + Collections into ONE 'Library' destination with internal Recent / Shelves / All-files tabs and shared status/author/series filters. This single change fixes the critical wrong-default, kills the by-module IA fragmentation, removes the most expensive e-ink cost (wrong-folder back-out on every launch), and is the prerequisite that lets the inconsistent display modes and buried metadata filters collapse into one consistent surface. The folder browser stays one tap away for the tinkerer; it just stops being the thing every reader is forced to land on.

**What works:**
- PAGINATED, not free-scroll. Swipe west/east turns whole pages and items_per_page is a fixed grid (filemanager.lua:474-482). This is the single most e-ink-correct decision in the whole app: it avoids the ghosting/partial-refresh hell of a momentum scroll list. Kindle's library scrolls; KOReader's pages. For e-ink, KOReader is actually MORE correct here.
- Context actions are tap-into-dialog, not inline. Long-press opens one ButtonDialog (filemanager.lua:179-344) rather than revealing inline controls that would force a per-row repaint. Depth-over-density is exactly right for e-ink.
- The mosaic cols x rows knob is correctly COUPLED via a single DoubleSpinWidget per orientation (main.lua:205-245) instead of two independent spinners. This is the coupled-default pattern done right and should be the template for the rest of the surface.
- 'Start with' (filemanagermenu.lua:986-1018) is the right KIND of knob: users genuinely differ (some want last-file, some want a shelf), no universal default, set-once. It correctly lives as a SETTING, not surfaced. Good knob discipline here.
- Back-key behavior being configurable (exit / parent / prompt, filemanager.lua:450-472) is defensible as ADVANCED given the filesystem model, though it is a symptom of the deeper problem below.

**Problems:**

- **[CRITICAL · wrong-default]** The home screen is a raw filesystem folder, not a library. showFiles opens at realpath(lastdir or home_dir or default) (filemanager.lua:1319). A reader whose books are scattered across nested folders has NO single 'all my books, most-recent-first' view by default. Kindle and Apple Books open to a cover shelf sorted by recency; KOReader opens to whatever directory you last poked at. The user's actual goal on launch is 'continue the book I'm reading' or 'pick from my recent books', and neither is the default screen.
  - *Evidence:* filemanager.lua:1319 (root = lastdir/home/default); start_with defaults to 'filemanager' at filemanagermenu.lua:999
  - *E-ink cost:* Every launch that lands on the wrong folder costs a wrong-guess back-out: one full refresh in, one out, then re-navigation per folder level. The most common action (resume/recent) currently costs the most refreshes.
  - *Fix:* Change the default 'Start with' to a recency-ranked library view (History is the closest existing surface, or a flat most-recent-first list). Make the median reader's goal the default; demote raw folder browsing to a tab/door for the tinkerer who organizes by directory. The folder browser should be reachable in one tap, not BE the home.

- **[HIGH · wrong-guess-IA]** One user goal ('find a book') is split across THREE sibling destinations built by three modules: History, Favorites, Collections, each registering its own top-level main-menu entry, plus Bookmark browser beside them. There is no unified 'Library' verb. The code ownership leaks directly into the IA.
  - *Evidence:* filemanager_menu_order.lua:172-180 (history / favorites / collections / bookmark_browser as 4 separate main-menu items); filemanagercollection.lua:39-58 registers them separately
  - *E-ink cost:* The reader must guess which of 3-4 doors holds the book. Guess wrong = open (refresh), scan, back out (refresh), try the next door. Unpredictable categorization is the exact pattern the e-ink model penalizes hardest.
  - *Fix:* Collapse into ONE 'Library' destination with internal tabs/filters: Recent / Shelves / All files. Group by the user's goal (find a book), not by which plugin painted the list. Series, status, and author become FILTERS inside that one home, not separate menu hunts.

- **[HIGH · inconsistency]** On first run the three sibling surfaces are deliberately given DIFFERENT display modes: file browser = detailed list, history = mosaic, collections = mosaic (main.lua:91-93). The same books look different depending on which door you entered. Then a 'Use this mode everywhere' toggle (main.lua:142-153) exists ONLY to paper over a divergence the code itself manufactured.
  - *Evidence:* plugins/coverbrowser.koplugin/main.lua:91-93 (diverging defaults); main.lua:142-153 ('Use this mode everywhere' knob-about-a-knob)
  - *E-ink cost:* Cognitive cost mostly, but also: a user who tunes the file browser to their liking then finds History looks wrong, must hunt the triplicated display-mode menus (3 surfaces x 6 modes) to resync, each pick a menu refresh.
  - *Fix:* Pick ONE good universal default display mode and apply it to all three surfaces. DELETE the divergence at the source; that makes 'Use this mode everywhere' unnecessary (delete the knob-about-a-knob too). If a power user wants per-surface looks, that becomes the buried ADVANCED override, not the default state plus a unify-band-aid.

- **[HIGH · long-scroll-list]** Sort by is a single flat 14-option radio list, including THREE near-identical 'percent' variants (unopened first / unopened last / unopened-finished-last). The right sort is almost never on the first painted row, and the three percent variants are an unpredictable-category trap.
  - *Evidence:* booklist.lua:18 (14 collates); filemanagermenu.lua:958-984 (getSortingMenuTable, max_per_page=9 so it spills to a 2nd page)
  - *E-ink cost:* max_per_page=9 means the sort menu itself spills to a second page that must be turned (refresh) to even SEE half the options, to change a setting that is set-once-in-a-while.
  - *Fix:* Surface the 3-4 sorts a reader actually uses (last read, name, date added) on page one; bucket the rest under 'More'. Collapse the three 'percent' variants into ONE 'progress' sort with the unopened-placement as a buried sub-choice (ADVANCED). Rank the list; do not paginate raw alphabetical-by-internal-order.

- **[MEDIUM · discoverability]** Metadata filtering (status, author, series, language, keywords) exists but ONLY inside Collections and History via long-press/left-button dialogs, NOT in the main file browser, which the user is forced to launch into. Series is only ever a sort/filter key, never a browsable shelf, unlike Kindle's series grouping.
  - *Evidence:* filemanagercollection.lua:533-547 (filter by status/author/series/language/keywords); filemanagerhistory.lua:301-337 (status + collection filters); filechooser.lua:93 (file browser has only a status filter)
  - *E-ink cost:* A reader who knows author/series filtering exists in History will guess it exists in the file browser, find nothing, and have to navigate to a different surface (refresh) to use it.
  - *Fix:* If the home becomes a unified Library (top fix), these filters become first-class chips on that one surface for every entry point. Promote Series to a browsable grouping. Make the powerful filtering consistent across all doors instead of hidden behind inconsistent long-press menus on two of three.

- **[MEDIUM · wrong-guess-IA]** The long-press file dialog leads with three full rows of filesystem operations (Paste, Select, Rename / Delete, Cut, Copy) BEFORE any reading-relevant action (status, collections, book info, cover, description). The median reader long-presses to mark-as-read or add-to-shelf, not to run mv/cp/rm.
  - *Evidence:* filemanager.lua:195-253 (Paste/Select/Rename then Delete/Cut/Copy occupy rows 1-2 before the separator at :252; reading actions come after)
  - *E-ink cost:* Lower (single dialog, no extra refresh), but it forces eye-scan past 6 destructive/irrelevant buttons to reach the common action, and puts Delete one slip away from a tap on a small e-ink target.
  - *Fix:* Reorder: lead with the reader's verbs (Open, mark status, add to collection, book info). Demote file-management ops (Cut/Copy/Paste/Rename/Delete) below a separator or into a 'File operations' sub-row. These are file-MANAGER instincts, not reader instincts; the median user is a reader.

- **[MEDIUM · other]** The File browser Settings submenu interleaves global body-ish prefs (items per page, item font size, bold styling) with per-presentation niche prefs AND cache-management chores, 3-4 levels deep under one 'Settings' leaf organized by which code produced it.
  - *Evidence:* filemanagermenu.lua:149-465 (Settings tree: Classic mode settings + Mosaic/list settings + History settings + Home folder settings + cache submenu all nested together)
  - *E-ink cost:* Each level is a page refresh; a 4-deep leaf like Settings > Mosaic settings > Progress > 'show pages read instead of %' is 4 refreshes to flip one rare toggle, buried beside cache chores the reader will never touch.
  - *Fix:* Separate VERBS from SETTINGS: cache management is a tool/chore (a verb you run), not a presentation setting; move it out of the display-settings junk drawer. Group remaining knobs by user goal (how the list looks vs. how it sorts vs. where home is), not by Classic-vs-Mosaic code module.

**Kindle gap:** Kindle/Apple Books open to a LIBRARY: a recency-ranked shelf of cover art that abstracts away the filesystem entirely, with Series auto-grouped, and one consistent look everywhere. The user never sees a folder, never picks a sort to find their current book (it is just first), and 'Recent / Series / Collections' are filters on one home, not separate menu destinations. KOReader instead opens to a raw directory (filemanager.lua:1319), fragments the same goal across History + Favorites + Collections + Bookmark browser (menu_order.lua:172-180), ships three surfaces with three different default looks (main.lua:91-93), and hides series/author filtering inside two of three doors (filemanagercollection.lua:533-547). The gap is not features (KOReader has MORE filtering power) -- it is that the power is fragmented by module and the wrong thing is the default. A normal reader who just wants to resume their book lands on a filesystem and has to think.

**Defaults verdict:** SURFACE (one tap, frequent, personal): a unified recency-ranked Library home; the 3-4 real sorts (last read / name / date added); display mode as ONE global choice. SETTING (one deep, set-once): 'Start with', home-folder location, items-per-page, mosaic cols x rows. ADVANCED (real but rare, default visible / override buried): per-surface display mode overrides, the exotic 'percent - unopened last/finished-last' sort variants, back-key behavior, hidden/unsupported file toggles. DELETE (hard-code / fold away): the 'Use this mode everywhere' knob-about-a-knob (delete by giving all three surfaces one default), the diverging per-surface first-run defaults (main.lua:91-93), and collapse the 3 near-identical percent sorts into one 'progress' sort with a buried sub-choice.

## Dictionary / translation / Wikipedia lookup flow

**Top fix:** Make the lookup card Kindle-grade by default: (1) put Translate into the default DictQuickLookup layout alongside Wikipedia and Dictionary so all three primary verbs are present with zero customization (readerdictionary.lua:114-117), and (2) replace both long language radio lists (translate-to 249 items, Wikipedia free-text codes) with ONE ranked, recents-and-document-language-pinned language picker so the answer is on the first painted screen. These two changes attack the surface's two worst e-ink sins at once — a missing primary default and the long unranked scroll-list — and deliver the 'just read, the lookup card already has what I need' experience the brief is asking for.

**What works:**
- Single-word HOLD goes straight to a definition with zero intermediate menu (readerhighlight.lua:1568-1573). This is the one genuinely Kindle-grade moment in the surface: one gesture, one page paint, answer on screen. Exactly right.
- Per-book vs global dictionary priority is cleanly separated: preferred_dictionaries is a per-document override layered on top of the global dicts_order, and the per-book dialog inserts preferred dicts even when globally disabled (readerdictionary.lua:228-246). The body/book distinction is actually modeled correctly here, unlike most of KOReader.
- Language plugins inject deinflected CJK candidates transparently and CJK fuzzy search is auto-suppressed (readerdictionary.lua:1349-1373) so a Japanese reader does not drown in hundreds of junk substring matches. This is invisible-by-default done well.
- 'No results' is not a dead end: it auto-offers fuzzy search or a preset (readerdictionary.lua:1563-1638), turning a failure into a recovery path. Good empathy for the messy-source reality.
- The prev/next-dict arrows (◁◁ ▷▷) let you page across results from different dictionaries in priority order without leaving the popup, so the most-trusted dict is the first paint. The mechanism is sound; the problem (below) is purely that the order is unranked, not the paging model.

**Problems:**

- **[CRITICAL · wrong-default]** Translate is in the popup button pool but EXCLUDED from the default 2-row layout. A reader whose whole stated goal is cross-language lookup must discover and enter 'Customize buttons', sort/toggle a SortWidget, and rebuild their button rows just to get a Translate button that should have been there on day one. The default layout is [prev_dict, highlight, next_dict] / [wikipedia, search, close] (readerdictionary.lua:114-117); translate lives unused at dictquicklookup.lua pool entry 856.
  - *Evidence:* readerdictionary.lua:114-117 (default_layout, no 'translate'); dictquicklookup button pool has translate available but unplaced
  - *E-ink cost:* The fix path is a multi-screen customization journey (open settings, find Customize buttons, drag-sort, preview, back out) = a dozen full-screen e-ink repaints, each with ghosting, to recover a feature the brief calls core. Worse, most readers never discover it exists, so the cross-language reader silently never gets Translate.
  - *Fix:* SURFACE: put Translate in the default layout next to Wikipedia. The default row should be [prev_dict, highlight, next_dict] / [wikipedia, translate, close], with search demoted into the overflow/long-list. Keyword: wrong-default — the median user of THIS surface is a cross-language reader, so Translate is not an advanced add-on, it is a primary verb.

- **[CRITICAL · long-scroll-list]** Two long lexically-sorted radio scroll-lists with no recents/pinned/most-likely-first. 'Translate to' is 249 languages (translator.lua:27, genLanguagesItems:430) and the download catalog is 238 language buckets (readerdictionary.lua:958). A reader who always translates to English scrolls past Abkhaz, Acehnese, Acholi, Afar, Afrikaans... every single time.
  - *Evidence:* translator.lua:27 (249 SUPPORTED_LANGUAGES, alphabetical from ab/ace/ach/aa/af); readerdictionary.lua:958 download bucket list; genLanguagesItems builds a flat radio list
  - *E-ink cost:* This is cardinal sin #1 incarnate on e-ink: a 249-item radio list means many full-screen flashes of paging, each with ghosting, and the answer is never on the first painted screen unless your target language starts with 'A'. Every language change pays this tax.
  - *Fix:* RANK + pin: pull the 3-5 most-likely languages to the top as a pinned block — UI language, document language, and last-N used target languages — above a separator, then the full alphabetical list below for the rare case. First paint should contain the answer for ~95% of taps. This converts an expensive scroll into one predictable tap, which the e-ink cost model says is a pure win.

- **[HIGH · wrong-guess-IA]** Settings for ONE user goal ('make lookups work across my languages') are scattered across FOUR owners: Dictionary settings, Wikipedia settings, Translation settings (three sibling panels at reader_menu_order.lua:221-224) plus the single-word-lookup default which lives in Highlight settings (readerhighlight.lua:1572). Organized by which plugin wrote the code, not by what the user is trying to do.
  - *Evidence:* reader_menu_order.lua:221-227 (three sibling settings panels); readerhighlight.lua:1568-1573 (single-word default in a 4th place)
  - *E-ink cost:* To configure 'how lookup behaves for me' the reader must guess which of four islands holds the knob. Guessing wrong and backing out is an expensive e-ink round trip (a refresh each way), and this surface forces that guess repeatedly because related knobs (e.g. 'what does hold do' vs 'what dicts' vs 'what target language') are in different homes.
  - *Fix:* Consolidate into one 'Lookup' settings group keyed to the goal, with Dictionaries / Translation / Wikipedia / Behavior as predictable sub-taps. SETTING, not four SURFACEs. The single-word-hold default belongs here too, not in Highlight settings. Group by the user's goal, not by module ownership.

- **[HIGH · over-knobbed]** Translation settings is a chain of four mutually-gating toggles: 'Translate from book language', 'Auto-detect source', explicit 'Translate from: X', and 'Translate to: X', where three of them enabled_func/checked_func gate each other in non-obvious ways (translator.lua:378-431). The reader has to hold a truth table in their head to know which control is even active.
  - *Evidence:* translator.lua:378-397 (auto-detect's enabled_func and checked_func both re-derive the doc-lang condition); 415-421 ('Translate from' gated on NOT auto-detect AND NOT doc-lang)
  - *E-ink cost:* Three of these four are knobs-about-knobs — they only exist to modify how source-language detection behaves. On e-ink the reader toggles one, the others grey out or change meaning, forcing a re-read and often a back-out-and-retry refresh cycle to understand the new state.
  - *Fix:* DELETE the toggle soup. Source language has a correct universal default: auto-detect, silently overridden by document language when present. Collapse 'Translate from book language' + 'Auto-detect' + explicit 'Translate from' into ONE 'Translate from: [Auto]' picker whose default is Auto and which only shows an explicit language when the reader deliberately overrides. Keep 'Translate to' as the single SURFACE knob (it genuinely differs per user and passes the 3-question test).

- **[HIGH · discoverability]** Wikipedia language is entered as raw space-separated ISO codes typed into a keyboard dialog ('en fr zh'), regex-validated, with a help string telling you to go read a Wikipedia article to find the codes (readerwikipedia.lua:141-194). Meanwhile Translate uses a picker for the same conceptual thing. Same concept, two opposite interaction models.
  - *Evidence:* readerwikipedia.lua:148-173 (gmatch over %S+, regex ^[%a-]+$, description points the user to en.wikipedia.org/wiki/List_of_Wikipedias)
  - *E-ink cost:* Typing on an e-ink soft keyboard is painful (per-keystroke latency and refresh). Forcing free-text ISO codes means the reader must already KNOW that Chinese is 'zh' not 'cn', type it slowly, and risk a validation rejection that bounces them back to retype. A picker would be a few cheap taps.
  - *Fix:* Replace the free-text dialog with the SAME ranked language picker used for Translate (multi-select, with recents/document-language pinned on top). One consistent picker for 'which languages' everywhere. Keep the raw-code text entry as a buried ADVANCED escape hatch for the rare power user, not the front door. Fixes both the discoverability sin and the inconsistency with Translate.

- **[MEDIUM · knob-about-knob]** Fuzzy-search has a knob-about-a-knob: a tap toggles fuzzy for this book, and a HOLD opens a MultiConfirmBox to set the GLOBAL default, displaying a ★ next to whichever option is the current default (readerdictionary.lua:1888-1921). A two-level meta-control for a single boolean that most readers should never see.
  - *Evidence:* readerdictionary.lua:1888-1921 (toggleFuzzyDefault MultiConfirmBox with '★' marking the current default and Enable/Disable choices)
  - *E-ink cost:* The hidden hold-gesture is undiscoverable (no affordance on e-ink that hold does something different), and the MultiConfirmBox is an extra modal paint. The reader who accidentally long-holds gets a confusing star-decorated dialog about defaults for a setting they didn't know was per-book.
  - *Fix:* DELETE the meta-control. Fuzzy-on is the correct universal default (it's what makes épuisantes→épuisant work, which is exactly the messy-source case the brief cares about). Make it a silent global default. The per-book disable for performance is a real-but-rare ADVANCED override — bury it as a plain toggle, no hold-gesture, no ★, no MultiConfirmBox.

- **[MEDIUM · wrong-guess-IA]** Three siloed histories for the same concept: 'Dictionary lookup history', 'Wikipedia history', and the vocab builder are three separate stores with three separate enable/clean toggles (readerdictionary.lua:259, readerwikipedia.lua:83, vocabbuilder main.lua:2093). 'Words I looked up' is one mental model fragmented by which module recorded it.
  - *Evidence:* readerdictionary.lua:259 (dict lookup history); readerwikipedia.lua:83 (wiki history); vocabbuilder fed by onWordLookedUp at 2093-2094
  - *E-ink cost:* A reader hunting for 'that word I looked up earlier' must guess which of three lists holds it and pay a back-out refresh for each wrong guess. The categorization (by recording module) is invisible to the user, which is exactly the unpredictable-home cost.
  - *Fix:* Unify into one 'Lookups' history keyed by word, tagging each entry with how it was resolved (dict / wiki / translated) and whether it's saved to vocab. One store, one menu entry, filterable. The three enable/clean toggles collapse into one. Group by the user's concept ('words I looked up'), not by which plugin caught the event.

- **[MEDIUM · wrong-default]** Freshly downloaded dictionaries sort by explicit-order-then-lexical (readerdictionary.lua:204-216), and the download catalog itself is a 677-entry hand-ordered flat array whose FIRST entry is 'CIA World Factbook 2014' (an almanac, not a dictionary) at dictionaries.lua:5-12. So the first thing an English reader sees in the catalog, and a newly-installed alphabetically-named dict, can both outrank a genuinely better dictionary until manually reordered.
  - *Evidence:* dictionaries.lua:5-12 (CIA World Factbook is catalog entry #1, 2577 almanac entries); readerdictionary.lua:204-216 (sortAvailableIfos: explicit order, else strcoll lexical — no quality/relevance ranking)
  - *E-ink cost:* Both surfaces are unranked scroll-lists (cardinal sin #1). The catalog reader scrolls a flat 238-bucket / 677-entry list led by an almanac; the post-install reader gets results led by whichever dict sorts first alphabetically, then must enter the drag-sort SortWidget (many repaints) to fix priority.
  - *Fix:* RANK the catalog by language match (UI + document language first) and entries/quality within language; demote the Factbook out of slot #1. On install, default a new dictionary's priority by its match to the reader's languages, not lexically. The drag-sort SortWidget stays as ADVANCED for the rare reorder, but it must not be the only way to get a sane order.

**Kindle gap:** On Kindle/Apple Books, tap-and-hold a word and you instantly get a definition card with Dictionary / Wikipedia / Translate as three peer tabs on that same card — no setup, no customization, all three present by default, and the target/dictionary language is inferred from your content and device with a one-tap change if needed. KOReader nails the first gesture (hold to definition) but then diverges sharply: Translate isn't even in the default card and must be hand-installed via a button-customization journey; the three verbs are split across the popup AND three separate settings islands AND a fourth (Highlight settings); and choosing your languages means either scrolling a 249-item alphabetical radio list or typing raw ISO codes on a soft keyboard. Kindle's bar is 'the right three verbs, ranked languages, zero configuration'. KOReader's reality is 'one verb by default, four settings owners, two long scroll-lists, and a free-text code box' — power present, invisibility absent. The gap is not capability (KOReader does more), it's that the median reader pays setup and scroll costs Kindle never charges.

**Defaults verdict:** SURFACE (top-level, per-lookup): the three verbs on the card (Dictionary, Wikipedia, Translate) and 'Translate to: [lang]' — users genuinely differ, no universal default, changed often. SETTING (one deep, set-once): one consolidated 'Lookup' settings group containing Dictionaries / Translation / Wikipedia / Behavior, plus the single-word-hold default moved here from Highlight settings. ADVANCED (real but rare, good default visible, override buried): per-book dictionary priority via SortWidget, per-book fuzzy-off for performance, raw ISO-code Wikipedia language entry, full button-layout customization with per-row spinners. DELETE (hard-code the correct answer): the fuzzy knob-about-a-knob MultiConfirmBox (fuzzy-on is the right global default); the 'Translate from book language' + 'Auto-detect source' + explicit 'Translate from' toggle trio (collapse to one 'Translate from: [Auto]' picker defaulting to Auto/doc-language); and the three separate history stores+toggles (collapse to one unified Lookups history). CIA World Factbook must lose catalog slot #1 and the catalog/post-install order must be language-ranked, not lexical.

## In-book navigation (TOC, bookmarks, book map, page browser, skim, go-to, location stack)

**Top fix:** Consolidate the navigation CONFIG out of the navi tab and into ONE 'How navigation works/looks' Settings page, and in the same move co-locate each surface's settings with that surface (bookmark settings out from under the TOC menu; skim position next to Skim). This single change kills the worst sin on this surface - settings for one feature living in 4+ unpredictable homes, with bookmark settings literally buried inside the Table-of-Contents menu - and lets the navi tab become a pure list of navigation VERBS, which is what a reader who just wants to jump actually needs on the first painted screen.

**What works:**
- Jumping itself is shallow and predictable: every destination (TOC entry, bookmark, skim button, go-to) is at most 2 taps from the menu and immediately performs the jump (readertoc.lua:984-991, readerbookmark.lua:781-784). This is the right e-ink depth model - one clean page transition per level.
- Automatic location stack on every jump (addCurrentLocationToStack called by TOC/bookmark/goto/skim before jumping, readertoc.lua:985, readerbookmark.lua:781) with browser-style Go back/Go forward (readerlink.lua:472-501). This is a genuinely Kindle-grade 'undo my jump' affordance and arguably better than Kindle's single back-arrow.
- First painted screen usually holds the answer: TOC auto-expands and scrolls to the current chapter (readertoc.lua:1021-1037) and bookmarks auto-position on the current page (readerbookmark.lua:1084-1090). This directly defeats the cardinal sin of an unranked scroll list - the relevant row is already on screen.
- Both TOC and bookmark lists have full text search (readertoc.lua:1048, readerbookmark.lua:1525), converting a long scroll into a query - exactly the right move for the e-ink cost model where scrolling is the expensive operation.
- Go-to dialog input hint pre-shows current page, range, and percentage (readergoto.lua:36-43), so the user never has to guess the valid range - good defaulting.

**Problems:**

- **[HIGH · wrong-guess-IA]** Bookmark settings are nested INSIDE the TOC settings menu. navi tab -> navi_settings (a menu whose first 6 entries are all TOC display knobs: toc_ticks_level_ignore, toc_items_per_page, toc_items_font_size, etc.) -> bookmarks_settings is the very last entry (reader_menu_order.lua:32-47). A reader who wants to change how their bookmark list looks has no reason to expect it to live under what is visibly the Table-of-Contents settings menu.
  - *Evidence:* reader_menu_order.lua:32-47 (bookmarks_settings is leaf #14 inside navi_settings, after 6 toc_* entries); readerbookmark.lua:104 registers it as menu_items.bookmarks_settings
  - *Fix:* Move bookmark display settings out of the TOC settings submenu. Settings = things you configure, grouped by user goal not by code module. Either co-locate them with the Bookmarks list (a gear inside the bookmark list, like Book map and Page browser already do their own settings) or put all navigation-appearance knobs in one 'How navigation looks' SETTING page. Stop borrowing the TOC's settings home.

- **[HIGH · inconsistency]** Settings for the same conceptual feature live in 4+ different homes with no single 'how navigation looks/behaves' place. TOC display in navi_settings; Bookmark display nested deeper inside that; Book map controls ONLY inside the book map widget's own hamburger (bookmapwidget.lua:1324); Page browser controls only inside its hamburger (pagebrowserwidget.lua:121-135); Skim dialog position all the way over in Settings>Navigation (reader_menu_order.lua:130). Five homes for one surface's configuration.
  - *Evidence:* reader_menu_order.lua:32-47 (TOC+bookmark settings), bookmapwidget.lua:1324 (book map settings in-widget only), pagebrowserwidget.lua:121-135 (page browser settings in-widget only), reader_menu_order.lua:130 (skim_dialog_position in Settings>Navigation)
  - *Fix:* Group by user goal. The user goal is 'configure how I move through a book', so there should be ONE Settings page for that. The skim_dialog_position knob in particular is orphaned - it belongs next to Skim, not in a generic Navigation settings list far away. Most of these are set-once SETTING-bucket knobs; consolidate them and demote the appearance fiddle (font size, dots, separators) to ADVANCED.

- **[HIGH · wrong-guess-IA]** Three different annotation types - page bookmark (dogear), highlight, and note - are merged into one 'Bookmarks' list distinguished only by a glyph prefix (getBookmarkType, readerbookmark.lua:608-616). To separate notes from bookmarks the user must open a hamburger ButtonDialog and apply a type filter. Kindle cleanly splits 'Notes & Bookmarks' and a reader's mental model is 'my notes' vs 'my dog-ears', not one undifferentiated annotation stream.
  - *Evidence:* readerbookmark.lua:608-616 (getBookmarkType collapses 3 types), filter applied only via hamburger onLeftButtonTap:809-1068
  - *Fix:* Make the type split a predictable first-tap, not a buried filter. Either present Bookmarks as Kindle does (segmented Notes / Highlights / Bookmarks at the top of the list, default to all but one tap to narrow) or surface the type filter as a persistent header control. The current default forces a wrong-guess hamburger dive to answer 'where are my notes'.

- **[MEDIUM · over-knobbed]** The 'navi' tab mixes verbs (run-it: TOC, Bookmarks, Book map, Page browser, Go to, Skim, Go back/forward), a settings submenu (navi_settings), and per-document state toggles (hide_nonlinear_flows, bookmark_browsing_mode) in one ~13-entry list broken into 5 rule-separated groups (reader_menu_order.lua:13-31). Tools-are-verbs and Settings-are-things-you-configure are jammed into the same column.
  - *Evidence:* reader_menu_order.lua:13-31 - leaf entries include toggle_bookmark and bookmark_browsing_mode (per-doc state) and navi_settings (config) interleaved with the actual navigation verbs
  - *Fix:* Purify the tab to verbs/destinations only. Pull navi_settings out to the global Settings area (it is config, not a navigation action). Demote bookmark_browsing_mode and hide_nonlinear_flows - these are per-document state, not things you launch; bookmark_browsing_mode in particular fails the 3-question test (rarely toggled, niche) and belongs in ADVANCED, not the first navigation screen a reader sees.

- **[MEDIUM · knob-about-knob]** Classic knob-about-a-knob smells. 'Bind chapter navigation to ticks' and 'Chapter titles from ticks only' (readertoc.lua:1311-1341) exist only to modify how the toc_ticks_level_ignore knob behaves. 'Also show default highlight color' (readerbookmark.lua:229-242) is enabled_func-gated on and only modifies 'Show highlight colors'. These are toggles whose entire job is to change another toggle.
  - *Evidence:* readertoc.lua:1311-1341 (two tick-binding toggles gated on toc_ticks_ignored_levels being non-empty); readerbookmark.lua:229-242 ('Also show default highlight color' gated on bookmarks_items_show_color)
  - *Fix:* Per knob discipline the common case should be a silent default and the exception a buried override. 'Also show default highlight color' should be deleted as a visible toggle - pick the universal-default behavior and hard-code it. The two tick-binding toggles are real but rare: collapse them into ADVANCED behind the tick-ignore control, not as peer menu rows.

- **[MEDIUM · inconsistency]** Book map and Page browser are entirely ABSENT on non-touch / non-DPad devices - the module early-returns before registering its menu items (readerthumbnail.lua:24-30). So two of the seven navigation surfaces silently do not exist for some users, with no explanation or graceful degradation.
  - *Evidence:* readerthumbnail.lua:24-30 (early return skips menu:registerToMainMenu when not touch and not useDPadAsActionKeys)
  - *Fix:* Either provide a key-driven fallback (Book map is fundamentally a jump-to-position grid; it can be navigable with chapter +/- keys) or, if truly impossible, this is acceptable as a hard device constraint - but the inconsistency should not leak into the menu without the user understanding why their device is missing surfaces other docs show.

- **[LOW · discoverability]** Heavy redundancy with poor discoverability: 'go to first/last page' exists as a Skim chapter-button hold-callback (skimtowidget.lua), as onGoToBeginning/onGoToEnd (readergoto.lua:200-216), AND implicitly via go-to dialog. Chapter prev/next exists as Skim buttons, in TOC, and as dedicated GotoNextChapter events. The same jump has 3+ entry points and none is the obvious canonical one.
  - *Evidence:* readergoto.lua:200-216 (onGoToBeginning/onGoToEnd) vs skim hold-callbacks vs goto dialog; chapter nav duplicated across skim/TOC/events per inventory (readerrolling.lua:704, readerpaging.lua:1191)
  - *Fix:* Not the top priority, but the multiple homes dilute muscle memory. Pick one canonical surface per jump-type and let the others be gesture/key shortcuts rather than separately-discoverable menu paths. Beginning/End especially belong as obvious buttons in the single Go-to hub, matching Kindle's 'Beginning' button.

**Kindle gap:** Kindle/Apple Books collapse this entire surface into ONE GoTo panel - Page/Location, Beginning, TOC, plus a separate clean 'Notes & Bookmarks' view (and X-Ray). The reader's mental model is 'jump somewhere' = one place, 'my marks' = one place, split by tabs. KOReader instead exposes ~7 sibling navigation surfaces on the navi tab with their settings scattered across 5 homes, and merges 3 annotation types into one filtered list. Where KOReader genuinely BEATS Kindle: the automatic location stack with Back/Forward (Kindle only has a single back-arrow), and full-text search inside both TOC and bookmarks. Where it loses: there is no single hub - cross-launching between Skim/Go-to/Book-map/Page-browser is ad-hoc (skim center button -> goto, goto -> skim button, book map tap -> page browser) rather than a coherent panel, so the reader must learn which of 7 doors leads where instead of opening one door. And the Notes-vs-Bookmarks split that Kindle gives for free costs a hamburger filter dive here.

**Defaults verdict:** SURFACE: TOC, Bookmarks list, Go-to, Skim, location-stack Back/Forward - these are the verbs a reader reaches for and they earn the navi tab. SETTING (one deep, set-once, consolidated into ONE 'navigation' config page): TOC entries-per-page, bookmark sort order, skim_dialog_position. ADVANCED (real but rare, default visible/override buried): toc_ticks_level_ignore and its two tick-binding toggles, hide_nonlinear_flows, bookmark_browsing_mode, book map alt-theme/grid-vs-flat, all the appearance fiddles (dots, separators, font size, max-lines). DELETE (no real per-user difference / correct answer exists): 'Also show default highlight color' (readerbookmark.lua:229) - hard-code it; the standalone bookmark_search menu entry (search already lives in the bookmark list hamburger - redundant home).

## Highlights & annotation (text selection, colors, styles, notes, export)

**Top fix:** Collapse the four homes into ONE goal-organized 'Highlights' surface and DELETE the 'Highlight prompt' knob in favor of a silent default (highlight applies the current look, no post-highlight interrogation). This single move fixes the framework's stated root cause (split-by-module IA), removes the worst knob-about-a-knob, and makes the most common action — mark text and keep reading — a single predictable tap with no follow-up dialog, which is the Kindle bar.

**What works:**
- Color and style pickers are ButtonSelector grids (small fixed enums, tap-to-pick), not scroll lists. The whole surface genuinely avoids cardinal sin #1: every appearance/behavior choice is a few predictable taps, not a ghosting scroll. (buttonselector.lua, highlight_colors lines 29-39, highlight_style 350-355)
- The median goal is the default: single-word long-press jumps straight to the dictionary with no popup, while multi-word shows the action menu (onHoldRelease lines 2054-2089). This is exactly right for the language-switching reader persona and is Kindle-grade — touch a word, get its meaning.
- Night-mode auto-inverts highlight colors so they stay legible (getHighlightColor lines 59-70). A silent, correct, invisible default — the ideal.
- Book-vs-global is modeled deliberately and correctly: tap a color/style row = this book, HOLD = save as global default, with a star marking the current global (lines 416-419, 444-459). The couple/override mechanism is the right pattern.
- Boundary correction exists at all (4 arrow nudge buttons, lines 1408-1450) — necessary because e-ink selection is imprecise; the intent is sound even if the execution is cryptic.

**Problems:**

- **[HIGH · wrong-guess-IA]** One feature, FOUR menu homes split by code ownership, not user goal. Highlight APPEARANCE (style, color, opacities, line height, note marker) lives in Typeset > Highlights (lines 397-739). Highlight BEHAVIOR (what long-press does, dialog position, prompt) lives in Settings > Long-press on text (lines 742-874). EXPORT is a separate plugin's top-level menu. Per-highlight edit is a fourth popup. A reader who wants to change 'what my highlight looks like AND what happens when I press' must hunt across two unrelated top-level menus.
  - *Evidence:* readerhighlight.lua:397-739 (Typeset) vs 742-874 (Settings) vs plugins/exporter.koplugin/main.lua:284-429
  - *Fix:* Group by the user's goal. Create one 'Highlights' home with two predictable sections: 'Look' (style/color/marker) and 'When I long-press' (action/prompt/position). Fold Export into it as a verb. Kill the split-by-module organization — the framework's stated root cause is exactly this.

- **[HIGH · wrong-default]** Export silently no-ops for every new user. isReady() returns false until a target is manually toggled on (no target enabled by default), so pressing 'Export highlights' does nothing and the menu item is just disabled with no explanation of why. Meanwhile a hidden auto-export to a .annotations.lua sidecar fires on every save, invisibly. The user-facing path is dead-on-arrival; the working path is unconfigurable and unseen.
  - *Evidence:* plugins/exporter.koplugin/main.lua:143-150 (isReady false until a target enabled); readerannotation.lua:248-276 (silent auto-export)
  - *Fix:* Ship a sane default target enabled (Markdown to a Highlights folder is the universal answer). Export is a VERB that should just work on first press. A reader should never tap Export and get silence.

- **[HIGH · discoverability]** Two competing multi-page selection mechanisms. Implicit corner-scroll (drag finger into a screen corner) AND an explicit 'Select mode' that needs a persistent on-screen icon plus a three-line ConfirmBox paragraph to explain itself ('You are currently in SELECT mode...'). When a feature needs a paragraph of prose to babysit it, the model is wrong. High wrong-guess cost on e-ink: each mode entry/exit and explainer is a full refresh.
  - *Evidence:* readerhighlight.lua:965-982 (ConfirmBox explainer), 1763-1869 (corner-scroll), 2426-2503 (Select mode)
  - *Fix:* Pick ONE model. Keep the explicit Select button in the popup (predictable, discoverable), make 'navigate pages then long-press the end, press Highlight' the single path, and drop the implicit corner-scroll-into-corner gesture (or make it a buried ADVANCED toggle). One mechanism, no babysitting prose.

- **[MEDIUM · knob-about-knob]** 'Highlight prompt' (none/style/color/style+color, lines 379-384) is a textbook knob-about-a-knob: its only job is to decide which OTHER pickers pop up after every single highlight. The same smell repeats with 'Use highlight color for selection' (489-501, toggles whether the color knob applies) and 'Show reminder on book opening' (667, a knob about the write-into-pdf knob). These fail all three knob-discipline questions.
  - *Evidence:* readerhighlight.lua:379-384, 489-501, 667
  - *Fix:* DELETE the prompt knob. The correct universal default is: highlight applies the current style/color silently, with no post-highlight interrogation. The exception (I want to pick per-highlight) is already served by the per-highlight edit popup. Demote 'use color for selection' and 'show reminder' to ADVANCED/buried.

- **[MEDIUM · discoverability]** Boundary-nudge arrows are cryptic glyphs with a hidden modal granularity toggle. The four buttons read '◁▒▒ ▷☓▒ ▒☓◁ ▒▒▷' and tap=move-by-word while hold=secretly-flips-to-move-by-char-and-stays-flipped (move_by_char persists across taps, lines 1413-1448). No label tells the user which boundary moves which way, or that they're in char vs word mode. Discoverable only by accident.
  - *Evidence:* readerhighlight.lua:1351, 1408-1450 (move_by_char hidden state)
  - *Fix:* Replace glyph soup with labeled controls ('Start −/+', 'End −/+') and a visible granularity indicator. The hold-to-flip-and-stay behavior is a hidden mode — make the current granularity visible or drop char-mode to a single visible toggle.

- **[MEDIUM · over-knobbed]** Color is over-surfaced for a feature most readers use in exactly one color. FOUR separate color-picker entry points each instantiate the same 9-color ButtonSelector: book default in menu, per-highlight edit, new-highlight prompt, and export filter. Plus the appearance menu has FIVE conditionally-enabled rows (color disabled when style=invert, line-height only for lighten/invert, gray-opacity only for lighten) so the live menu state is unpredictable — a reader can't tell why a row is greyed out.
  - *Evidence:* readerhighlight.lua:444 (book), 1376-1382 (edit), 2383 (prompt), exporter filter 363; conditional enables at 440,465,491,532
  - *Fix:* Color earns SETTING status (set-once default), not four live surfaces. Keep one default-color picker in the Highlights 'Look' section and the per-highlight override; drop the post-highlight color prompt entirely. Hide rather than grey-out inapplicable rows so the menu's painted state is always truthful.

- **[MEDIUM · wrong-persistence-scope]** Highlight appearance is a BODY-ish setting (the reader's preferred look) but color/style default to per-book (view.highlight.saved_color), so a reader who picks 'underline, no color' must re-pick it per book or discover the invisible hold-to-globalize gesture. Nothing in the UI tells the user that hold = set default; the star is the only hint and it's unexplained.
  - *Evidence:* readerhighlight.lua:413 (saved_drawer per book) vs 417 (hold writes global); star at 395 with no legend
  - *Fix:* Persist highlight look GLOBALLY by default (it's about the reader, not this document), with per-book as the buried override — the inverse of today. At minimum, surface a one-line hint that hold sets the global default, since the whole couple/override mechanism is currently invisible.

**Kindle gap:** On Kindle/Apple Books you tap-drag to select, lift, and a single compact toolbar appears: Highlight (one tap, one default color), Note, Look Up, Translate, Share, Search. There is no 'highlight prompt' interrogation, no style menu, no separate Select mode, no corner-scroll gesture, no four-home settings split, and Export 'just works' (Notebook/email) with zero setup. KOReader's core selection-to-action popup is actually competitive — it's the same verbs in a 2-column grid — and single-word-to-dictionary is genuinely Kindle-grade. The gap is everything AROUND it: (1) settings for one feature scattered across four menus organized by code module; (2) Export that silently does nothing until configured; (3) a second, prose-babysat selection mode for multi-page that Kindle handles with one continuous drag; (4) a post-highlight 'which pickers should pop up' knob that Kindle simply doesn't have because it picked a default. KOReader optimized for the tinkerer who wants every knob; Kindle optimized for the reader who wants to read.

**Defaults verdict:** SURFACE (keep top-level, frequent): the selection-action popup verbs (Highlight/Dictionary/Translate/Note/Search) and the single default-color/style picker. SETTING (one deep, set-once): default highlight look (persisted GLOBALLY), dialog position, export target. ADVANCED (buried override): per-book color/style, per-char boundary nudging, write-into-PDF subtree, very-long-press interval, corner-scroll toggle. DELETE (hard-code the right answer): 'Highlight prompt' knob (default to silent-apply), 'Show reminder on book opening', the redundant 2nd/3rd/4th color pickers, and one of the two multi-page selection mechanisms.

## Status bar / footer (ReaderFooter)

**Top fix:** Flip the default from cycling-single-mode to a stable always-visible bar: set all_at_once=true (line 501) with a curated 2-3 item default (page X/Y + percentage + thin progress bar), make tap-on-bar non-destructive (skim/no-op, with skim_widget_on_hold=true at line 535) instead of cycling-to-off, and demote single-mode cycling to ADVANCED. This single change makes the footer answer 'where am I' on the first painted screen with zero setup and zero refresh-cost taps - matching the Kindle bar - and instantly neutralizes the worst e-ink penalty (the up-to-6-refresh cycling tap that can blank the readout). Everything else (the flat 22-item list, the Configure-items junk drawer, the duplicate Alt header) becomes a second-order cleanup once the default itself stops fighting the reader.

**What works:**
- Device-aware defaults and item culling are genuinely correct: battery defaults to Device:hasBattery() (line 508), battery_hide_threshold adapts to aux-battery devices (line 509), and at init unsupported MODE entries (wifi_status, frontlight, battery, frontlight_warmth) are stripped (lines 558-569) so unavailable items never appear in either the bar or the toggle list. This is the right instinct applied to the wrong layer.
- 'Arrange items' uses a dedicated drag-reorder SortWidget (lines 1500-1520) writing self.settings.order, rather than forcing manual numeric ranks. The reorder UX itself is well-built (dims disabled items, label-keyed). The tragedy is it exists to paper over the fact that there is no sane fixed order in the first place.
- Per-item enable/disable is unified through one getMinibarOption factory (lines 1103-1176), so all ~22 items share identical toggle/refresh/persist behavior. Consistency of mechanism is real here even though the inventory it drives is bloated.
- Presets (buildPreset/loadPreset, ~2021-2065) let a whole footer config be saved and bound to a gesture. A legitimate escape hatch for the rare user with two contexts (e.g. dense PDF vs novel), though it is a power-user feature compensating for the absence of a good default.
- The progress bar can derive its margins from the book's text margins (progress_margin, line 530) - a correct coupling instinct that ties bar geometry to an existing setting instead of a free-floating new one.

**Problems:**

- **[CRITICAL · wrong-default]** The DEFAULT is a 7-state toggle, not a status bar. Out of the box, page_progress, time, pages_left, battery, percentage, book_time_to_read, chapter_time_to_read all ship true (lines 504-512) but all_at_once ships false (line 501). So the bar shows exactly ONE item, and a single tap (TapFooter->onToggleFooterMode, lines 2485-2511) walks to the next enabled item in enum order, then eventually to 'off'. A Kindle user glances down expecting a stable position readout; here the readout silently changes meaning under their thumb and can vanish entirely. 'Where am I in this book' is the footer's ONE core job and the default actively fights it.
  - *Evidence:* readerfooter.lua:501 (all_at_once=false) + 504-512 (7 items true) + 2494-2504 (tap cycles enum order) + 2488-2489 (tap past last enabled item -> off)
  - *E-ink cost:* Each cycle tap is a full footer redraw/partial-refresh; reaching a desired readout can take up to 6 taps = 6 refreshes, and one tap too many blanks the bar requiring more taps to recover. The single most-repeated micro-interaction on the reading screen is the most refresh-expensive and least predictable.
  - *Fix:* WRONG-DEFAULT -> flip to all_at_once=true with a curated 2-3 item default (page X/Y + percentage + a thin progress bar). DELETE the cycling-tap-on-bar as the default behavior; a stable always-visible readout is the universal correct answer. Demote single-mode cycling to ADVANCED. The footer should never silently turn itself off from a stray tap.

- **[HIGH · long-scroll-list]** 'Status bar items' is a flat ~22-entry toggle list in raw MODE-enum order (lines 1449-1477). mem_usage (a developer memory-debug readout) sits between chapter_time_to_read and book_author; page_turning_inverted, dynamic_filler, additional_content are interleaved among core reading items. There is zero ranking by relevance - the item a reader actually wants (percentage, page) is buried mid-list next to debug telemetry.
  - *Evidence:* readerfooter.lua:1449-1477 (insertion order mirrors MODE enum at lines 37-57; mem_usage at 1467 between chapter_time_to_read and book_author)
  - *E-ink cost:* A 22-item list overflows one e-ink page, forcing a ghosting-prone scroll just to find/toggle a common item. The answer is never on the first painted screen. This is cardinal sin #1 in its purest form.
  - *Fix:* RANK + BUCKET. Group the list by goal: a short top group of reading items (page, percentage, time-left, chapter) always on the first painted screen; collapse author/title/chapter-name into a 'Book info' subgroup (one tap deeper = cheap); DELETE mem_usage from the user-facing list entirely (dev-only, gate behind a debug flag); demote page_turning_inverted/dynamic_filler/additional_content to ADVANCED. Convert a long scroll into a few predictable taps.

- **[HIGH · inconsistency]** TWO competing surfaces for the identical job, presented in the SAME menu. The crengine 'Alt status bar' (a top-of-page header) is injected at the very top of the Status bar submenu (line 1088) and exposes its OWN parallel toggles for Book title, Book author, Current time, Current page, Total pages, Progress percentage, battery, chapter marks (readercoptlistener.lua:373-460+). So inside one 'Status bar' menu the user sees two separate title toggles, two author toggles, two time toggles, two percentage toggles - one for the bottom footer, one for the top header - with no explanation of which wins or why both exist. It is also EPUB-only, so the menu silently restructures between a PDF and an EPUB.
  - *Evidence:* readerfooter.lua:1087-1089 (injects getAltStatusBarMenu at top of footer submenu) + readercoptlistener.lua:373-460 (duplicate title/author/clock/page/count/percent toggles)
  - *E-ink cost:* Doubles the decision surface and forces wrong-guess navigation between two near-identical toggle sets (sin #2 cost: a refresh each way when the user picks the wrong one). Menu shape changing per document type means muscle memory built on an EPUB breaks on a PDF.
  - *Fix:* Pick ONE surface as the product answer (the bottom footer) and DELETE the Alt status bar from the default menu, or at minimum stop injecting it inline among the footer's own toggles. If a top header must survive for EPUB density, make it a single SETTING ('Status bar position: bottom / top') that re-targets the SAME item set, not a second parallel inventory. One job, one set of toggles.

- **[HIGH · wrong-guess-IA]** 'Configure items' is a junk drawer organized by code module, not user goal (lines 1480-1744). It mixes global display chrome (font, symbols, separator, alignment, height, bottom margin), behavior toggles (all_at_once, auto-refresh, hide-inactive), and content-specific tweaks (progress_pct_format, pages_left_includes_current_page, battery_hide_threshold). Meanwhile the items those content tweaks modify live under the separate 'Status bar items' menu, and the bar's geometry lives under 'Progress bar'. Fully configuring the percentage item means touching 2-3 different submenus.
  - *Evidence:* readerfooter.lua:1480-1744 ('Configure items' holds all_at_once at 1522, percentage format / pages-left-current-page / battery threshold deeper) vs 1444-1477 (the items themselves) vs 1178-1442 (Progress bar geometry)
  - *E-ink cost:* The percentage tweak is not in percentage's obvious home, so the user guesses wrong, refreshes into the wrong submenu, backs out, refreshes again - sin #2's exact penalty, paid repeatedly. Settings split across 3 siblings means no single page answers 'set up this item'.
  - *Fix:* Reorganize by GOAL. Co-locate each item's content tweak WITH its toggle (percentage format lives where you enable percentage; pages-left-current-page lives where you enable pages-left). Move all_at_once out of 'Configure items' up to the top-level decision (it is THE display-philosophy choice, not a buried tweak). DELETE 'Configure items' as a category; its global chrome (font/align/height) becomes a single 'Appearance' subgroup.

- **[MEDIUM · wrong-default]** Long-press-to-skim - the genuinely useful 'jump to a page' gesture on the progress bar, the median reader's most likely intent when they touch the bar - is OFF by default (skim_widget_on_hold=false, line 535; gated at the long-press handler). The default long-press does nothing until the user discovers a buried toggle (lines ~1819-1827). Worse, this leaves the bar's only default interaction as the destructive cycling tap.
  - *Evidence:* readerfooter.lua:535 (skim_widget_on_hold=false default) + 2598-2614 (gate) + 1819-1827 (buried enabling toggle)
  - *E-ink cost:* Not a refresh cost but a discoverability dead-end: the most valuable gesture is invisible, so users never learn the bar can navigate, and instead fall back to slower paging (many refreshes) to move through a book.
  - *Fix:* WRONG-DEFAULT -> ship skim_widget_on_hold=true. Tap-on-bar should be a no-op or skim by default (not destructive cycling); long-press opens the go-to/skim dialog. This makes the bar's most useful capability discoverable on first reach, which is the Kindle/Apple Books expectation (tap progress area -> navigate).

- **[MEDIUM · knob-about-knob]** Knob-about-a-knob cluster in the Progress bar submenu. 'Show chapter markers', 'Chapter marker width', 'Show initial-position marker', 'Lock width at minimum', 'Minimum progress bar width' (lines ~1382-1440) are all toggles whose only job is to modify how the progress bar itself draws. Several are gated by enabled_func tied to all_at_once / progress_bar_position, so they silently grey out depending on unrelated knobs - the user cannot predict why a control is dead.
  - *Evidence:* readerfooter.lua:1382-1440 (marker/width sub-toggles) + enabled_func gating on position/all_at_once throughout the Progress bar submenu
  - *E-ink cost:* Greyed-out-by-another-knob controls force exploratory taps (each a refresh) to discover the hidden dependency, and the 12-control Progress bar submenu itself overflows a page = scroll. Compound sin #1 + unpredictability.
  - *Fix:* DELETE the marker-width and min-width micro-knobs (no universal need; pick a good fixed value - they fail the 3-question test: users do not genuinely differ on chapter-marker pixel width). Keep one 'Show chapter markers' toggle (ADVANCED). Collapse thick/thin + height + margins into a single 'Bar style' choice. The geometry of a progress bar has a correct default; stop surfacing pixel-level tuning.

**Kindle gap:** On Kindle / Apple Books the footer is a SILENT, STABLE default: a thin position readout (page or location + percentage, sometimes time-left) that is always visible, never changes meaning under your thumb, and never disappears by accident. Tapping the progress region NAVIGATES (scrubs/jumps); it never cycles or hides the readout. There is exactly ONE such surface and zero setup. KOReader inverts every part of this: the default is a 7-state cycling toggle that can blank itself (lines 501, 504-512, 2488-2504), the navigate gesture is OFF by default (line 535), there are TWO competing surfaces (footer + Alt header, line 1088), and ~60 knobs across 4 submenus organized by code module. A reader who just wants to read must first turn on all_at_once, prune the cycling list, find the skim toggle, and ignore a duplicate top-header menu - all before the bar behaves the way a Kindle's does out of the box.

**Defaults verdict:** SURFACE (top-level, the only things a reader should ever touch): the display-philosophy choice (recast as 'always show' default, single-mode demoted) and WHICH 2-3 reading items appear. SETTING (one deep, set-once): bar style/thickness, position (bottom vs top - which subsumes and replaces the Alt status bar), font/alignment. ADVANCED (real but rare, good default visible, override buried): single-mode cycling, chapter markers on/off, custom_text, item max-widths, presets. DELETE (no real difference or a correct answer exists): mem_usage from the user list (dev-only), chapter-marker pixel width, min-progress-bar-width %, lock-width-at-minimum, initial-position marker, the entire duplicate Alt status bar toggle set, the 'all_at_once=false' default itself. Body-vs-book: every footer setting here is a BODY/global setting (about the reader's eyes/hands and habits) and already persists globally via G_reader_settings - that part is correct; the failure is the content of those defaults, not their scope.

## Onboarding / first-run / quickstart / empty states

**Top fix:** Replace the forced full-manual first-run with a single non-scrolling welcome card (one painted e-ink screen, no page turns) that does three things in order of the median reader's real goal: (1) pick language immediately so nothing downstream is shown in the wrong language; (2) a primary [Open / import a book] action that lands the user on actual content or an import flow rather than raw external storage; (3) an opt-in [Read the guide] link for the reader who reaches for depth. Simultaneously add a real empty-state to menu.lua's #item_table==0 case (a centered 'Transfer a book here' panel naming the watched folder) so the post-onboarding landing is never a silent blank list. This converts the single worst long-scroll-list-at-the-worst-moment into a few predictable cheap taps, fixes the English-manual-for-non-English-readers trap, and gives the empty library a verb — directly serving 'I just installed this, show me what to do' instead of answering it with a wall of text.

**What works:**
- Lifecycle plumbing is genuinely careful and invisible to the user: the quickstart file is excluded from 'last file'/reading-position tracking (readerui.lua:571-575) and reaching its end routes to the File Browser via a nextTick instead of firing a 'mark book finished?' dialog (readerstatus.lua:42-48). This is the correct, thoughtful handling of an edge case.
- Re-entry is cheap and discoverable, which respects the e-ink cost model: the guide lives permanently at Menu -> Help -> Quickstart guide (common_info_menu_table.lua:30-37, reader_menu_order.lua:248) and is regenerated on demand, so it is not a one-shot the user can never recover. Tapping one level into Help to replay it is exactly the cheap-depth move the framework endorses.
- The show-once gate (quickstart.lua:390-393) means a returning user is dropped straight into their content, not re-walled by the manual on every launch. The default for repeat launches is correct: get out of the way.
- First-run never blocks with an account wall, signup, or telemetry consent. A reader can start reading without creating anything. That is more aligned with 'just read' than Kindle's mandatory Amazon sign-in.

**Problems:**

- **[CRITICAL · long-scroll-list]** The entire onboarding IS a long unranked scroll-list, presented at the single worst moment. A brand-new user's first painted screen is a logo plus a Table of Contents of 8 prose sections (quickstart.lua:57-89), and the actual answers ('how do I open a book', 'how do I change language', 'how do I look up a word') are buried paragraphs deep, each behind a page-turn refresh.
  - *Evidence:* quickstart.lua:51-384 assembles one multi-screen Markdown manual; reader.lua:258-261 forces start_with='last' with last_file=the guide so it opens as a multi-page book; readerstatus.lua:42-48 only exits after the user pages to the very end.
  - *E-ink cost:* Every page turn through a multi-screen manual is a full-screen e-ink refresh/flash. The user pays N refreshes to reach the one fact they wanted, and N more if they back out early. The framework's #1 thing to avoid is the answer not being on the first painted screen; here the first screen is a TOC of links, the worst case.
  - *Fix:* DELETE the wall-of-text-as-onboarding. Replace first-run with a single non-scrolling welcome card (one painted screen, no page turns) offering at most 3 predictable taps: [Open a book] (jumps to file manager / import), [Choose language], [Read the guide]. The full manual stays exactly where it is under Help -> Quickstart for the reader who reaches for it. Onboarding should be a SETUP (a few predictable taps), not a SURFACE-level document to scroll.

- **[CRITICAL · wrong-guess-IA]** Empty library state does not exist. After onboarding, FileManager opens on the device's raw external-storage home dir; if no books are sideloaded, menu.lua paints zero rows with no message, no 'add your first book' CTA, no sample, no import affordance.
  - *Evidence:* reader.lua:289-291 opens home_dir = Device.home_dir (android external storage); menu.lua:1226 and 1242-1245 handle #item_table==0 purely as a layout case (return page 1, empty page_items) with no empty-state text path anywhere.
  - *E-ink cost:* A new Android reader lands in Android/Download/DCIM noise or a blank list and must guess where books come from, then navigate folders (each navigation a refresh) with zero guidance. Wrong-guess navigation on e-ink is double-cost (refresh in, refresh out). Kindle ships the user's library already present; here the median user sees nothing and is given no verb to fix it.
  - *Fix:* Add a real empty-state to menu.lua's zero-rows case: a centered, non-scrolling panel with one primary action ('Transfer a book' / 'Import from Downloads') and a one-line 'put EPUB/PDF files here' hint showing the watched path. This converts a blank dead-end into one predictable tap. Treat 'where do books come from' as the median user's actual first goal, not an afterthought.

- **[HIGH · wrong-default]** No language picker on first run. A non-English reader's entire first experience is an English manual, and the instruction for HOW to change language is itself buried inside that English manual as a deep menu path they must read in English to escape English.
  - *Evidence:* quickstart.lua:19 language defaults to 'en'; the guide is generated in the already-saved language; the fix is prose at quickstart.lua:183-185 ('TOP MENU -> Settings -> Language'), a 3-level path the user must memorize and execute alone.
  - *E-ink cost:* The user who most needs help (wrong language) is handed the help in a language they may not read, then told to traverse a 3-tap menu path from memory. Each wrong tap exploring that path is a refresh. This is a circular trap that costs the most refreshes for the least-served user.
  - *Fix:* SURFACE language as the first thing in the welcome card (it passes the 3-question test for first-run: users genuinely differ, no universal default is right for a global app, and it is set-once-but-critical). Pick language BEFORE generating/showing any guide text. After first run it correctly demotes to a set-once SETTING.

- **[HIGH · discoverability]** Onboarding teaches by reciting deep menu paths as bold prose the user must memorize and then navigate alone, rather than letting them do anything. It is documentation authored as an experience.
  - *Evidence:* quickstart.lua:177 ('Menu -> Typesettings -> Selection on text'), :185 ('TOP MENU -> Settings -> Language'), :192-199 long bullet lists of gestures. Nothing is interactive; the guide only TELLS.
  - *E-ink cost:* The user reads a path on screen A, then must turn pages back to leave the guide (refreshes), then reproduce a 2-3 level path from memory (more refreshes, with wrong-guess penalties on each mis-tap). Prose-path memorization maximizes refresh count versus a tappable affordance.
  - *Fix:* Where onboarding must point at a setting, make it actionable: the welcome card's [Choose language] should OPEN the language picker directly, not describe its path. For the rest, accept that deep-but-discoverable menus are fine on e-ink (cheap taps) and stop trying to pre-teach them in prose; trust the menus and a good search.

- **[MEDIUM · inconsistency]** Content is branched 2-3x for keyboard-Kindle vs touch across every section, tripling the manual and confirming it is maintained as device documentation, not designed as a single experience.
  - *Evidence:* quickstart.lua:52-91 (TOC duplicated), :94+ ('User interface' rewritten per device class hasScreenKB/hasSymKey), branching repeated through ~:317.
  - *E-ink cost:* Indirect: the bloat is the symptom. A longer, branch-padded manual means more pages to wrong-guess through on first run, and a higher chance the rendered guide is stale/inconsistent for the user's actual device. More content = more refreshes to find the answer.
  - *Fix:* Once onboarding is a welcome card (verb), the manual shrinks to a reference under Help where length matters far less. Keep one prose guide; let it adapt at the sentence level rather than maintaining 2-3 parallel section copies. This is a code-ownership smell (authored as docs) leaking into UX.

- **[LOW · over-knobbed]** Show-once is hard-coded to a single 2021 version constant with no per-user 'replay the basics' onboarding concept; the only replay is the raw full manual.
  - *Evidence:* quickstart.lua:16 force_show_version=2021070000; isShown() at :390-393 compares saved quickstart_shown_version to that constant. Re-showing everyone requires a maintainer editing source.
  - *E-ink cost:* Low direct cost, but it means the only 'remind me how this works' path is re-entering the long scroll manual (the critical sin above), so the cheap re-entry leads back to the expensive surface.
  - *Fix:* Once the welcome card exists, the replay entry under Help should re-show the CARD (3 cheap taps), with the full manual as a further opt-in link. Keep the version gate as-is (it is a correct silent ADVANCED mechanism), just point replay at the lightweight surface.

**Kindle gap:** Kindle / Apple Books treat first-run as a guided SETUP that ends with the user looking at THEIR books: pick language, sign in, and the library is already populated with purchased/synced titles, with a visible 'how to add books' path and sample content if empty. KOReader inverts every piece of this: no language pick (defaults to English, quickstart.lua:19), no library (lands in raw external storage, reader.lua:289), no empty-state guidance (menu.lua:1226 paints zero rows silently), and the 'welcome' is a multi-screen prose MANUAL the user must page through on e-ink (quickstart.lua:51-384) instead of a few taps. Kindle's bar is 'you are now looking at a book you can read'; KOReader's first-run leaves a non-English reader staring at an English manual that tells them to go find the language setting themselves, then dumps them in a folder of Android download junk. The gap is the difference between onboarding-as-setup and onboarding-as-documentation.

**Defaults verdict:** Per the 3-question test applied to the first-run flow: LANGUAGE should be SURFACE on first run (users genuinely differ, no universal default for a global app, critical-once) then demote to a set-once SETTING. 'Open/import a book' should be SURFACE on first run and in the empty-state (it is the median user's literal first goal). The full prose manual should be ADVANCED/SETTING: it stays under Help -> Quickstart, available but never the forced first screen. The hard-coded show-once version gate (quickstart.lua:16) is a correct silent mechanism — keep it buried, do not surface it. The device-branched 2-3x content duplication should be DELETE-as-onboarding (collapse to a single reference doc). Net: the onboarding flow should expose exactly TWO first-run taps (language, open-a-book) plus an opt-in 'read the guide', and zero scrollable prose before the user has touched anything.

## Settings defaults & the Advanced/Developer tier

**Top fix:** Flip the persistence default for BODY settings from per-document to GLOBAL. Tag each option in creoptions.lua/koptoptions.lua as body (eyes/hands: font, size, margins, spacing, weight, brightness/warmth) or book (this document: render mode, embedded styles, crop), and make body settings write to the global copt_ layer on every change while book settings stay per-doc (readerconfig.lua:184,193; configurable.lua:40,45-56). Demote the existing per-option 'Set as default' long-press to its inverse — a 'Just for this book' override. This single change makes KOReader behave like Kindle for the thing every reader actually expects, eliminates the most common frustration (font/margins silently resetting per book), and removes the need for the whole one-at-a-time promotion ritual — with zero new scroll lists and zero extra e-ink refreshes.

**What works:**
- Coupled L/R margins done right: h_page_margins is ONE buttonprogress moving both sides together (creoptions.lua:134-177), with independent left/right control demoted into the more_options gear (more_options_param, lines 165-176). This is the exact couple-by-default / split-in-advanced shape the framework wants. It should be the template for every paired control on this surface.
- The precedence ladder itself is sound engineering: per-doc doc_settings > global copt_ override > hardcoded default_value (configurable.lua:40,45-56). The layering is correct; the problem is purely that the DEFAULT layer assignment for body settings is wrong and the ladder is invisible to the user, not that layering exists.
- Long-press 'Set as default' (configdialog.lua:1392-1426) is a genuinely discoverable-once, predictable promotion gesture with a clear confirm ('Set default %1 to %2?') that pretty-prints table values (e.g. left/right margins). As a per-option escape hatch it is well built; it is the absence of a bulk/global-by-default counterpart that fails, not this dialog.
- Developer options ARE correctly device-gated and correctly omitted from the reader menu (reader_menu_order.lua), and advanced_settings forces a restart because SetDefaults genuinely needs one — these are honest, not lazy, gates. The plumbing respects that these are dangerous.
- buttonprogress widgets render the whole value range on one painted row (no scroll) — the right e-ink primitive for a bounded knob like margin or font size. Where the bar uses buttonprogress instead of a list, it is e-ink-appropriate.

**Problems:**

- **[CRITICAL · wrong-persistence-scope]** The core wrong default: every BODY setting (font size, margins, line spacing, weight, hinting, kerning) persists PER-DOCUMENT, not globally. configurable.lua:40 does `self[key] = G_reader_settings:readSetting(copt_key) or options[j].default_value`, but loadSettings (45-56) then overlays the per-doc value, so each new book reverts to the hardcoded default unless the user has long-pressed 'Set as default' on that exact option. A Kindle user sets font size ONCE, ever. Here, opening book #2 silently throws away the font size you chose for book #1.
  - *Evidence:* configurable.lua:40,45-56; readerconfig.lua:184,193 (copt_/kopt_ prefix into per-doc .sdr); promotion is one-at-a-time via configdialog.lua:1418-1419 (G_reader_settings:saveSetting(prefix.._..name, ...))
  - *Fix:* Persist body settings GLOBALLY by default: font size, line spacing, font weight, hinting, kerning, L/R margins should write to G_reader_settings (the copt_ layer) on every change, NOT into per-doc .sdr. Keep BOOK settings (render mode, embedded-styles toggle, crop) per-document. Invert the default of the copt_ vs doc_settings layer per-option using a body/book classification flag in creoptions/koptoptions. Demote per-book override to a long-press ('Just for this book'), the mirror of today's gesture.

- **[HIGH · long-scroll-list]** advanced_settings is the textbook double cardinal sin: ~104 raw D-prefixed keys (DGLOBAL_CACHE_SIZE_MAXIMUM, DKOPTREADER_CONFIG_WHITE_THRESHOLD) in ONE flat alphabetical Menu, each editable as raw true/false/number/table. The answer is never on the first painted screen, and alphabetical order is not the user's mental order.
  - *Evidence:* filemanagersetdefaults.lua:85 (ffiUtil.orderedPairs(self.state) — alpha), :36-69 loads all of defaults.lua (104 keys) into self.state; defaults.lua = 104 constants
  - *Fix:* This is not a reader-facing surface and should not be reachable from a settings menu at all. Move it to a developer-only entry (behind the same gate as developer_options), and within it replace the flat alpha Menu with a SHORT categorized index (Cache, Network, Rendering, Dictionary…) so the first tap is a predictable category, never a scroll. For 95% of users: DELETE from the visible tree.

- **[HIGH · knob-about-knob]** T/B margins ship THREE top-level knobs to do what L/R does in one: t_page_margin and b_page_margin as two separate buttonprogress options PLUS a 'Sync T/B Margins' toggle whose only job is to change how the other two behave — a textbook knob-about-a-knob.
  - *Evidence:* creoptions.lua:178-193 (sync_t_b_page_margins toggle, default 0), :194-246 (t_page_margin), :248-298 (b_page_margin) — vs the single h_page_margins at :134-177
  - *Fix:* Collapse to ONE 'Top/Bottom Margins' coupled buttonprogress (the more_options_param at lines 226-245 already wires both via SetPageTopAndBottomMargin). Make coupled the silent default; demote independent top vs bottom to the more_options gear, exactly like L/R. DELETE the sync_t_b_page_margins knob entirely — coupling becomes implicit. Net: 3 surfaced knobs -> 1.

- **[MEDIUM · over-knobbed]** Universal-good-default render knobs are surfaced in the per-document config bar where they pass NONE of the three knob questions. font_hinting (default 2), font_kerning (default 3), block_rendering_mode (default 2), render_dpi (96) are not things the median reader differs on, has no good default for, or changes twice. They inflate the bar the reader actually touches every session.
  - *Evidence:* creoptions.lua:316-320 (block_rendering_mode toggle in pageview panel); inventory cites font_hinting/font_kerning/render_dpi defaults; koptoptions.lua ~35 options
  - *Fix:* Demote these to ADVANCED (a single 'Rendering' page reached one tap deeper), leaving only their good default active. The config bar should hold only body settings the reader genuinely tunes per-session (font, size, margins, spacing, brightness/warmth). Per the e-ink model, one extra tap to reach a rare knob is CHEAP; a fatter bar the reader swipes past every time is the recurring cost.

- **[MEDIUM · wrong-guess-IA]** Junk-drawer co-location: doc_setting_tweak, plugin_management, patch_management, advanced_settings, developer_options are dumped as siblings at the bottom of More tools, mixing a normal-user need (per-folder defaults) with raw-Lua and device-internal developer surfaces in one undifferentiated pile.
  - *Evidence:* filemanager_menu_order.lua:138-151 (more_tools list ends: doc_setting_tweak, terminal, separator, plugin_management, patch_management, advanced_settings, developer_options)
  - *Fix:* Split by AUDIENCE. Create a single 'Developer' page (one tap deep) that holds advanced_settings + developer_options + doc_setting_tweak's raw-Lua editor, gated/hidden by default. The USER GOAL behind doc_setting_tweak ('make all articles in this folder render the same') deserves a real non-code feature elsewhere (see below), not a raw Lua text file. plugin/patch management is its own concern, not a tools junk drawer.

- **[MEDIUM · discoverability]** The only mechanism for 'all articles in this folder render this way' requires hand-writing Lua keyed by absolute folder path. This is precisely the messy-articles use case in the north star, served by raw code.
  - *Evidence:* plugins/docsettingtweak.koplugin/main.lua:36-108 (raw Lua directory-defaults editor, per-folder override keyed by absolute path)
  - *Fix:* Replace with a one-tap 'Use these settings for this folder' action available from the file browser long-press on a folder, capturing the current body/render settings as that folder's defaults. The raw-Lua editor stays as the buried ADVANCED escape hatch. This converts a code-writing task into a single predictable tap — a direct e-ink win.

- **[LOW · wrong-guess-IA]** Infrastructure/storage knobs live at SETTING depth-2 in the user-facing Document submenu (metadata location, auto-save interval, metadata archive folder) with multi-paragraph help_text, while NO body settings live there — settings grouped by storage concern, not user goal.
  - *Evidence:* common_settings_menu_table.lua:573-763 (metadata location / auto-save / archive); filemanager_menu_order.lua:40-47 (Document submenu = all infrastructure)
  - *Fix:* Demote these three to ADVANCED (set-once, never-revisited). Reserve a clean home for body settings to persist globally. The 'Document' submenu as it stands is a storage-engineering view leaking into the reader's settings tree.

- **[LOW · other]** The precedence ladder is invisible: when a value comes from per-doc vs global vs hardcoded default, the user gets no signal. So 'why did my font reset?' is unanswerable from the UI, which is what makes the wrong-persistence default so painful.
  - *Evidence:* configurable.lua:30-56 (three-layer resolution with no UI surfacing which layer won)
  - *Fix:* On the long-press value sheet, show one line: 'This book' vs 'All books (default)' with the current effective source, so promotion/demotion is legible. Minor once body settings persist globally, but needed for the per-book exceptions.

**Kindle gap:** On Kindle / Apple Books, font size, typeface, margins, and line spacing are GLOBAL and set once — open any book and your reading preferences are already applied; you never see them 'reset'. There is no per-book font size, no 'set as default' gesture, no advanced raw-key editor, no restart-to-apply, no crash warning in a settings menu. KOReader inverts this: body settings default per-document (configurable.lua:40,45-56), so the median reader who picks a comfortable font size on book #1 finds book #2 back at the hardcoded default and has no idea why (the precedence ladder is invisible). The gap is not features — KOReader has vastly more — it is that the ONE thing every reader expects to be global (their eyes' preferences) is the one thing defaulted per-book, and the fix is buried behind a one-option-at-a-time long-press with no bulk apply. Kindle would never make a reader long-press 'Set as default' on font size, kerning, hinting, weight, and margins separately, per setting, to get what is the obvious universal behavior.

**Defaults verdict:** SURFACE (in the reader config bar): font size, L/R margins, T/B margins (coupled), line spacing, font weight — but these must persist GLOBALLY, not per-doc. SETTING: metadata-storage knobs collapse to one set-once page. ADVANCED (one tap deep, good default visible): font_hinting, font_kerning, block_rendering_mode, render_dpi, and the whole 104-key defaults editor moved behind a developer gate. DELETE: sync_t_b_page_margins (coupling is the silent default); the 'Set as default' per-option promotion as the PRIMARY persistence path (it becomes the rare per-book exception once body settings are global by default). The litmus: font_hinting fails all three knob questions (users don't differ, default 2 is universally fine, nobody changes it twice) → it must not sit in the bar the reader swipes through every session.

## Search (in-book full-text search, library file search, and Menu search)

**Top fix:** Make every search list relevance-ranked and predictably-placed: rank file-search by exact/prefix filename match (the named book on screen 1), rank menu-search by exact/shallow title match (the setting you typed is hit #1), default the in-book list to current-chapter-first, AND move the actual in-book and file searches to the TOP of the Search tab above the lookup tools. This single change attacks both cardinal sins at once - it puts the answer on the first painted screen (killing the e-ink scroll) and makes the first tap land where the reader expects (killing the wrong-guess back-out) - which is the entire difference between this surface and the Kindle bar.

**What works:**
- Full-text result rows carry real first-screen context: the matched word is bold (readersearch.lua:645-650, PTF_BOLD_START/END), with configurable surrounding context words plus a page/chapter mandatory reference (readersearch.lua:659-660). A reader who reaches a hit can recognize it without tapping in. This is the one place the surface respects the e-ink 'answer on the first painted screen' rule.
- Long-press on a result shows the full TOC breadcrumb (readersearch.lua:682-694) - the right depth model: cheap detail one gesture deeper, not cluttering the row.
- The post-hoc filter on the findall list (All results / current chapter / current page / original page, readersearch.lua:712-792) is exactly the correct e-ink move: it converts a long scroll into a few predictable taps. The intent is right (the discoverability of it is not - see below).
- Result caching via search_hash (filemanagerfilesearcher.lua:137-150; readersearch.lua:630) means re-opening 'Last results' is a cheap repaint instead of a full re-search - good for the back-out-and-retry loop that e-ink makes expensive.
- File search shows a 'Searching... (tap to cancel)' trap and runs in a subprocess (filemanagerfilesearcher.lua:142-148), so a slow scan over a big SD card doesn't freeze the device or strand the user.

**Problems:**

- **[CRITICAL · wrong-guess-IA]** The 'Search' tab is a junk drawer organized by code-ownership, not by the user's goal. In the Reader tab (reader_menu_order.lua:204-219) the literal in-book full-text search sits 8th, below dictionary lookup, dictionary history, vocab builder, wikipedia lookup, wikipedia history, translate page, and the Calibre catalog. A reader who taps 'Search' to find a phrase in the book they are reading has to visually skip seven lookup/translation tools first. The word 'search' on the tab does not predict that the actual text search is near the bottom.
  - *Evidence:* reader_menu_order.lua:204-219 (fulltext_search is 8th); filemanager_menu_order.lua:152-167 (file_search is 6th, below dictionary/wikipedia)
  - *E-ink cost:* Wrong-guess IA on e-ink costs a full refresh in and a full refresh back out every time the reader scans past the seven wrong items and has to reorient; the mis-ranked list also forces a scroll/paginate to reach the real target.
  - *Fix:* Group by VERB, not by owning module. The Search tab's job is 'find something': in-book full-text search and library file search go to the TOP, contextual to mode (Reader shows full-text first, FileManager shows file search first). Dictionary / Wikipedia / Translate are LOOKUP verbs - they belong in their own 'Lookup' grouping or attached to the selection popup where they are actually invoked, not padding the top of Search. This makes the first painted screen answer the question the tab name asked.

- **[CRITICAL · long-scroll-list]** No result list anywhere is ranked by relevance. Full-text hits are returned in document page order (readersearch.lua:659-663, item.mandatory = page, dimmed if ahead of current page); file-search results inherit the file-browser collate sort - name or date, not match quality (filemanagerfilesearcher.lua:154-163); menu-search results are in raw tree-walk order (touchmenu.lua:1001-1018). On e-ink the single worst sin is 'the answer is not on the first painted screen, so you must scroll', and all three lists guarantee exactly that whenever the best match is not coincidentally near the top of the book / alphabet / menu tree.
  - *Evidence:* readersearch.lua:659-663; filemanagerfilesearcher.lua:154-163 + filechooser.lua collate sort; touchmenu.lua:1001-1018
  - *E-ink cost:* Every unranked list is a guaranteed multi-page scroll, and each page turn in a result list is a full-screen e-ink flash; the reader pays N refreshes to find something a ranked list would have shown on refresh 1.
  - *Fix:* Rank, then paginate. File search: rank exact-filename and prefix matches above substring/metadata matches before falling back to collate - the book you named is almost always the one you want, put it on screen 1. Menu search: rank shallower / exact-title matches first (the setting literally named what you typed should be hit #1). Full-text: page order is defensible for in-book reading, but default the list to 'current chapter first' so the most likely target (near where you are reading) paints first instead of page 1 of a 400-page book. Ranking a list is the cheapest possible e-ink win: it removes scrolls entirely.

- **[HIGH · discoverability]** 'Menu search' - the feature that exists SOLELY because the settings menu is too deep to browse - is itself buried two levels deep in an unrelated tab (Help > Menu search; common_info_menu_table.lua:38-44, reader_menu_order.lua:247-250, filemanager_menu_order.lua:190). The code even documents the disease: touchmenu.lua:979 caps the crawler at depth 10 with the comment 'our menu max depth is currently 6'. The escape hatch from a 6-deep tree is hidden inside that same tree.
  - *Evidence:* touchmenu.lua:979 comment 'our menu max depth is currently 6'; common_info_menu_table.lua:38-44; reader_menu_order.lua:247-250
  - *E-ink cost:* A reader who is already lost in a deep menu must do additional refresh-heavy navigation (out to Help, into Menu search) to reach the tool meant to rescue them - the rescue path costs more refreshes than it saves.
  - *Fix:* Two moves. (1) Promote menu search to a persistent affordance on the menu title bar itself (a magnifier icon on every settings page) so it is reachable the moment you are lost, not after you find Help. (2) Treat its existence as the bug report it is: the real fix is flattening the 6-deep settings IA so menu search becomes a convenience rather than a survival tool. A Kindle reader never needs to 'search the settings menu' because the settings menu is shallow and goal-grouped.

- **[HIGH · wrong-guess-IA]** Search settings live in TWO sibling submenus, so 'where do I configure search?' has two wrong-guess answers. search_settings holds dictionary/wikipedia/translation settings, while fulltext_search_settings is a separate submenu (reader_menu_order.lua:221-227) - and confusingly fulltext_search_settings is ALSO listed inside search_settings at line 226. The mental model is incoherent: full-text settings are simultaneously a peer of and a child of the lookup settings.
  - *Evidence:* reader_menu_order.lua:221-227 (search_settings contains dictionary/wikipedia/translation settings AND fulltext_search_settings as a child); readersearch.lua:92 registers fulltext_search_settings as its own top-level menu item
  - *E-ink cost:* Two plausible homes means a ~50% chance of guessing wrong, and each wrong guess is a refresh in plus a refresh back out before retrying the other location.
  - *Fix:* One home for 'configure search'. Settings are things you configure, separate from the verbs you run. Collapse to a single Search settings page and demote it to SETTING depth (set-once). Do not register the same submenu in two places. If full-text settings must coexist with lookup settings, nest once, consistently - not as both sibling and child.

- **[MEDIUM · knob-about-knob]** The full-text settings submenu surfaces five layout knobs at the same depth, including a textbook knob-about-a-knob: 'Results per page' is disabled whenever 'Max lines per result' is set (readersearch.lua:165-167, enabled_func), and its displayed value silently becomes 'flexible' (line 162). Two coupled layout knobs are both promoted, one greying the other out, instead of one sensible default. 'Words in context' (1-50), 'Max lines per result' (1-10 or disabled), 'Results per page' (2-24), 'Zoom fixed-layout to full page', 'Show all results on text selection' - none pass the three-question test for a median reader who just wants to find a phrase.
  - *Evidence:* readersearch.lua:91-197; specifically enabled_func at 165-167 gating Results-per-page on Max-lines-per-result
  - *E-ink cost:* Five knobs at one depth is itself a scroll/scan on a small e-ink page; worse, the grey-out coupling forces the reader to discover-by-experiment that two knobs interact, which means extra refresh-heavy round trips to understand the model.
  - *Fix:* Apply knob discipline. Ship ONE good default result layout (a few context words, fixed sensible page count) and DELETE the layout knobs from the surface. The 'flexible height vs fixed per-page' choice is a knob-about-a-knob: pick flexible-height as the silent default and bury the override under Advanced. 'Words in context' and 'Zoom fixed-layout to full page' are real-but-rare -> ADVANCED. The primary search dialog and its settings page should carry zero of these for the median reader.

- **[MEDIUM · over-knobbed]** Regex is promoted to a top-level checkbutton on the primary full-text dialog (readersearch.lua:311-321) with a long-press help essay (readersearch.lua:52-70) and 8 SRELL error codes (readersearch.lua:72-82) - heavy power-user machinery in the median reader's path. Worse, it is silently present only for reflowable docs (added only when self.ui.rolling, readersearch.lua:322-324), so on a PDF the checkbutton vanishes with no explanation. The reader cannot predict whether the dialog will have two checkbuttons or one.
  - *Evidence:* readersearch.lua:311-324 (regex checkbutton added only under self.ui.rolling); help_text at 52-70; SRELL_ERROR_CODES at 72-82
  - *E-ink cost:* An inconsistent dialog (control present on EPUB, absent on PDF) defeats muscle memory; the reader re-reads the dialog each time instead of acting from memory, and every checkbutton on the primary path is one more thing to scan before the keyboard.
  - *Fix:* Regex is a power-user verb -> ADVANCED, not on the primary dialog. The median reader searching a phrase never wants a regex checkbox in front of them. Move it behind a 'more' affordance. If it cannot work on fixed-layout PDFs, that is fine - but then it should be consistently absent there by design and the dialog should otherwise look identical across doc types, not silently grow/shrink a control the reader can't predict.

- **[MEDIUM · inconsistency]** The in-book search has two completely different result UX modes - floating match-to-match button dialog (readersearch.lua:472-518) vs fullscreen scrollable list - selected by a buried toggle 'Show all results on text selection' (readersearch.lua:96-104) AND by which button you press ('All' vs the arrows, readersearch.lua:283-300). The same feature behaves in two unrelated ways with no surfaced mental model of which you'll get.
  - *Evidence:* readersearch.lua:96-104 (toggle), 283-300 (All vs arrow buttons), 472-518 (match-to-match dialog) vs 667-704 (fullscreen list)
  - *E-ink cost:* Two divergent result UIs mean the reader can't predict which refresh-heavy flow they're entering; landing in the unexpected mode forces a back-out (refresh) and retry (refresh).
  - *Fix:* Pick one default behavior and make it predictable from the button label alone. 'All' obviously means list; the arrows obviously mean next/previous. That is already a clear model - so DELETE the 'Show all results on text selection' toggle (it only exists to change how another action behaves: a knob-about-a-knob) and let the button the reader pressed decide, every time.

- **[MEDIUM · discoverability]** The findall list's powerful filter (All / current chapter / current page) is hidden behind an unlabeled 'appbar.menu' icon in the title bar (readersearch.lua:677-678). The single best e-ink affordance on this surface - the one that turns a long scroll into a few taps - is invisible to the reader who needs it most.
  - *Evidence:* readersearch.lua:677-678 (title_bar_left_icon = 'appbar.menu', onLeftButtonTap opens the filter dialog at 712-792)
  - *E-ink cost:* Because the filter is undiscoverable, the reader defaults into the full unranked whole-book list and pays the maximal scroll (the exact e-ink sin the filter was built to prevent).
  - *Fix:* Make the filter the DEFAULT framing, not a hidden override. Open the results list already scoped to 'current chapter' with an obvious labeled control to widen to 'whole book'. A reader almost always wants the hits near where they are reading first. Surfacing the right default removes the need to discover the icon at all.

- **[LOW · wrong-default]** File search forces an upfront scope decision on every single search via two buttons, 'Home folder' vs 'Current folder'/'Book folder' (filemanagerfilesearcher.lua:92-107), instead of defaulting to the obvious scope and offering the other as an override. The reader must make a decision before they have even seen whether the default scope would have found the book.
  - *Evidence:* filemanagerfilesearcher.lua:92-107 (Home folder / Current folder both as primary buttons, Include-subfolders as a separate checkbutton)
  - *E-ink cost:* Forcing a scope choice before results means the reader who guesses 'current folder' and finds nothing pays a full search + empty-result refresh, then must reopen and re-pick 'home' - a doubled refresh cycle the default would have avoided.
  - *Fix:* Default to the broadest useful scope (home folder + subfolders) as the single Enter action - that is what 'find my book' means for the median reader who doesn't track which folder they're in. Demote 'current folder only' to the override. The reader presses Enter and gets results; scope-narrowing is the rare exception, not a mandatory upfront fork.

**Kindle gap:** On a Kindle/Apple Books, 'Search' is one verb with one obvious home. You tap the magnifier, type, and get a single ranked, snippet-rich list where the most relevant hit is on the first screen - and the same magnifier searches the book OR your library depending on context, with no upfront scope fork and no checkbutton wall. There is no 'search the settings menu' feature because the settings are shallow and goal-grouped, so getting lost never happens. KOReader instead exposes THREE unrelated 'searches' sharing a junk-drawer tab, ranks none of them by relevance, makes the in-book search the 8th item below seven lookup tools, forces a scope decision and regex/case checkboxes in front of the median reader, splits search settings across two submenus, and ships a Menu-search escape hatch that is itself buried two levels deep - a built-in confession that the IA is unbrowseable. The gap is not capability (KOReader can do more); it is that every search here asks the reader to make decisions and to scroll, where Kindle answers the question on the first painted screen.

**Defaults verdict:** SURFACE: in-book full-text search and library file search, contextual to mode, promoted to the TOP of the Search tab; a persistent magnifier on every settings page for menu search. SETTING (one home, set-once): a single unified 'Search settings' page replacing the two split submenus. ADVANCED (good default visible, override buried): regex, case-sensitivity default, 'words in context', 'zoom fixed-layout to full page', file-search scope narrowing, current-chapter-vs-whole-book widening. DELETE (no real difference or a correct answer exists): 'Show all results on text selection' toggle (knob-about-a-knob - the button label already decides), 'Results per page' as a separately-surfaced knob coupled to 'Max lines per result' (pick flexible-height as the silent default), and the duplicate registration of fulltext_search_settings in two menu locations.

## Feedback patterns: dialogs, notifications, confirmations, toasts

**Top fix:** Introduce a severity-typed message API on a shared Dialog base: InfoMessage.error{} / .success{} / .info{} where severity is a SILENT correct default chosen by which constructor you call (hard-coded icon, and errors hard-code no-timeout + no any-key-dismiss), and route all error-severity messages into a retained, goal-named 'Messages & errors' history. This single change fixes the critical severity gap (errors finally look like errors), the high recoverability gap (a reader who missed the flash can find out what broke), and — because it forces creation of the shared base — pulls the inconsistent dismissal keys and the gratuitous ButtonDialog flashui into one place to fix. It converts the catch-all white box into Kindle-grade 'errors are distinct and recoverable, success gets out of the way' without adding a single user-facing knob.

**What works:**
- E-ink-aware refresh discipline is genuinely excellent: every widget paints with the light 'ui' refresh on show and setDirty's only its own movable.dimen, so popping a confirm/info does NOT full-flash the screen (confirmbox.lua:227-229, infomessage.lua:276-278, notification.lua:217-219). This is exactly the right instinct for e-ink and most of the family honors it.
- show_delay + invisible InfoMessage (infomessage.lua:225-228, 263-273): a 'Loading...' scheduled with a delay never paints if the job finishes first. This avoids a pointless flash for fast operations — a real, thoughtful e-ink optimization Kindle doesn't even need to think about but is correct here.
- flush_events_on_show / Input:inhibitInputUntil (confirmbox.lua:230-233, infomessage.lua:279-282) discards queued taps so a dialog appearing after slow processing isn't instantly dismissed by a stale tap. This is a precise defense against the e-ink reality that a tap queued during a refresh fires late. Correct and non-obvious.
- Notification as a non-blocking 2s toast that self-dismisses and lets the next input propagate without consuming it (notification.lua:63, 243-264) is the right model for transient status — it never blocks reading. The least-intrusive widget behaves the most correctly.
- Confirmations correctly treat tap-away and Back as Cancel and fire cancel_callback (confirmbox.lua:242-247) — the safe default for a destructive-action gate, matching Kindle/Apple convention that dismissing a confirm means 'no'.
- dismissable=false exists for callback-required dialogs so a critical choice can't be tapped away by accident — a needed escape hatch.

**Problems:**

- **[CRITICAL · inconsistency]** No severity model: InfoMessage is the single widget for 'metadata saved', 'conversion failed', and 'Loading...'. Verified across the tree: of 387 InfoMessage:new call sites, only 20 pass notice-warning. So ~95% of failures render visually identical to successes — same icon, same white box, same dismiss behavior. A reader who hits a corrupt EPUB or a failed OPDS download gets a popup that looks exactly like 'bookmark added'. There is no Error()/Success() API forcing the distinction.
  - *Evidence:* infomessage.lua:65 (icon='notice-info' default); grep: 387 InfoMessage:new sites vs 20 'notice-warning' total across frontend+plugins
  - *Fix:* DELETE the free-form icon-string approach as the severity mechanism. Add three thin constructors — InfoMessage.error{}, InfoMessage.success{}, InfoMessage.info{} — that hard-code icon, and (for errors) hard-code timeout=nil so an error never auto-vanishes while success/info can. Mechanically migrate the ~20 warning sites and audit failure paths. Severity becomes a SILENT correct default chosen by which function you call, not a knob 387 authors must remember. Errors get a distinct affordance, matching the Kindle bar.

- **[HIGH · discoverability]** Errors are ephemeral and unrecoverable: an InfoMessage error on a messy PDF/EPUB import can be set with a timeout (auto-vanishing) and, even without one, dismisses on ANY key (infomessage.lua:90). On e-ink a reader who looks away for two seconds, or whose queued page-turn tap fires, loses the only record that something failed. There is no error log surfaced to the reader — 'Show past notifications' (screen_notification_menu_table.lua:60-80) captures only the non-blocking toasts, NOT the modal InfoMessage errors. The most important messages are the least retrievable.
  - *Evidence:* infomessage.lua:90 (AnyKeyPressed dismiss), 284-290 (timeout auto-close); screen_notification_menu_table.lua:60-80 (past-messages viewer reads Notification only, not InfoMessage)
  - *Fix:* Route error-severity InfoMessages into the same retained-history channel that backs 'Show past notifications', and rename that viewer to a goal-named 'Messages & errors' log (a VERB/inbox, Settings-level). Reader who missed the flash can go find out what broke. This is the Kindle/Apple 'something went wrong' recoverability the surface entirely lacks today.

- **[HIGH · inconsistency]** Four independent re-implementations of the identical white-rounded-popup scaffold (FrameContainer+MovableContainer+CenterContainer) with duplicated TapClose, onShow, onCloseWidget across confirmbox/infomessage/multiconfirmbox/buttondialog. This is the ROOT CAUSE of the inconsistencies above: every refresh-type and dismissal decision must be made 4-5 times, so they diverge. The ButtonDialog flashui bug below is a direct symptom.
  - *Evidence:* confirmbox.lua:155-175, infomessage.lua:162-179, multiconfirmbox.lua:127-144, buttondialog.lua:246-274 (parallel hand-rolled scaffolds)
  - *Fix:* Introduce a single Dialog base class owning the popup chrome, TapClose, show/close refresh policy, and dismissal bindings. Subclasses supply only content + buttons. One place to fix refresh cost and dismissal semantics = consistency by construction. Not user-visible directly, but it's why the user-visible inconsistencies exist.

- **[MEDIUM · inconsistency]** Inconsistent dismissal keys across the modal family: the same physical gesture means different things depending on which popup is up. InfoMessage closes on ANY key (infomessage.lua:90); ConfirmBox/MultiConfirmBox close only on Back (confirmbox.lua:77, multiconfirmbox.lua:75); ButtonDialog binds Back+Menu or Back+Left depending on key count (buttondialog.lua:99-108). A reader builds muscle memory, then a different popup punishes it.
  - *Evidence:* infomessage.lua:90, confirmbox.lua:77, multiconfirmbox.lua:75, buttondialog.lua:99-108
  - *Fix:* Extract a shared Dialog base that owns dismissal: Back/tap-away = dismiss-as-cancel everywhere; reserve 'any key dismisses' ONLY for purely-informational (no-callback) messages, never for question dialogs. Predictable gesture is worth more on e-ink because a wrong guess costs a refresh each way.

- **[MEDIUM · inconsistency]** ButtonDialog full-flashes the screen on every close: onCloseWidget forces 'flashui' (buttondialog.lua:335) while its sibling dialogs close with the light 'ui' refresh and no flash. Same widget family, different e-ink cost, no documented reason. ButtonDialog is the action sheet behind many bottom-menu and long-press actions, so the reader eats a jarring full white flash routinely, for no benefit.
  - *Evidence:* buttondialog.lua:327-336 (onShow 'full'/'ui', onClose forces 'flashui') vs infomessage.lua:276-278 / confirmbox.lua:227-229 (close with 'ui', no flash)
  - *Fix:* Make ButtonDialog close with 'ui' like its siblings (the shared Dialog base would enforce this). Reserve full-flash only where the underlying content genuinely changed enough to ghost. Removes a gratuitous full-screen flash from a high-frequency interaction.

- **[MEDIUM · over-knobbed]** The ONLY user-facing control in the entire feedback surface governs the LEAST intrusive widget. Notifications submenu = 7 source toggles + viewer (screen_notification_menu_table.lua:53-80) tuning the non-blocking 2s toast, while the actually-interrupting modal InfoMessages (incl. errors) have zero user controls — no timeout, no 'don't ask again', nothing. And the 7 toggles fail the 3-question knob test: they're categorized by INTERNAL SOURCE ('from bottom menu ± buttons', 'from bottom menu (three) dots') — exactly the 'organize by which module emitted it' anti-pattern, not by the reader's goal.
  - *Evidence:* screen_notification_menu_table.lua:53-59 (7 source-bit toggles named by emitting module); notification.lua:25-51 (the bitmask)
  - *Fix:* Collapse the 7 source toggles to one SETTING: Notifications = Off / Important only / All (default 'All'). Most readers never change this and certainly don't reason about '± buttons' vs '⋮ buttons' as categories. DELETE the per-source granularity to ADVANCED at most. Spend the reclaimed real estate on the missing knob that matters: an InfoMessage/error history (the recoverability gap above).

- **[MEDIUM · other]** Progress is a convention, not a component: Trapper swaps successive InfoMessages between job steps, each interim update costing ~100ms plus a refresh, and treats a dismissal tap as job-abort (trapper.lua:94-120, trapwidget.lua). Long jobs (search, EPUB conversion, OPDS download — exactly the messy-source workflows this reader hits) flash a SEQUENCE of full popups instead of one stable progress bar. There is no progress-bar widget. On e-ink, a flickering stream of popups reads as instability.
  - *Evidence:* trapper.lua:94-120 (repeated InfoMessage swap; ~100ms/update documented at lua:106-107); trapwidget.lua:28-110 (invisible interrupt catcher)
  - *Fix:* Add one real Progress widget (stable frame, updating bar/label, the invisible TapClose abort already in TrapWidget) and have Trapper:info() drive IT instead of re-creating InfoMessages. One painted frame that updates in place, not a flashing popup stream — the e-ink-correct way to show 'work is happening'.

- **[LOW · inconsistency]** 'Ask a question' is fragmented across three widgets with different layouts and dismissal behavior. MultiConfirmBox hard-caps at exactly Cancel/Choice1/Choice2 (multiconfirmbox.lua:92-125); ConfirmBox supports arbitrary extra rows (confirmbox.lua:128-146); anyone needing 3+ real choices drops to ButtonDialog (different look, different keys, and the flashui close). The reader sees three visually/behaviorally different 'pick one' dialogs for the same conceptual act.
  - *Evidence:* multiconfirmbox.lua:92-125 (hard 3-button cap) vs confirmbox.lua:128-146 (arbitrary rows) vs buttondialog.lua:186-233 (scroll path)
  - *Fix:* Unify question dialogs on the shared Dialog base with one choice-list API that scales from 2 to N buttons with consistent chrome and dismissal. The author picks count; the reader always sees the same dialog grammar.

**Kindle gap:** Kindle/Apple Books give errors a distinct, sticky affordance ('This book could not be opened' stays until acknowledged, visually unmistakable from a success toast) and a recoverable history when sync/download fails. KOReader has the opposite: one undifferentiated white box for save/fail/loading, where ~95% of the 387 InfoMessage sites never set a severity icon (only 20 use notice-warning), errors can auto-vanish or be wiped by any key, and the only retained-message log captures the harmless toasts but NOT the modal errors. Progress on Kindle is a single stable bar; here it is a flashing sequence of popups. The gap is not 'fewer options' — it's the absence of the two things a reader actually needs from feedback: errors that look like errors and don't disappear, and a place to recover what you missed.

**Defaults verdict:** SURFACE (none — feedback should be invisible when right; nothing here earns a top-level user control). SETTING: collapse the 7 notification-source toggles into one 'Notifications: Off / Important only / All' (default All), set-once. ADVANCED: per-source notification muting (rare; bury behind the single setting if kept at all). DELETE: the free-form per-call icon string as the severity mechanism (replace with typed constructors — a correct answer exists, so hard-code it); the per-source toggle granularity named by emitting module; the duplicated 4x popup scaffold (collapse to one base). Persist: notification verbosity is a BODY setting (about the reader's preference, not the document) and already persists globally — correct.

## Frontlight / warmth / night mode / screen-light controls

**Top fix:** Make the FrontLightWidget popup the single home for ALL light controls. Concretely: (1) add a Night mode toggle row to the popup below Warmth (it already broadcasts ToggleNightMode — a near-trivial widget addition), so the three sibling eye/light controls finally live in one place; (2) add one 'Automatic...' affordance in that same popup that leads to the auto-warmth / auto-dim settings, and pull autowarmth/autodim out of the Screen junk drawer so they are reached by the Frontlight goal, not by plugin ownership. This collapses the current four scattered homes (popup, flat menu checkbox, Screen>autowarmth, Screen>autodim) into one predictable surface, eliminating the back-out-and-hunt refresh loop that is the single most expensive failure on this e-ink surface — and it brings the experience to the Kindle one-panel bar without touching the already-correct global persistence.

**What works:**
- The unified FrontLightWidget popup is genuinely Kindle-grade for the two most-changed knobs. Brightness (slider + minus/plus + Min/Toggle/Max) sits on top of Warmth (button-progress + minus/plus + Min/Max) in ONE popup reachable in a single tap from the gear menu (common_settings_menu_table.lua:33-38 fires ShowFlDialog). One tap, one page, both continuous knobs live — this is the right depth-1 model and is the core that everything else should be pulled INTO.
- All three light settings persist GLOBALLY, which is body-correct. frontlight_intensity/warmth are stored device-wide in powerd, and night_mode is saved to G_reader_settings (devicelistener.lua:26 `G_reader_settings:saveSetting("night_mode", ...)`). This is one of the few places KOReader gets the body-vs-book distinction right by default — a reader does not have to re-dim every book. No 'make it persist' fight here.
- E-ink-aware slider throttling (frontlightwidget.lua:540-579) means dragging brightness does not trigger a refresh storm. This is exactly the right instinct for the cost model — the most expensive failure mode (refresh cascade) is specifically defended against.
- Rich live edge-gesture path: left-edge swipe up/down = brightness, right-edge swipe up/down = warmth, two-finger swipe N/S = brightness, corner tap = toggle (defaults.lua:9,14-17,61-62), each with a transient Notification of the new value (devicelistener.lua:36-53). For a reader who learns them, this is the BEST case: adjust light without leaving the page, no menu trip, no list. Truly invisible-UI.
- The brightness Min/Toggle/Max and warmth Min/Max shortcut rows are good coupled defaults inside the popup — common targets are one tap, the continuous slider is there for the rest. Correct altitude inside the dialog.

**Problems:**

- **[HIGH · inconsistency]** Night mode is a sibling light control banished to a flat menu checkbox instead of living in the light popup. Brightness and warmth open the FrontLightWidget; night mode is a separate top-level toggle (common_settings_menu_table.lua:266-272) that fires ToggleNightMode and never appears in the dialog. Three sibling controls about the SAME thing (the light hitting your eyes), two different homes. A reader who opens 'Frontlight' to make the screen comfortable at night finds brightness and warmth but NOT the invert toggle that is the actual night-reading control — they must back out and hunt the menu list.
  - *Evidence:* frontlightwidget.lua:147-373 (popup has only Brightness + Warmth); common_settings_menu_table.lua:266-272 (night_mode lives as a separate flat checkbox); reader_menu_order.lua:72-73 (frontlight and night_mode are two adjacent but separate top-level entries)
  - *E-ink cost:* The reader opens the popup (one refresh), does not find night mode, closes it (refresh), scans the menu list (refresh), toggles it (refresh). Four full-screen e-ink refreshes for what should be one popup with three controls. The 'back out and hunt' is precisely the expensive failure the cost model flags.
  - *Fix:* Add a Night mode toggle row INSIDE FrontLightWidget, below Warmth (it already broadcasts ToggleNightMode, so it is a one-line widget addition). Keep the existing menu checkbox as a thin shortcut, but make the popup the single home for all three light controls. SURFACE all three together; the popup IS the surface.

- **[HIGH · wrong-guess-IA]** Light AUTOMATION is filed by code-owner under Settings>Screen, not by user goal next to Frontlight. AutoWarmth ('warmer/auto-night-mode by sun position or schedule') and AutoDim ('auto-lower brightness after inactivity') are both two levels deep under Screen (reader_menu_order.lua:147 autodim, :153 autowarmth), sandwiched between screensaver, cover image, rotation, DPI, e-ink optimization and color rendering. A reader whose real goal is 'make it warm/dim automatically at night' must guess the category is Screen, not Frontlight — and Screen is a junk drawer of unrelated display plumbing.
  - *Evidence:* reader_menu_order.lua:144-160 (screen = screensaver, coverimage, autodim, screen_rotation, screen_dpi, screen_eink_opt, autowarmth, color_rendering, screen_timeout...); plugins/autowarmth.koplugin owns autowarmth, plugins/autodim.koplugin owns autodim — the split mirrors plugin boundaries exactly
  - *E-ink cost:* Wrong-guess categorization is double-cost on e-ink: open Screen (refresh), scan a ~9-item unsorted list (ghosting on a long list), not obviously find 'auto warmth', maybe back out and try Frontlight (refresh), come back (refresh). The unpredictable home turns a 2-tap task into a guess-and-backtrack loop, the single most expensive interaction pattern here.
  - *Fix:* Move autowarmth and autodim out of Screen and group them under the Frontlight goal. Concretely: make 'Frontlight' a tiny submenu OR add an 'Automatic' affordance in the FrontLightWidget popup that leads to AutoWarmth/AutoDim. Group by the user's goal (light automation lives with light), not by which plugin built it.

- **[MEDIUM · discoverability]** Dead 'auto_frontlight' menu reference in BOTH reader and filemanager menu orders. The autofrontlight plugin was purged in the 20250318 migration, but the menu order still lists auto_frontlight as the FIRST item of more_tools. No menu table defines it, so it silently no-ops during menu generation — but it proves the menu order is hand-maintained and stale, and it is the literal embodiment of unpredictable categorization (an entry that simply is not where it claims to be).
  - *Evidence:* reader_menu_order.lua:193 and filemanager_menu_order.lua:139 both list "auto_frontlight" as the first more_tools entry; grep confirms NO menu table named auto_frontlight exists anywhere in frontend/ or plugins/; onetime_migration.lua:853-860 purged the plugin
  - *E-ink cost:* Low direct cost (it vanishes silently rather than rendering an empty row), but it signals the ordering is not generated from a source of truth — meaning the scatter above is not an accident but the steady state. Cleanup cost is trivial; leaving it is a smell that the whole light IA is hand-curated cruft.
  - *Fix:* DELETE the two dead lines. Then treat it as the canary: the light surface needs a single source of truth for ordering, not parallel hand-maintained lists in reader_menu_order.lua and filemanager_menu_order.lua that drift.

- **[MEDIUM · discoverability]** The only fast path that matches Kindle (live edge-swipe brightness/warmth, multiswipe-SW to open the full dialog) is invisible. Nothing in the popup or the menu hints these gestures exist; show_frontlight_dialog is bound to multiswipe_south_west by default (defaults.lua:44) and the quick-adjust swipes to edges (defaults.lua:14-17), discoverable only by reading the gesture manager. So the genuinely invisible-UI path is also invisible to the user who would benefit most.
  - *Evidence:* defaults.lua:14-17 (edge swipe brightness/warmth), :44 (multiswipe_south_west = show_frontlight_dialog), :61-62 (two-finger swipe brightness); FrontLightWidget (frontlightwidget.lua:147-373) shows no gesture hint; the frontlight menu entry has no help_text describing the gestures
  - *E-ink cost:* Indirect: a reader who never discovers the gestures is forced down the expensive menu+popup path for every adjustment instead of the cheap in-page swipe. The cheapest interaction in the whole surface is hidden behind documentation.
  - *Fix:* Add a one-line help_text to the Frontlight menu entry ('Tip: swipe up/down on the left edge to adjust brightness, right edge for warmth') and/or a subtle hint line in the popup. Keep gestures as the fast path but make them DISCOVERABLE — surfacing the hint is cheap, the payoff is moving users onto the in-page path.

- **[MEDIUM · knob-about-knob]** AutoWarmth is a 20-40 knob forest 2-4 levels deep, with an 'Expert mode' toggle that is a knob-about-a-knob. The submenu has Activate, Expert mode, Location settings, Fixed schedule settings, Warmth/night-mode settings, FL-off-during-day (with offset spinner), night-mode warning, plus three info-table views — each its own sub_item_table. 'Expert mode' (main.lua:632-654) exists only to change how the OTHER knobs behave (whether twilight types beyond civil are exposed). That is the textbook knob-about-a-knob smell.
  - *Evidence:* plugins/autowarmth.koplugin/main.lua:611-688 (getSubMenuItems: 11 entries, most with their own sub_item_tables); main.lua:632-654 ('Expert mode' toggle whose only job is to reveal nautical/astronomical twilight knobs)
  - *E-ink cost:* Each level is a refresh; a 2-4 deep tree of unsorted toggles is a sequence of long-list refreshes. For the median reader the universal default ('warmer at sunset, dimmer/inverted at night') is buried under expert-only twilight-type machinery they will never touch.
  - *Fix:* Demote: the median case is a single SURFACE toggle 'Auto warmth at night: on/off' with sane sun-based defaults. Expert mode, twilight types, fixed schedules, FL-off-during-day = ADVANCED, one tap deeper behind 'More options'. The common case should be a silent default; the exception buried — not co-equal rows in the first painted list.

- **[LOW · over-knobbed]** The Warmth 'Configure' button is a device-specific knob-about-a-knob sitting inline in the common case. On no-mixer/no-API natural-light devices (Aura One class) a 'Configure' button is injected into the warmth button row to open a separate NaturalLight R/G/B widget (frontlightwidget.lua:323-335,354-358). It sits next to Min/Max where the median user expects only warmth extrema, adding depth for an edge case in the hot path.
  - *Evidence:* frontlightwidget.lua:320-335 (nl_setup 'Configure' button created only when not has_nl_mixer and not has_nl_api); :354-358 (inserted into the warmth below-row beside Min/Max)
  - *E-ink cost:* Low — only affects a device subset, and it is one extra inline button. But it widens the warmth row and invites a wrong tap into an R/G/B sub-dialog that most owners of even those devices never need.
  - *Fix:* Acceptable as buried, but move it OUT of the primary Min/Max row into a small 'more' affordance or the popup's overflow. ADVANCED, not inline. It is the right instinct (only shown when needed) executed at the wrong altitude (front and center).

**Kindle gap:** On a Kindle or Apple Books the light controls are ONE surface: tap the top of the screen, a single panel slides in with a brightness slider, a warmth slider, and (Kindle) an auto/scheduled-warmth toggle right there — all three sibling controls in one place, all persisting device-wide, with the schedule one tap deeper. KOReader's core popup is genuinely close to that bar for brightness+warmth and actually beats Kindle on the live in-page edge-swipe adjustment. The gap is entirely scatter and discoverability: night mode (the single most important night-reading control) is exiled to a flat menu checkbox instead of the popup; the automation a Kindle user expects one tap away (auto/scheduled warmth, auto-dim) is buried two levels deep under a Screen junk drawer, filed by which plugin owns it rather than by the reader's goal; and the best path (gestures) is undocumented. A Kindle user reaching for 'warmer and inverted at night, automatically' finds it in one panel; the KOReader reader must open a popup that lacks night mode, then guess that automation lives under Screen, then wade through a 2-4 deep expert forest. The controls are all present and correctly persisted — they are just spread across four homes that mirror code ownership instead of one home that mirrors intent.

**Defaults verdict:** SURFACE: brightness, warmth, AND night mode — all three together in the FrontLightWidget popup (night mode is currently mis-placed as a flat menu toggle; pull it in). SURFACE (as a single on/off with good defaults): 'Auto warmth at night'. SETTING: AutoDim threshold/timeout (set once). ADVANCED (one tap behind 'More options', good default visible): AutoWarmth expert mode, twilight types, fixed schedules, FL-off-during-day offset, location entry, and the Aura-One R/G/B 'Configure' button. DELETE: the dead 'auto_frontlight' references in reader_menu_order.lua:193 and filemanager_menu_order.lua:139 (purged plugin, no defining table). The body-settings persistence is already correct (global) and must stay global — no change needed there, which is the one thing KOReader already nails on this surface.

## Online content: OPDS catalogs, News/RSS downloader, Wallabag (read-it-later), Cloud storage (Dropbox/WebDAV/FTP) + sync

**Top fix:** Create ONE top-level 'Get content' home that groups the four sources as predictable rows (Catalogs/OPDS, Read-it-later/Wallabag, News/RSS, Cloud), pulling OPDS out of the Search tab and deleting the duplicate 'Cloud storage+' entry. Give that home a single global download folder, one consistent 'Sync now' verb per source, and a top-level 'Save by URL' action (generalized from the existing Wallabag link hook). This collapses the cardinal sin of this surface - 'guess which of two tabs and which of four plugins owns my content, each a separate refresh' - into one predictable tap, which on e-ink is a direct win, and gives the surface the single 'inbox' concept it currently lacks.

**What works:**
- OPDS ships 6 working catalogs out of the box (opds/main.lua:22-47: Gutenberg, Standard Ebooks, ManyBooks, Internet Archive, textos.info, Gallica). This is the ONE source that works on first tap with zero credential setup - the only Kindle-grade default on the entire surface. A reader can browse and download a public-domain book immediately.
- After download OPDS offers an immediate 'Read now' confirm and registers a Dispatcher action, so a catalog is gesture-launchable. Download list supports a queue + 'Download all' batch - genuinely good ergonomics once you are inside.
- Network actions are wrapped in NetworkMgr:runWhenConnected/runWhenOnline (opdsbrowser.lua, news main.lua:195), so Wifi auto-toggles instead of erroring. This is the right invisible behavior - the user never gets a raw 'no network' failure.
- Wallabag injects a single 'Add to Wallabag' action into the external-link long-press dialog (main.lua:142-152). This is the correct Pocket-like 'save this' gesture and the right place for it - one tap from a link, no form. The pattern is right; it is just under-deployed (see hostile patterns).

**Problems:**

- **[CRITICAL · wrong-guess-IA]** The four ways to get content are split across two top-level tabs by which plugin authored them, not by the user goal 'get something to read onto my device'. OPDS sits under the SEARCH tab (filemanager_menu_order.lua:166) next to dictionary_lookup and wikipedia_history - i.e. a content-download source is filed with word-lookup verbs - while Wallabag, News downloader and BOTH cloud storages live under TOOLS (lines 127-131). There is no 'Get content' / 'Sources' home. A reader who found an article must already know which of four plugins owns its protocol before they can even start.
  - *Evidence:* filemanager_menu_order.lua:122-137 (Tools) vs 152-167 (Search); opds at 166 sits after wikipedia_history(159)/file_search(162)
  - *Fix:* Create one top-level SURFACE menu item 'Get content' (a junk-drawer-free home grouping the four sources as predictable rows: Catalogs/OPDS, Read-it-later/Wallabag, News/RSS, Cloud). Move OPDS out of Search entirely - it is a content source, not a lookup tool. This converts a 'guess which tab, guess which plugin' two-refresh hunt into one predictable tap, which is a WIN on e-ink, not a cost.

- **[CRITICAL · discoverability]** Every source except OPDS is a SETUP WALL: a multi-field credential form typed on the e-ink keyboard before a single article ever arrives. Wallabag = 5 fields including OAuth client_id/client_secret (main.lua:1513-1540). Dropbox = a refresh token AND an 'APP_KEY:APP_SECRET' string the user must generate on another device (dropbox.lua:375-401). Worse, the escape hatch the app itself offers is to 'edit the config file directly' and restart (editServerSettings, main.lua:1505-1511; Dropbox info text). The benchmark - Pocket/Kindle 'paste a URL or hit share, it appears' - is nowhere on this surface.
  - *Evidence:* wallabag main.lua:1504-1588 (5-field + http/https confirm); providers/dropbox.lua:375-401 (refresh-token + APP_KEY:APP_SECRET); editServerSettings main.lua:1505-1511 points user at wallabag.lua + restart
  - *Fix:* Cannot remove OAuth, but DO add the one universal escape: a top-level 'Add by URL / Save this page' action in the 'Get content' home (generalize the existing addToExternalLinkDialog hook at wallabag main.lua:142-152 from links-only to a paste-a-URL entry). For multi-field forms, accept a single pasted 'config string' / QR import so the e-ink keyboard is bypassed. Make 'works on first tap' the bar OPDS already meets, and measure the others against it.

- **[HIGH · inconsistency]** TWO near-identical cloud-storage menu items sit literally adjacent: built-in 'Cloud storage' (filemanagermenu.lua:823-828) and plugin 'Cloud storage+' (cloudstorage.koplugin/main.lua:16), at menu_order lines 127-128. The only visible differentiator is a '+'. A normal reader cannot possibly know which to tap; whichever they pick, they have a 50% chance of configuring their Dropbox in the one that lacks the sync they wanted, then re-entering credentials in the other.
  - *Evidence:* filemanager_menu_order.lua:127 'cloud_storage', :128 'cloudstorage'; filemanagermenu.lua:823 text 'Cloud storage'; cloudstorage.koplugin/main.lua:16 title 'Cloud storage+'
  - *Fix:* DELETE one. Pick the superset implementation (the plugin with progress-sync), title it plainly 'Cloud storage', and remove the duplicate menu entry. Two items that differ by a '+' is the textbook 'it's just one more option' bloat lie. There is a correct single answer here - hard-code it.

- **[HIGH · over-knobbed]** Wallabag's settings tree is ~30 knobs across 6 nested submenus (main.lua:205-589). FOUR separate network-timeout values (file block/total, API block/total) live 3 levels deep behind 'Settings > Network timeout settings' (main.lua:429-489) and are reached at 5 taps. These are textbook ADVANCED knobs (users do not differ, a universal default exists, almost nobody changes them even once) surfaced as if routine. Mark-as-read alone fans out into 5 toggles. The reader who just wants their saved articles to appear is buried under sync-plumbing options.
  - *Evidence:* wallabag.koplugin/main.lua:205-589 settings tree; 430-489 four timeout leaf inputs; max depth Tools>Wallabag>Settings>Network timeout>value = 5 taps
  - *E-ink cost:* Six nested settings submenus = six full-screen refreshes to traverse and back out of; the 3-deep timeout leaves cost a refresh each way to discover they were noise.
  - *Fix:* Apply the 3-question test: timeouts, history-removal toggles, and 4 of 5 mark-as-read toggles all FAIL all three -> DELETE from UI, hard-code sane defaults (move timeouts to the config file only). Keep at SURFACE just: Sync (already top), download folder, articles-to-keep. Demote credentials + filter-tag to one SETTING screen. Target: the whole of Wallabag fits on two painted screens, not six. On e-ink each of those nested submenus is a full-flash page transition the user pays to escape.

- **[HIGH · over-knobbed]** News feeds are stored in feed_config.lua - a raw Lua source file with 50 lines of comments-as-documentation and a 'do NOT change this line' guard at top and bottom (feed_config.lua:1,57). A syntax error (a missing comma the comments warn about at line 6) drops the user into a 'config file is invalid' recovery path. Even via the UI, each feed then carries 10 tunable attributes (URL, limit, max_age, download_full_article, include_images, enable_filter, filter_element, block_element, http_auth_user, http_auth_pass). Editing a CSS selector on an e-ink keyboard to de-junk an article is not a reading task.
  - *Evidence:* feed_config.lua:1-57 (raw Lua, 50 comment lines, do-NOT-change guards); feed_view.lua:57-219 (10 per-feed attribute rows)
  - *Fix:* The first-run add-feed flow should be ONE field: paste a feed URL. download_full_article=true, include_images by default, and the built-in CSS fallback selectors should be SILENT defaults (enable_filter already falls back to a common-selector list per feed_config.lua:29). filter_element/block_element/http_auth are ADVANCED -> bury behind a per-feed 'Advanced' row. Never make a hand-edited source file the real config UI - that is config-as-source-file, the opposite of Kindle-grade.

- **[MEDIUM · wrong-persistence-scope]** 'Where do my downloaded articles land' is configured FOUR separate times with no shared default: OPDS writes download_dir via folder_shortcuts (opdsbrowser.lua:906) but Wallabag keeps its own self.directory (main.lua:265-270), News keeps its own download_dir, and Cloud keeps its own (cloudstorage main.lua:34). These are BODY-level 'where my reading lands' settings that should persist GLOBALLY once, yet each plugin re-asks. A reader sets a download folder, then is surprised their Wallabag articles went somewhere else.
  - *Evidence:* opdsbrowser.lua:906-907 (download_dir); wallabag main.lua:265-270 (self.directory); cloudstorage main.lua:31-38 (own download_dir); news has its own
  - *Fix:* One GLOBAL 'Downloaded content folder' default in the 'Get content' home, persisted in G_reader_settings. Each source's own folder becomes the buried per-source override (ADVANCED) for the rare reader who wants RSS separate from books. Couple the common case to the global default; demote the independent-per-source control to 'more options'.

- **[MEDIUM · inconsistency]** Wallabag's first top-level row is a text_func that flips between 'Synchronize articles with server' and 'Download new articles from server' depending on the auto_archive toggle (main.lua:210-216), while the parallel News/OPDS verb is just 'Sync'. So the same conceptual action is labeled three different ways across three plugins, and the Wallabag label silently changes under the user. Inconsistent verbs for the identical user intent ('get my new stuff') across four sources that should feel like one feature.
  - *Evidence:* wallabag main.lua:210-216 (label flips on auto_archive); news main.lua top 'Sync'; opds 'Downloads' queue row
  - *Fix:* Standardize the primary verb to 'Sync now' (or 'Update') across all four sources inside the unified 'Get content' home. A label that mutates based on a buried toggle is a knob-about-a-knob smell - keep the verb stable and let auto_archive be a silent behavior setting.

**Kindle gap:** Kindle/Pocket: you hit Share -> 'Send to Kindle' / 'Save to Pocket', or you paste a URL, and the item appears on the device next time it syncs - zero per-source credential typing, one inbox, one sync. Here the model is inverted: four independent plugins, each with its own settings store (opds.lua, cloudstorage.lua, wallabag.lua, feed_config.lua), its own browser widget, its own mental model, its own folder, and (except OPDS) a multi-field credential wall typed on an e-ink keyboard before the first article ever arrives - with the app's own fallback being 'edit the Lua config file and restart'. The reader must know which protocol their content speaks before they can fetch it. The gap is the absence of a single 'inbox / get content' concept: Kindle hides the plumbing behind one share target and one synced library; KOReader exposes four plumbing systems as four sibling menu items in two different tabs.

**Defaults verdict:** SURFACE (in a new unified 'Get content' home): the four sources themselves as predictable rows; a single global 'Downloaded content folder'; one 'Sync now' verb per source; one 'Save by URL' action. SETTING (one deep, set-once): each source's credentials/server config; per-source folder override; Wallabag filter-tag and articles-to-keep. ADVANCED (good default visible, override buried): News per-feed filter_element/block_element/http_auth; Dropbox app-key flow; Wallabag mark-as-read auto-upload/delete behavior; per-source folder split. DELETE (hard-code or move to config file only): the duplicate 'Cloud storage+' menu entry; all 4 Wallabag network-timeout knobs; Wallabag history-removal toggles; 4 of 5 mark-as-read toggles; feed_config.lua as a user-facing UI; the OPDS use-server-filenames checkbox.