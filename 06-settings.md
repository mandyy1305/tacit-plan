# 06 · Settings

Scope: the fully restructured Settings screen, the download manager for both packs, toggle persistence fixes, the Privacy section, About, and the gated Developer section. Components: ToggleRow, LinkRow, PickerRow, SectionHeader, InkDivider, ProgressCapsule, OptionPickerSheet. Engineering fix that underpins everything: **ToggleRow must observe its backing state** (today a `remember` seed goes stale and switches drift from reality).

Navigation context (final route map lives here since Settings owns most new routes): `settings`, `settings/privacy`, `settings/disclosure`, `settings/licenses`, `account` (doc 05), `paywall?source=` (doc 04), `log` (gated). Navigation stays a hub-stack with Home as hub; **no bottom nav**. Rationale: the primary surface is the overlay inside WhatsApp; the app is opened for short single-purpose visits (find a note, read one, change a setting), a dive-and-return pattern, not a pivot-between-peers pattern. Bottom nav would advertise four always-on destinations to someone who opens the app twice a week and would fight the editorial, journal-like brand. Push transitions stay the existing fade plus slide; predictive back enabled app-wide (doc 09).

## 1. Section order (final)

1. Master switch (hero card, no header)
2. ACCOUNT
3. TRANSCRIPTION
4. SUMMARIES
5. BEHAVIOUR
6. PRIVACY
7. ABOUT
8. DEVELOPER (gated)

## 2. Master switch (hero card)

A card, not a plain row: Fraunces title plus Switch.
- On: **"TACIT is on."** · **"Reading voice notes when they play in WhatsApp."**
- Off: **"TACIT is off."** · **"Not listening, not matching, no floating card. Your library and search still work."**
Persisted (already is). Flipping animates a title cross-fade only.

## 3. ACCOUNT

- **Signed out:** pitch card: title **"Back up your library."**, body **"Sign in with Google to keep transcripts safe and use TACIT Cloud: sharper accuracy, 23 Indian languages, cloud summaries and Ask."** Primary **"Continue with Google"**. Ghost link **"See what Pro adds"** → paywall(source=settings). Sign-in failures are friendly, never raw exceptions: **"Couldn't sign in. Check that a Google account is set up on this phone, then try again."** / offline: **"You're offline. Connect and try again."**
- **Signed in:** one LinkRow → the Account screen (doc 05): title is the email, subtitle is the plan state line. Everything else (plan, meters, sync controls, export, deletion, sign out) lives on the Account screen. **Change:** the Account section stops being a junk drawer; Manage subscription exists in exactly one place.
- There is no "cloud isn't configured" state in production; if a build genuinely lacks configuration the section is hidden entirely.

## 4. TRANSCRIPTION

- **Row 1 · "Offline transcription"** (the pack manager; download UX in §8). Subtitle by state:
  - not downloaded: **"Not downloaded · 360 MB · works without internet"** + ghost **"Download"**
  - downloading: ProgressCapsule **"Downloading · 212 of 360 MB"** + **"Pause"** / **"Cancel"**
  - paused: **"Paused · 212 of 360 MB"** + **"Resume"** / **"Remove"**
  - waiting: **"Waiting for Wi-Fi · 212 of 360 MB"** + **"Use mobile data"** / **"Cancel"**
  - ready: **"On this phone · 360 MB"** + **"Delete"** (re-download offered inside the delete dialog, reducing button clutter)
  - failed: **"Download interrupted. It resumes from where it stopped."** + **"Resume"**
- **Row 2 · ToggleRow "Transcribe with TACIT Cloud"** · **"Sharper accuracy in 23 Indian languages. Notes are sent securely, transcribed, then discarded. Uses your cloud minutes."** Entitled users only. Free users see the row with a PRO tag instead of a switch; tap → paywall. **Decision:** locked rows stay visible as a preview of what Pro buys, never as an error.
- **Row 3 · PickerRow "Output style"** · current value (default **"Romanised"**). Sheet options with rewritten descriptions: Romanised (**"Your language in English letters, Hinglish style."**), Native script (**"The language's own script, like Devanagari for Hindi."**), Translate to English (**"Everything rendered as English text."**), Word-for-word (**"Keeps fillers and repetitions exactly as spoken."**), Code-mixed (**"Mixed-language notes keep each language's script."**). Free users: value greyed with PRO tag, tap → paywall.
- **Row 4 · PickerRow "Spoken language"** · **"Auto-detect"** plus the 23 languages (unchanged list). Same lock treatment. Caption under rows 3 and 4: **"Applies to TACIT Cloud transcription."** (On-device transcription auto-detects; nothing today controls it, and the caption stops the pickers from over-promising.)
- **Row 5 · LinkRow "Catch up on older notes"** · idle: **"Transcribe a recent period so it shows in search and your library."** · running: **"Working through your notes · 3 of 12"** + ProgressCapsule + **"Cancel"**. Opens the Catch up sheet (full spec incl. minutes, upload estimates, and the 180-day PRO row in doc 04 §8). Terminal states: **"Caught up: 12 notes transcribed."** / **"Caught up: 10 done, 2 failed."** / **"Stopped at 4 of 12."**, mirrored in the progress notification when the user leaves the screen.

## 5. SUMMARIES

- **Row 1 · "Offline summaries"** pack manager, identical state machine with 1.6 GB figures, plus the **RAM gate**: on devices below the memory threshold (target: less than 6 GB RAM or below a device allowlist), the row subtitle reads **"This phone is better served by TACIT Cloud summaries."** and the Download action demotes to a text link **"Download anyway"** behind a confirm sheet: **"On this phone, the 1.6 GB summary pack may run slowly or fail under memory pressure. TACIT Cloud handles summaries without the download."** Rationale: the India-first market is dominated by 3 to 4 GB devices where a 1.5B-parameter model OOMs or crawls; selling a broken download is worse than gating it.
- **Row 2 · ToggleRow "Summarize with TACIT Cloud"** · **"Sharper briefs and action points. Also powers Ask."** (The subtitle finally names Ask; the coupling was hidden.) PRO-tag lock for free users.
- **Row 3 · PickerRow "Ask answers"** · **"English"** (**"Answers in clear English, whatever language the notes are in."**) or **"Match my question"** (**"Hinglish question, Hinglish answer. Same for any language."**).
- Section caption: **"Each note becomes a short brief with action points."** (The old "entirely on this phone" claim moves to the Privacy screen where it can be stated per-path honestly.)

## 6. BEHAVIOUR

All rows become **persisted preferences**. **Change:** today `orchestrationEnabled`, `pauseOnMatch`, and `micFallbackEnabled` reset on every process restart; a paying user's choices must stick. Defaults keep current values.

- ToggleRow **"Transcribe automatically"** · **"Read every voice note as it plays."** (default on; when off, Home shows the `Auto-read · off` pill, doc 03 §1.2)
- ToggleRow **"Pause the note once identified"** · **"Pauses WhatsApp playback so you can read instead of listen."** (default on)
- ToggleRow **"Microphone fallback"** · **"When Precision listening is off, listen through the mic. Less accurate."** (default on)
- ToggleRow **"Session reminder"** · **"One quiet nudge when a note had to use the mic and Precision listening was off."** (default on for Pro, off for free; max one per week; channel `tacit_alerts`)
- ToggleRow **"Alert me if reading breaks"** · **"A rare notification when a permission or a pack stops working."** (default off; requesting notifications on first enable)

## 7. PRIVACY

- LinkRow **"What leaves this phone"** · **"Exactly what each feature sends, and what never moves."** → `settings/privacy`, an editorial page with a per-feature table:
  - Transcription (offline pack): **"Nothing leaves. Audio and words stay here."**
  - TACIT Cloud transcription: **"The voice note file is sent securely, transcribed, and discarded. The transcript is stored in your backup."**
  - Summaries and Ask (offline): **"Nothing leaves."**
  - TACIT Cloud summaries and Ask: **"The transcript text (not audio) is sent securely to generate the brief or answer."**
  - Backup: **"With Pro, transcripts sync to your account so any signed-in phone can read them."**
  - Play detection: **"TACIT reads the voice note bubble in WhatsApp on this screen only. Never uploaded."**
  - Listening (mic or Precision): **"A few seconds of audio are matched on this phone and immediately discarded."**
- LinkRow **"How TACIT reads WhatsApp"** · **"The accessibility connection, explained."** → `settings/disclosure` (the exact onboarding disclosure screen; when the service is already on, the consent buttons are replaced by a single **"Done"**).
- LinkRow **"Privacy policy"** (opens browser; URL pending the domain decision, doc 09 §5).
- LinkRow **"Delete all transcripts on this phone"** · **"Clears your local library. Voice notes in WhatsApp are untouched."** Confirm: title **"Delete all transcripts?"**, body **"Your local library is cleared. Anything backed up to TACIT Cloud stays until you delete it from your account. Voice notes in WhatsApp are untouched."**, buttons **"Delete all"** (error) / **"Cancel"**, then snackbar **"Library cleared."**

## 8. The download manager (both packs)

- **Start:** tapping Download opens a confirm sheet: title **"Offline transcription"** (or **"Offline summaries"**), body **"A one-time download of 360 MB. It installs to this phone and works without internet."** On Wi-Fi: primary **"Download now"**. On metered data: amber caution **"You're on mobile data. This is a 360 MB download."** with primary **"Wait for Wi-Fi"** (queues) and ghost **"Use mobile data"**.
- **Running:** ProgressCapsule with MB counts and percentage, **"Pause"** / **"Cancel"**; a silent progress notification mirrors it so leaving the app never loses visibility.
- **Resume:** HTTP range requests; pause, app death, or network drop keeps the partial file; reconnecting on unmetered auto-resumes queued downloads. Copy never threatens a restart from zero. **Change:** today a dropped connection restarts the whole file.
- **Failure:** **"Download interrupted. It resumes from where it stopped."** + **"Resume"**; after three consecutive failures: **"Having trouble downloading. Check your connection and try again."** Storage full: **"Not enough space. Free up {n} MB and resume."**
- **Delete dialogs:** transcription pack: **"Frees 360 MB. With Pro, transcription continues through TACIT Cloud; without it, transcription stops until you download again."** Summaries pack: same pattern with 1.6 GB. Free users: **"Frees 360 MB. Notes cannot be transcribed until you download it again."** Each dialog offers **"Delete"**, **"Re-download"**, **"Cancel"**.
- Onboarding (doc 01 W2) reuses this exact flow and copy.

## 9. ABOUT

- Row **"Version"** · value **"1.0 (1)"**. Seven taps within 3 seconds unlocks Developer options: snackbar **"Developer options unlocked."**
- LinkRow **"Open-source licenses"** → `settings/licenses`.
- LinkRow **"Contact support"** (prefilled mail composer; subject carries app and Android version, never logs).
- LinkRow **"Rate TACIT"** · **"Takes a minute, means a lot."** (in-app review API, Play listing fallback).
- Footer (centered, `labelMedium`): **"TACIT · Every voice note, read."** **Change:** the "whisper-small · sherpa-onnx" footer dies.

## 10. DEVELOPER (gated)

Visible always in debug builds; in release only after the 7-tap unlock, re-lockable via its own last row. Rows: **"Diagnostic mode"** (default OFF in release, session-scoped) · **"Pause on play tap"** · **"Preview overlay card"** · **"Voice notes folder report"** · **"Rebuild index"** · **"Open log"** (→ `log`) · **"Server URL"** (debug builds only, caption "Debug builds only.") · **"Hide developer options"**. **Change:** normal users can no longer reach the log viewer, node-tree dumping, or any developer surface.

## 11. Change ledger

1. Master switch becomes a hero card with honest on and off states.
2. Account collapses to a doorway; all account matter lives on the Account screen.
3. Pack rows speak product language with a full download manager (pause, resume, Wi-Fi guard, metered confirm, storage-full state).
4. The summaries pack is RAM-gated on low-memory devices with Cloud recommended instead.
5. Cloud rows lock with PRO tags as previews, never errors; the pickers state their cloud-only scope.
6. Behaviour toggles persist; two new alert toggles (session reminder, break alerts) with strict caps.
7. A real Privacy section: per-feature data table, revisitable disclosure, local wipe.
8. About with support, licenses, review; Developer gated behind 7 taps.
9. Catch up renamed and quota-aware, with progress that survives leaving the screen.

### Critical files (implementation reference)

- `app/src/main/java/com/example/antiwispr/ui/settings/SettingsScreen.kt` (full restructure)
- `app/src/main/java/com/example/antiwispr/Toggles.kt` (persistence for behaviour toggles)
- `app/src/main/java/com/example/antiwispr/Summarizer.kt`, `WhisperTranscriber.kt` (download manager: range resume, pause, Wi-Fi queue)
- `app/src/main/java/com/example/antiwispr/Backfill.kt` (Catch up estimates: minutes, upload MB)
- `app/src/main/java/com/example/antiwispr/ui/AppRoot.kt` (new routes)
