# 03 · App Screens: Home, Library, Reader, Search and Ask

Scope: the in-app surfaces. The app is the library and control room; daily reading happens on the overlay (doc 02). Shared components (TranscriptCard v2, SourceMark, DayHeader, UndoSnackbar, MatchHintChip) are defined here and reused everywhere.

Shared components:
- **TranscriptCard v2** (Home Recent, Library, Search results, Ask citations): `surfaceContainerLow`, 16 dp radius, 16 dp padding. Line 1: chat name `titleSmall` (fallback "Voice note"). Line 2: two-line snippet `bodyMedium`, ellipsized. Line 3 meta row: left "Today 14:32 · 0:42" (`labelSmall`, onSurfaceVariant), right badges: CHAIN wordlet (tertiary, with the Chain icon), then SourceMark ("ON-DEVICE" sage / "CLOUD" amber icon + text; legacy records show nothing). **Change:** duration renders on every card; `durationSec` is persisted at transcription time and synced (today it is always -1 on cards).
- **DayHeader**: sticky uppercase `labelMedium`, letter-spacing 1.2 sp, on a paper strip with an InkDivider beneath.
- **UndoSnackbar**: Material3 snackbar, 6 s, single amber "Undo".

## 1. Home

Layout order (24 dp screen pad, 32 dp section gaps): header, status card, Precision listening card, Find and Ask block, Recent, footer.

### 1.1 Header

Wordmark **"TACIT."** with subtitle **"Every voice note, read."** Right: Search icon (contentDescription "Search your notes"), Settings icon.

### 1.2 Status card (the single source of truth)

Rendered from SetupHealth (doc 01 §0). Exactly one macro state; the card always names the single most important truth and repairs it in one tap.

**Ready.** Title (Fraunces `headlineSmall`): **"Listening for voice notes."** Body: **"Play one in WhatsApp. The words appear right there."** Pills: `Detection` (Ok or Attention, tappable), `Transcription · on phone` or `Transcription · Cloud` (Ok), `{n} notes` (Ok; empty flavor **"Waiting for your first note"** with an Off dot and caption **"Play one in WhatsApp and it shows up here."**).
- Degraded detection: the Detection pill shows Attention and opens a sheet: **"Detection is using a backup route."** · **"WhatsApp may have updated. TACIT still works but may match slower. An app update usually restores full speed."** (Full detection-health states, including the non-English WhatsApp case and Run a check, are in doc 01 §4.3.)
- **"Transcribe automatically" off:** an Off pill appears: `Auto-read · off`, tappable → sheet explaining the toggle with a **"Turn on"** button. **Change:** today this toggle silently eats every play tap with no explanation anywhere.

**Broken.** The card shows only the most severe broken item with a specific title, one-line body, and one amber button that performs the exact repair (table in doc 01 §4). If more items are broken, a quiet link **"2 more to fix"** expands the full checklist. Collapsed by default so the card stays calm.

**Off.** **"TACIT is off."** · **"No listening or matching while off. Search and Library still work."** Button **"Turn on"**.

**Working (transient).** While an index build or a Catch up run is active, a ProgressCapsule sits at the card's foot with live status ("transcribing 3 of 12…"), giving background work a global home. **Change:** today Catch up progress is visible only inside Settings.

### 1.3 Precision listening card

**Inactive:** title **"Precision listening"**, body **"TACIT hears the note directly instead of through the mic. Cleaner audio, surer matches. Android asks for one consent per session, and a session lasts until you stop it or the phone restarts."** Button **"Start a session"** (requests mic first if missing; first-ever start triggers the contextual notifications ask, doc 01 §4.5).

**Active:** "Live" StatusPill (breathing amber) beside the title, caption **"Hearing notes directly."**, ghost **"Stop session"**.

**Session reminder toggle** (card foot): label **"Remind me when a session is off"**, caption **"One quiet nudge when a note had to use the mic."** Default: ON for Pro users, off for free. Sent at most once per week, and only after a mic-fallback match actually occurred. Rationale: Pro accuracy is bottlenecked by capture, not by the engine being sold; a paying user silently living on mic fallback is the "I pay but it's worse" churn path.

### 1.4 Find and Ask block

SectionHeader **"FIND"**.
1. **Faux search bar**: full-width `surfaceContainerHigh` capsule (52 dp), Search icon, placeholder text **"Search your notes…"**. Opens Search mode, field focused.
2. **Ask row** (12 dp below): card row with the Ask TacitIcon in amber, title **"Ask your notes a question"**, caption **"kya address bheja tha Rahul ne last week?"**. Right edge, plan-aware caption (`labelSmall`): Pro shows nothing; signed-in free shows **"5 free this month"** (or the remaining count); signed-out free shows nothing. Opens Ask mode. **Change:** Ask gets a first-class entry; today it is invisible until the user finds the pill inside Search.

### 1.5 Recent

SectionHeader **"RECENT"** with **"View all {n}"** link → Library. Up to 5 TranscriptCard v2, staggered fade-in. Empty state: **"Nothing transcribed yet."** · **"Play a voice note in WhatsApp and it will show up here."** plus ghost **"Watch the demo again"** (replays the onboarding demo full-screen).

### 1.6 Footer

One `labelSmall` line, entitlement-aware:
- Free or signed out: **"Everything stays on this phone."**
- Trial or Pro: **"On this phone, backed up to your TACIT Cloud."**

**Change:** the old absolute privacy line was false for cloud users.

## 2. Library (was History)

**Change:** the screen is renamed Library everywhere (route, title, links). "History" undersold it; this is the user's corpus.

### 2.1 Frame

Top bar: back arrow, Fraunces title **"Library"**, right Search icon (opens Search; fixes the missing entry point). Under it: count label **"34 transcripts"**; while syncing, a tiny **"Syncing…"** caption beside it. Entering still requests a sync (no-op signed out).

### 2.2 Filter row

Chips: **"All chats ▾"** (sheet "From": All chats plus each distinct chat with counts) and **"Chains"** toggle chip (filters to chain members; cheap via the existing chain key set). Library is a shelf; deeper querying lives in Search.

### 2.3 List

LazyColumn of TranscriptCard v2, newest first, grouped under sticky DayHeaders: "TODAY", "YESTERDAY", weekday names for the last 7 days, then "28 JUNE", "28 JUNE 2025" for older years.

### 2.4 Actions: long-press multi-select, no swipe actions

**Decision:** long-press enters selection mode; there are no swipe actions. Rationale: swipe-to-delete is undiscoverable for a destructive action and collides with scroll; multi-select needs long-press anyway; one gesture powers single and bulk.

- Long-press → selection mode: leading check circles, tap toggles. Top bar transforms: close (exit), **"3 selected"**, then **"Select all"**, Copy icon, Delete icon.
- **Copy**: concatenates selected transcripts (each prefixed by chat name and date); snackbar **"Copied 3 transcripts."**
- **Delete**: no dialog. Cards animate out; UndoSnackbar **"3 transcripts deleted"** + **"Undo"**. Soft-delete for 6 s; sync tombstones queue only after the snackbar expires. (A device syncing within the window could briefly resurrect a record on the other phone; accepted trade for instant reversal.)
- The old undocumented long-press-to-copy on cards is retired here; Copy lives in selection mode and the Reader. (Search results, which have no selection mode, keep long-press-copy with a toast, doc 03 §4.2.)

### 2.5 Empty states

- Truly empty: **"Nothing here yet."** · **"Transcripts appear as notes play, or sync from your other phone."** plus ghost **"Catch up older notes"** → Settings › Catch up. (Surfaces the buried feature exactly where its absence is felt.)
- Filtered empty: **"Nothing from Mom yet."** · **"Try another chat, or clear the filter."** plus ghost **"Clear filter"**.

## 3. Reader (transcript detail)

### 3.1 Header hierarchy (changed)

Top bar: back, spacer, Re-transcribe icon (only when local audio exists; spinner while running), Delete icon.

Title block:
- **Title** (Fraunces `headlineMedium`): the chat name (**"Rahul · Family"**, fallback "Voice note"). **Change:** the date moves down; people remember who, not which date.
- **Meta line 1**: **"30 June · 0:42"**.
- **Meta line 2** (quiet `labelSmall`): provenance and style as metadata: **"Transcribed 3 min ago on this phone"** or **"Transcribed yesterday with TACIT Cloud · Romanised · Hindi"**.

### 3.2 Audio player states (the missing-file case now renders)

- **Ready**: round amber play/pause button, tappable and draggable progress line, "0:42 / 1:15".
- **Audio on another phone** (synced record, detected via origin device id): placeholder row, Wave glyph, **"The audio is on your other phone. The words synced here."** No player, no Re-transcribe icon; the row explains why the icon is absent.
- **Audio gone locally**: **"This note's audio isn't on this phone anymore. The words are saved."**
- **Decode error**: **"Couldn't play this audio."** in place of the scrubber.

### 3.3 Chain section (with part navigation)

Tertiary-tinted card above the tabs. Header overline: Chain icon + **"PART 2 OF 4 · SENT TOGETHER · MOM"**. States: cached gist (summary, "Actions" bullets, entity chips), generating (**"Summarizing 4 notes…"**), error + **"Try again"**, or ghost **"Summarize the chain (4 notes)"**.
- **Part navigation (new):** footer row with ghost buttons **"‹ Part 1"** and **"Part 3 ›"**; swaps the reader in place to the adjacent member (same back-stack entry). Hidden at the ends.
- Parts with neither local audio nor a synced transcript: summarize renders disabled with **"Some parts are only on your other phone."**

### 3.4 Tabs and Summary states

Segmented tabs [Transcript | Summary], InkDivider, content. Selection per-note (`rememberSaveable` by key). Summary generates lazily on first open. States, now distinguished:
- Generating: **"Summarizing on this phone…"** / **"Summarizing with TACIT Cloud…"**.
- Ready: summary, "Actions" bullets, entity chips, quiet caption (**"Summarized on this phone"** / **"Summarized with TACIT Cloud"**), ghost **"Regenerate"**.
- No engine: **"Summaries turn each note into a short brief with action items."** + button **"Set up summaries"** (→ Settings › Summaries; RAM-gated pack offer per doc 06).
- Offline, cloud-only: **"You're offline. Summaries will use TACIT Cloud when you're back online."** + **"Try again"**.
- Generic failure: **"Couldn't summarize this note."** + **"Try again"**. Raw bracket strings never render.

Entity chips: same behavior as the overlay (tap acts, long-press copies, intent fallback to copy, multi-currency amounts).

### 3.5 Bottom bar and destructive actions

- **Copy** (primary; copies the active tab, flips to "Copied ✓") and **Share** (ghost; system sheet).
- **Delete: undo snackbar replaces the confirm dialog.** Delete pops back immediately; the list shows **"Transcript deleted. Replaying re-transcribes it."** + **"Undo"** (6 s soft delete, tombstone deferred). Rationale: recoverable by design, and it matches Library bulk delete. The snackbar line also surfaces the quirk that a replayed note quietly returns.
- **Re-transcribe keeps its confirm dialog** (it destroys the current words and may spend cloud minutes): title **"Transcribe this note again?"**, body **"The saved words and summary are replaced using your current settings."**, buttons **"Re-transcribe"** / **"Cancel"**.
- Deleting or re-transcribing a chain member marks the chain gist stale; the chain card returns to **"Summarize the chain"** rather than silently regenerating.

## 4. Search and Ask

One screen, two modes. Entries: Home bar, Home Ask row, Library search icon.

### 4.1 Frame

Back arrow plus the input (auto-focused; placeholder **"Search your notes…"** / **"Ask about your notes…"**). Segmented pills **"Search"** | **"Ask"**. Filter chips **"Anyone ▾"** and **"Any time ▾"** (sheets "From" and "When"; presets Any time / Today / Last 7 days / Last 30 days / Last 90 days). Filters hard-apply to both modes.

### 4.2 Search mode

**Idle hint** (final copy in doc 07, meaning fixed here):

> "Every word is searchable, in almost any spelling.
> Typing ghar finds घर. Hindi bhi, chaahe kisi bhi script mein ho.
> Type at least 2 characters."

Caption: **"Only transcribed notes appear here. Catch up older notes from Settings."** (Settings words tappable → Catch up.)

**Results**: 150 ms debounce, ranked scan off-main. Count line: "1 transcript" / "12 transcripts". Cards with matched surface forms highlighted in amber inside a snippet windowed around the first match.

**Cross-script and hidden matches (fixes the false-positive look).** When the match cannot be highlighted in the visible snippet, a MatchHintChip renders on the meta row:
- Cross-script hit: the chip shows the actual matched form, **"match: घर"** (self-explaining).
- Summary hit: **"found in summary"**. Chat-name hit: **"found in chat name"**.

**Long-press a result card**: copies the transcript, toast **"Transcript copied."** (Search has no selection mode.)

**No results**: **"No matches for "ghar"."** · **"Try fewer or different words. Older notes may need catching up first."** with the Settings link.

### 4.3 Ask mode (the taste model)

Ask is never hard-locked. The engine picks per plan and per availability, and the answer always says which engine spoke.

| User | What Ask does |
|---|---|
| Signed out, no summaries pack | Setup state: **"Ask needs the offline summaries pack, or a TACIT Cloud account."** Buttons: **"Set up summaries"** / **"See TACIT Cloud"** |
| Signed out, pack installed | Works on-device. Footer on every answer: **"Answered on this phone"** |
| Signed in free | 5 cloud questions per month, then on-device if the pack exists. Counter caption under the pills: **"5 cloud questions left this month"** (decrements; at 0 with a pack: **"Cloud questions used. Answering on this phone."**; at 0 without a pack: the exhausted card) |
| Trial or Pro | TACIT Cloud. Footer: **"Answered by TACIT Cloud"** |

**Exhausted card** (free, 0 cloud questions, no pack): overline **"TACIT CLOUD"**, title **"Ask without limits."**, body **"Cloud questions return on {1 Aug}. TACIT Pro asks without counting, with sharper answers."**, buttons **"See TACIT Pro"** / ghost **"Not now"**.

**Idle (functional).** Hint: **"Ask in your own words. "kya address bheja tha Rahul ne last week?" TACIT reads your matching notes and answers from them."** Beneath: **"RECENT QUESTIONS"** overline with **"Clear"**, up to 5 past-question chips (persisted locally, never synced), tap to re-run.

**Running.** Two honest phases with the mini equalizer: **"Finding the right notes…"** then **"Reading 6 notes…"** (the retrieved count). Past 20 s: **"Still working…"** beneath. Leaving cancels; the question stays in Recent questions.

**Answer.** `primaryContainer` card: the answer (selectable), footer row **"Copy"** and **"Share"**, plus the engine footer ("Answered on this phone" / "Answered by TACIT Cloud"). Below:
- Cited sources: SectionHeader **"FROM YOUR NOTES"**, cited TranscriptCards (tap opens Reader).
- No usable citations: caption inside the card **"TACIT couldn't point to exact notes for this answer."** and the section header becomes **"NOTES SEARCHED"**. Grounded and ungrounded are visibly different; the app never fakes grounding.

**Errors** (each with ghost **"Try again"**): **"No matching notes. Try different words."** / **"Ask needs a connection. Try again when you're online."** / **"The answer came back empty."**

## 5. Chains across the app

- **Badge**: CHAIN wordlet with the Chain icon on every TranscriptCard (Home, Library, Search, Ask citations).
- **Reader**: chain card with gist, part navigation, honest disabled state.
- **Sync decision: chain gists sync for signed-in users.** Today gists are local-only, so a second phone silently regenerates them, re-spending transcription (and possibly cloud minutes) with no explanation. Gists ride the existing sync fabric (server work in doc 10); chain membership (id, part, count) syncs on each transcript record so badges and the chain card render on a device that never saw the audio.
- **Second device**: synced gist renders read-only; with all part transcripts synced but no gist, **"Summarize the chain"** works from text alone (no audio needed); with parts missing: **"2 of 4 parts were transcribed on your other phone. Play the rest there to complete this chain."** Gists regenerate only on explicit tap, never automatically.

## 6. Change ledger

Home: one readiness model with repair-in-one-tap; honest Transcription pill; auto-read-off pill; truthful Precision listening with a Pro-default session reminder; first-class Search and Ask entries; plan-aware footer; global progress home for background work.
Library: renamed from History; day grouping; chat and Chains filters; durations and consistent provenance; multi-select with copy and undo-delete; search entry; empty states that point to Catch up.
Reader: chat-name-first header; provenance metadata; missing-audio states that explain themselves; chain part navigation; distinguished summary errors; undo-delete; re-transcribe keeps its dialog; stale gists made visible.
Search and Ask: human cross-script explanation; MatchHintChip for invisible matches; the Ask taste model with per-engine footers; recent questions; honest two-phase latency; answer copy and share; grounded versus searched distinction.
Chains: gists and membership sync; honest second-device states.

### Critical files (implementation reference)

- `app/src/main/java/com/example/antiwispr/ui/home/HomeScreen.kt`
- `app/src/main/java/com/example/antiwispr/ui/history/HistoryScreen.kt` (→ Library)
- `app/src/main/java/com/example/antiwispr/ui/transcript/TranscriptDetailScreen.kt`
- `app/src/main/java/com/example/antiwispr/ui/search/SearchScreen.kt`
- `app/src/main/java/com/example/antiwispr/ui/components/TranscriptCard.kt`, `EntityChips.kt`
- `app/src/main/java/com/example/antiwispr/TranscriptStore.kt`, `ChainStore.kt` (durationSec, source, chain membership persistence)
