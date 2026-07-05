# 02 · The Overlay Card

Scope: the floating card over WhatsApp, every state, transition, and tap. This is the product's hero surface; most users will touch the app itself far less often than this card.

Frozen constraints, restated: width `min(364dp, 94% of screen)`, pinned top-center 78 dp down, not movable, not resizable, max height 60 percent of screen. Height snaps between states in a single relayout; all perceived motion is fades, slides, scales. Always dark espresso glass (`#141210` high opacity, cream text, amber accent, 20 dp corners, 1 dp cream hairline at 12 percent). Fresh window per listen session; results are sticky; a dismissed card cannot be resurrected by a still-running listen. `OverlayController`'s public API is frozen.

## 1. Anatomy (top to bottom)

1. **Header** (pinned, ~52 dp): amber overline "TACIT" (10 sp, letter-spaced), Fraunces title "Voice note" (17 sp), 32 dp circular close button top-right (contentDescription "Dismiss").
2. **Mic banner** (conditional, under header).
3. **Match row** (conditional): badge, "MATCHED" overline, meta line, optional paused caption.
4. **Chain pill row** (conditional, 36 dp).
5. **Tab switcher** (Transcript / Summary two-pill row, 40 dp, result states only).
6. **Content pane**: the only scrollable region; 16 dp fade edges when overflowing; no visible scrollbar.
7. **Footer row** (result states, pinned, 36 dp): SourceMark and "Wrong note?" left, COPY right.

New shared elements:
- **SourceMark**: quiet provenance wordlet, `labelSmall` 10 sp letter-spaced. "ON-DEVICE" in cream at 60 percent; "CLOUD" as a 12 dp cloud TacitIcon plus cream text. Legacy records with unknown source show nothing.
- **CandidateRow**: 44 dp row, static Wave glyph 16 dp, chat name in cream (fallback "Voice note"), secondary "30 Jun · 0:42" in cream 60 percent.
- **CardActionButton**: compact 36 dp amber button for in-card recovery. Solid amber primary, 1 dp amber-outline ghost secondary.

## 2. States

### A. Listening

Five amber equalizer bars (the Wave motif, staggered breathing) beside a status line in cream.
- Default: **"Listening…"**. While the index builds: **"Preparing your notes…"**. After 7 seconds without a match: **"Still listening…"** (same muted tone, no timer; the deliberate no-counter rule stays).

**Tap-away: changed.** Outside taps no longer cancel the listen; they pass through to WhatsApp in every phase. Rationale: a stray touch while scrolling killed a job the user explicitly started by pressing play. The user keeps two natural outs: the close button, and pausing the note in WhatsApp (a detected pause still cancels and dismisses). The card's rule becomes uniform and learnable: it closes with the close button, a swipe up, or when you stop the note.

**New gesture: swipe up to dismiss.** Vertical drag up (threshold 56 dp or a fling) triggers the standard exit in any phase. The gesture translates and fades the content inside the window; the window itself never moves or resizes. In result states the scroll pane wins first; dismissal arms only when the pane is at its top and the drag continues, or the drag starts on the pinned header.

### B. Mic-fallback banner

Amber-tinted pill under the header, fades in and out. Replaces the terse single line:
- Line 1 (`labelLarge`): **"Using the mic for this one."**
- Line 2 (`labelSmall`, cream 70 percent): **"Screen share hears notes directly. Surer matches."**
- Button (solid amber, compact): **"Share screen"** → invisible consent trampoline; on grant the banner fades and the session continues on internal audio.

The banner doubles as the ongoing mic-use transparency the disclosure promises.

### C. Matched

Unchanged core: one-shot amber flash (~420 ms), the ring-check badge bounces in, sage "MATCHED" overline, meta line "30 Jun · 0:42" (fallback "Voice note"; chain form "Part 2 of 4 · 30 Jun · 0:42").

- **Chain info timing fix:** burst membership resolves at MATCHED time, so "Part 2 of 4" and the chain toggle never pop in after the transcript renders.
- **Pause-on-match: default stays ON, and the card now says so.** When auto-pause fires (and only then), a caption under the meta line (`labelSmall`, cream 55 percent): **"TACIT paused the note. Play again in WhatsApp anytime."** The Settings toggle remains the opt-out. Rationale: the promise is reading instead of listening; the surprise is fixed with a caption, not a default flip.

### D. Transcribing

Match row stays; below it the 3-line shimmer (100 / 92 / 61 percent widths), now with a provenance caption beneath (`labelSmall`, cream 55 percent):
- **"Transcribing on this phone…"** or **"Transcribing with TACIT Cloud…"**
- Long notes on-device (over ~90 seconds of audio): the caption gains honest expectation-setting: **"Long note. This can take a minute on this phone."**

### E. Transcript (result)

Pinned: match row, chain pill (if burst), tabs. Scrollable: the transcript in cream `bodyMedium`. Pinned footer: SourceMark and **"Wrong note?"** left, COPY right.

- **COPY**: right-aligned text button, Copy icon plus "COPY" (uppercase amber `labelMedium`); flips to "COPIED ✓" for 1.5 s. In chain mode copies all completed parts joined as "Part 1: …", blank line, "Part 2: …".
- **"Wrong note?" (new):** a quiet `labelSmall` text affordance beside the SourceMark. Tapping opens the same candidate picker as state H, seeded with the runner-up candidates from the match. Rationale: a confident wrong match (intro-collision on forwarded notes, noisy mic path) used to show an assured wrong transcript with zero recourse; that is the trust-killer for a paying user. It renders only when alternate candidates exist.
- Tab selection and any generated summary live in `OverlayUiState`, not local Compose state, so tab switches and chain toggling never discard a generated summary or reset the tab (fixes the regeneration tax).

### F. Summary tab

- **Generating**: shimmer plus **"Summarizing on this phone…"** / **"Summarizing with TACIT Cloud…"** (chain: **"Summarizing 4 notes…"**).
- **Ready**: summary paragraph, "ACTIONS" overline with dash bullets, entity chips, footer with SourceMark and COPY.
- **Unavailable, now actionable**: body **"Summaries need a one-time setup."** plus solid CardActionButton **"Set up summaries"** → opens TACIT at Settings › Summaries (intent extra `dest=summaries`), dismisses the card.

**Entity chips on the card**: amber-outline pills (1 dp amber 60 percent, cream text, 14 dp icon for date, place, phone, email; amounts and URLs text-only). Single line, end-ellipsis. Tap: phone → dialer, address → maps, date → calendar, email → composer, URL → browser (each dismisses the card); amount → copies in place with a "Copied ✓" flash (card stays). **Fixes:** long-press any chip copies its full text ("Copied ✓"), so a truncated address is never unreachable; if no app handles a launch intent, the chip falls back to copying instead of doing nothing. Amount recognition covers ₹, Rs, INR forms and common foreign symbols ($ € £) so a "$50" note produces a chip too.

### G. Chain mode

- Pill under the match row: outlined **"Transcribe all 4"**; on: solid **"All 4 notes ✓"**.
- Transcript pane becomes stacked parts: overlines "PART 1", "PART 2 · THIS NOTE"; pending parts show "transcribing…" in cream 40 percent, filling progressively.
- Summary tab in chain mode: overline "CHAIN · 4 NOTES" over the gist.
- Toggling off returns to the single-note view without discarding either generated summary (both cached for the session).

### H. Close matches (low-confidence disambiguation, new)

Replaces bare no-match whenever the matcher ends with plausible but unconfident candidates (the state model already carries the list; today only the first is ever used).

1. Amber overline: **"CLOSE MATCHES"**
2. Title (`bodyLarge`, cream): **"Not sure which one this was."**
3. Caption (`bodySmall`, cream 60 percent): **"Pick the note you played."**
4. Up to **3** CandidateRows (top three by score). Tapping commits a manual match: amber flash, then the standard MATCHED → TRANSCRIBING flow with that candidate's meta.
5. Ghost CardActionButton: **"None of these"** → the No-match state.

Rows appear with a 40 ms stagger fade-slide; height snaps once when they render. Sticky (result semantics).

### I. No match (with recovery)

1. Title (`bodyLarge`, amber): **"No confident match"**
2. Body (`bodySmall`, cream 70 percent): **"Replay the note and TACIT listens again from the start."**
3. Actions: solid **"Listen again"**, ghost **"Close"**.

**"Listen again"** re-arms a capture session immediately (15 second window) and returns to Listening with the status **"Ready. Play the note again."** Capture is already running when the user taps play, so nothing is missed. (The mic disclosure in doc 01 explicitly covers this re-arm; the copy and the behavior must never diverge.)

### J. Notices: every message gets a next step

One humanized line (`bodyMedium`, cream; warn variants amber) plus at most one CardActionButton. Raw bracket strings never render. Final copy:

| Situation | Line | Action |
|---|---|---|
| No transcription available (no pack, no cloud) | "Transcription isn't set up yet." | "Finish setup" → opens TACIT at the health card, dismisses |
| Pack downloading, note queued | "Almost ready. The offline pack is at 68 percent. This note will be written the moment it lands." | none |
| Engine warming up | "The transcriber is still warming up." | "Try again" → retries the matched file in place |
| No speech in note | "No speech detected in this note." | none |
| Audio unreadable | "Couldn't read this note's audio." | none |
| Matching error | "Something went wrong while matching." | "Listen again" |
| Capture silent (mic muted or zeros) | warn status "Couldn't hear the note." body "The mic may be muted by the system. Screen share is more reliable." | "Share screen" |
| Mic service failed to start | "The mic couldn't start." | "Share screen" |
| Cloud minutes exhausted (Pro, first occurrence in a month) | "Cloud minutes are used up. This note was read on this phone." | "Add minutes" → opens the top-up sheet in TACIT |

The last row is the visibility rule for the quota flip: the switch from Cloud to on-device is announced once, in the moment, on the card. Never silent. (Wallet mechanics in doc 04.)

## 3. Motion summary

- Enter: fade + scale from 0.96 (spring, damping 0.8) + slight slide down. Exit: ~140 ms fade + scale to 0.97 + slide up; window removal deferred to animation end (350 ms hard fallback). Unchanged.
- Phase changes: outgoing content fades 120 ms; incoming fades 160 ms with an 8 dp upward slide; height snaps at the boundary.
- Matched flash 420 ms; badge spring bounce; COPY and chip flips revert after 1.5 s.

## 4. Tap behavior matrix

| Target | Listening | Matched / Transcribing | Transcript / Summary | Close matches | No match / Notice |
|---|---|---|---|---|---|
| Tap outside card | passes to WhatsApp | passes through | passes through | passes through | passes through |
| Close button | cancel listen + dismiss | dismiss (transcription continues to Library) | dismiss | dismiss | dismiss |
| Swipe up (header, or pane at top) | cancel + dismiss | dismiss | dismiss | dismiss | dismiss |
| Pause the note in WhatsApp | cancel + dismiss | no effect | no effect | no effect | no effect |
| Tab pills | n/a | n/a | switch tab (state preserved) | n/a | n/a |
| Chain toggle | n/a | toggles chain mode | toggles chain mode | n/a | n/a |
| Entity chip tap | n/a | n/a | act per kind; external launch dismisses; amount copies in place | n/a | n/a |
| Entity chip long-press | n/a | n/a | copy full text, "Copied ✓" | n/a | n/a |
| COPY | n/a | n/a | copy visible content, "COPIED ✓" | n/a | n/a |
| "Wrong note?" | n/a | n/a | open candidate picker | n/a | n/a |
| Candidate row | n/a | n/a | n/a | commit match → transcribe | n/a |
| CardActionButton | n/a | n/a | "Set up summaries" deep link | "None of these" | per notice table |
| Mic banner button | request screen share | request screen share | n/a | n/a | request screen share |

## 5. Provenance and Pro on the card

- SourceMark renders on every result: "ON-DEVICE" or cloud icon plus "CLOUD". No plan branding on the card itself; the card sells nothing, it reads. The only commercial copy that can ever appear is the quota notice (2.J) and it leads with what happened, not with the upsell.
- Transcribing captions carry the same provenance before the result lands, so a Pro user always knows which engine is working.

## 6. Demo contract

The onboarding demo (doc 01) and the Home "Watch the demo again" replay drive this card inline via a scripted `OverlayUiState` sequence (DemoOverlayHost). The scripted sequence is part of this card's state contract: listening (1.8 s) → matched flash → transcribing shimmer (1.2 s) → demo transcript → simulated Summary tab with ACTIONS and one phone chip. Preview scenario B (mic banner → six candidates → no match) becomes the QA fixture for states B, H, and I.

## 7. New TacitIcons needed by this doc

Cloud (SourceMark), Ask (used by Home/Search but drawn once), Chain (badge and reader), Pause (reader player; core Material has no Pause). Drawn in the existing 1.6 to 2 px round-cap stroke style.

## 8. Change ledger (one line each)

1. Outside taps never cancel; swipe-up dismiss added; the close rules become uniform.
2. Candidates render as a 3-row picker; the state model carried a list the UI threw away.
3. "Wrong note?" affordance on confident matches; wrong-but-assured transcripts finally have recourse.
4. No-match and every notice gained one recovery action; text-only advice was a dead end.
5. "Set up summaries" and "Finish setup" are real deep links; the old copy pointed at screens it could not open.
6. Mic banner explains the consequence, not the mechanism.
7. Pause-on-match announces itself; default stays ON.
8. Provenance (SourceMark plus transcribing captions) everywhere; cloud and on-device were indistinguishable.
9. Quota exhaustion is announced on the card once per month; the engine flip is never silent.
10. Chain info binds at match time; tab and summary state live in card state; the regeneration tax is gone.
11. Chip long-press copy, intent fallback to copy, multi-currency amounts.
12. Long-note expectation caption on-device.

### Critical files (implementation reference)

- `app/src/main/java/com/example/antiwispr/ui/overlay/OverlayCard.kt`, `OverlayUiState.kt`
- `app/src/main/java/com/example/antiwispr/OverlayController.kt` (frozen API; state additions only)
- `app/src/main/java/com/example/antiwispr/Orchestrator.kt` (listen re-arm, candidate commit)
- `app/src/main/java/com/example/antiwispr/ui/components/EntityChips.kt`
