# 01 · Onboarding, Trust, and Permissions

Scope: everything from the Play Store listing click to the first successful transcript, every consent surface, and every recovery path when access breaks later. Where this changes something that exists today, the delta is marked **Change:** with a one-line why.

Component names (TacitButton, GhostButton, StatusPill, ProgressCapsule, SectionHeader, OptionPickerSheet, step dots) refer to the existing Editorial Ink components. Glossary terms (Offline transcription pack, Catch up, Library, TACIT Pro, TACIT Cloud) are binding per `README.md`.

## 0. One definition of ready: the SetupHealth model

Today there are two conflicting definitions of done (Home's checklist accepts an empty library; the onboarding Index step demands at least one note). This design replaces both with one model, computed in one place and consumed by onboarding, Home, notifications, and the overlay.

**Core grants** (the four things TACIT cannot work without):
`audioAccess` (voice-note media permission), `overlay` (draw over other apps), `playDetection` (accessibility service enabled), `mic` (microphone permission; required even for Precision listening because Android needs it to open any capture stream).

**Readiness** (things that take time but are not grants):
`engineReady` = offline transcription pack installed OR (plan is trial, Pro, or founder AND cloud transcription on AND cloud reachable at last check). `libraryReady` = sound-signature index built once, empty allowed.

**SetupHealth.state**, priority ordered:
1. **OFF**: master switch off.
2. **NEEDS_SETUP**: any core grant missing.
3. **ATTENTION**: grants fine, but something broke (pack missing with no cloud, cloud-only and unreachable or unentitled, detection degraded, WhatsApp missing).
4. **GETTING_READY**: grants fine, a download or the first index build in flight.
5. **READY**: everything satisfied.

**Change:** an empty library counts as ready (READY with a "waiting for your first note" flavor). Why: a user with zero notes must never be told "Almost there" forever.

**Change:** `engineReady` is entitlement-aware, not merely signed-in-aware. A signed-in free user with no pack and no Pro plan is ATTENTION ("Cloud reading needs Pro"), never READY. Why: today "signed in" is treated as "can transcribe", which becomes a lie the moment entitlements exist.

**Change:** a persisted `onboardingDone` flag flips true at the Done screen; from then on the app always starts on Home, and Home's health card owns every incomplete or broken state. Why: a permission revoked months later must never dump the user back into first-run onboarding.

## 1. The first-run flow

```
W1 Welcome (live demo)      no asks, show the product
W2 Choose your engine       the fork: TACIT Cloud trial / this phone
W3 Your voice notes         READ_MEDIA_AUDIO runtime dialog
W4 The floating card        overlay permission
W5 Noticing the play        accessibility PROMINENT DISCLOSURE, then settings guide
W6 Hearing the note         microphone PROMINENT DISCLOSURE, then runtime dialog
W7 Your library             index prep (usually already done in background)
W8 Ready                    done + the try-it-now moment
```

Global rules:
- Notifications are not a first-run step; they are asked contextually (section 4.5). The 1.6 GB Offline summaries pack is not a first-run step either; its doorway is contextual (section 5.3). **Change:** two screens of friction removed; each permission gets a real moment later.
- Step dots on W3 to W7. Back chevron on W2 to W7; W1 back exits; W8 back disabled. Auto-skip satisfied steps; keep the existing 650 ms check-then-advance beat and the fade-plus-slide transition.
- **Skip is always present.** Every ask screen carries a "Not now" ghost with a consequence dialog; skipping never dead-ends, it lands as a NEEDS_SETUP row on Home.
- Process death mid-flow: resume at the first unsatisfied step; the W2 choice persists immediately.
- **The download ribbon** (new element): once a pack download starts, a slim card (surfaceContainerHigh, 16 dp radius) pins above the bottom action area of every later step and on Home: download icon, label `Offline transcription · 42%` over a ProgressCapsule. Variants: `waiting for Wi-Fi`, `paused, tap to retry`. **Change:** the 360 MB download no longer blocks the free path; it runs behind the rest of onboarding.

### W1: Welcome (show the product before asking for anything)

Top to bottom: wordmark **"TACIT."**, headline **"Every voice note, read."**, then **the live demo**: a framed espresso stage containing the real OverlayCard composable at about 88 percent scale, rendered inline in the activity (no system window, so no permission needed), driven by the promoted OverlayPreviewDriver script. It auto-plays once, about nine seconds: listening equalizer (1.8 s), amber flash plus check, "MATCHED · 30 Jun · 0:42" (1 s), transcribing shimmer (1.2 s), then the demo transcript fades in:

> "Haan bhai, kal milte hain office ke baad. I'll bring the documents you asked for: the lease agreement and both ID proofs. Agar time mile toh banker ko call kar lena before five."

Then a simulated tap opens Summary: brief, two ACTIONS bullets, and a phone entity chip. (Demo script text is founder-approvable; it sets the first impression of quality.)

- Caption under the stage: **"This card appears right over your chat."** Ghost: **"Play it again."**
- Body: **"TACIT reads WhatsApp voice notes while they play. The words float over the chat, in the sender's own mix of languages."**
- Privacy line (shield icon): **"Made to stay private. Notes can be read on this phone alone."**
- Primary: **"Set up TACIT"**. Footer link: **"Privacy policy"**.

**Change:** Welcome was text plus a Begin button; it now hosts the demo (DemoOverlayHost driving a scripted OverlayUiState sequence; no OverlayController API change, no real overlay window). The demo's scripted states become part of the overlay state contract so this and doc 02 never fork the preview driver.

### W2: Choose your engine (the fork)

Overline **"HOW TACIT READS"** · Headline **"Choose how notes become words."** · Body **"Both read every note. You can switch anytime in Settings."**

Two selectable cards (unselected: surfaceContainerLow with hairline; selected: primaryContainer wash, amber outline). **No card is preselected.** The primary button stays disabled ("Choose one") until a card is tapped. **Change from the source spec:** no preselected trial; a preselected paid path on the first choice screen reads as a dark pattern for a trust-first brand.

**Card A: TACIT Cloud** (cloud icon; corner pill: "FREE TRIAL")
- **"The sharpest accuracy, in 23 Indian languages."**
- **"Choose how words are written: Hinglish, native script, or English."**
- **"Backup and sync across your devices."**
- **"Free for 7 days or 25 notes. Then TACIT Pro, Rs 129/month, cancel anytime."**

**Card B: Only on this phone** (device icon)
- **"Free forever. Nothing ever leaves this phone."**
- **"A one-time download (360 MB)."**
- **"Works without internet once installed."**

Primary button by selection: **"Continue with Google"** (A) or **"Get the offline pack · 360 MB"** (B). Ghost: **"Decide later"** (proceeds; the engine choice becomes a Home row "Choose how TACIT reads").

Taps and states:
- **Continue with Google** → Credential Manager sheet. The trial is granted server-side by this explicit tap (never merely by signing in; signing in elsewhere, for restore or deletion, must not burn the trial). Success: inline check **"Signed in · trial until {12 Jul}"**, 650 ms, advance. Cancel: silent return. No Google account: **"No Google account on this phone. Add one in your phone's settings, or continue on this phone alone."** Network failure: **"Couldn't reach TACIT Cloud. Check your connection and try again."** with **"Try again"**.
- **Get the offline pack** → on Wi-Fi: download starts, advance. On cellular: confirm sheet, title **"Download over mobile data?"**, body **"A one-time 360 MB download. On mobile data this can use a large part of your pack."**, buttons **"Wait for Wi-Fi"** / **"Use mobile data"**.

**Change:** this fork replaces the blocking Model step and the Settings-buried sign-in. Why: the 360 MB download blocked the free path, and Cloud had no first-run doorway.

### W3: Your voice notes (READ_MEDIA_AUDIO)

Overline **"PERMISSIONS"** · Headline **"Find your voice notes."**
Body: **"Voice notes live in your phone's media storage. TACIT reads audio files there to recognise which note is playing and to build your library. It reads voice notes only: never photos, chats, or documents."**

Primary: **"Allow audio access"** → system runtime dialog. Version-aware caption:
- Android 13+: **"Android will ask about music and audio. Choose Allow."**
- Android 11 and 12: **"Android will ask about photos and media. That is the system's name for this storage; TACIT reads voice notes only. Choose Allow."**

On grant: the sound-signature index build starts silently in the background, so W7 is usually already finished by the time the user gets there.

**Change:** replaces the all-files system-settings toggle (MANAGE_EXTERNAL_STORAGE leaves the release manifest). Why: Play's permitted-use list does not cover this app, and WhatsApp voice notes live under Android/media, which is media-scanned and readable with the audio permission. Migration details in section 3.

### W4: The floating card (overlay permission)

Headline **"Words, right over the chat."**
Body: **"The card you saw in the demo is drawn over WhatsApp. Android calls this display over other apps. TACIT draws only that one card, only while a note is being read."**

Primary: **"Allow the floating card"** → system overlay permission screen. Steps card: **"1. Find TACIT in the list"** · **"2. Turn on Allow display over other apps"** · **"3. Come back, TACIT notices on its own"**.
Return without grant: **"Not turned on yet. The card can't appear without it."** + **"Open settings again"**.

### W5: Noticing the play (accessibility prominent disclosure)

This screen is the Play-required in-app prominent disclosure: full screen, shown before any redirect to system settings, affirmative consent, consent timestamp persisted. It reappears (re-consent variant) before every later redirect to Accessibility settings.

Overline **"PERMISSIONS · ACCESSIBILITY"** · Headline **"Notice the moment you press play."**

Disclosure body, exact copy (this text is the policy artifact, do not shorten):

> **TACIT uses an Android accessibility service to know when a voice note starts playing.**
>
> **What it reads.** Inside WhatsApp only: the parts of the screen that belong to voice note messages. That is the play button you tap, the note's length and time stamp, and the sender's name shown on that message. It does not read your typed messages, your other chats' text, other apps, or anything you type.
>
> **Why it reads this.** So TACIT can start reading the exact note you played, and label the transcript with the sender and time.
>
> **What is kept.** The sender's name and the note's time are saved with your transcript on this phone, and in your backup if you use TACIT Cloud. Everything else TACIT sees on screen is processed in the moment and never stored, collected, or shared.

Reassurance line (shield icon): **"This service is limited to WhatsApp. TACIT cannot see any other app."**

- Primary: **"I agree, continue"** → consent recorded, screen swaps to the guide sub-state: headline **"Turn on TACIT."**, steps **"1. Under Installed apps, tap TACIT"** · **"2. Turn on Use TACIT"** · **"3. Tap Allow on Android's confirmation"**, primary **"Open Accessibility settings"**. Return with service on: check, advance. Not on: **"Not on yet. TACIT can't notice the play tap without it."** + **"Open settings again"**. Help link **"Toggle greyed out?"** → sheet explaining Android's Restricted setting flow (App info → three dots → Allow restricted settings).
- Ghost: **"Not now"** → dialog **"Skip play detection?"**, body **"Without it, TACIT can't begin on its own when a note plays. You can turn it on later from Home."**, buttons **"Go back"** / **"Skip anyway"**.

Companion changes shipped with this screen:
- The system-settings service description becomes: **"TACIT reads the on-screen details of WhatsApp voice notes (the play control, length, time, and sender) to transcribe the note you play. It reads nothing else, and only inside WhatsApp."** **Change:** the current string claims a sideloaded app where nothing leaves the phone, which conflicts with Cloud.
- `isAccessibilityTool` stays unset (policy for non-accessibility use).
- Diagnostic node-tree dumping defaults OFF in production. **Change:** the disclosure promises no storage of screen content; a default-on tree dump breaks that promise.

### W6: Hearing the note (microphone prominent disclosure)

Same disclosure pattern (background microphone capture).

Headline **"Hear the note as it plays."**

Disclosure body, exact copy:

> **When you play a voice note, TACIT listens for a few seconds to recognise which note it is.**
>
> **When it listens.** Only after you press play on a voice note, or when you ask TACIT to listen again, and never at any other time. While it listens in the background, Android shows its microphone indicator and TACIT posts a quiet notice.
>
> **What happens to the sound.** Recognition uses a short sound signature, not a recording. The captured sound is discarded within seconds and never stored or uploaded.
>
> **A cleaner way to hear.** From Home you can start Precision listening, which lets TACIT hear the phone's own audio directly instead of through the microphone. Same privacy, sharper hearing. The microphone permission is needed for both.

(The "when you ask TACIT to listen again" clause covers the overlay's Listen again recovery action in doc 02; the disclosure and the behavior must never diverge.)

- Primary: **"I agree, allow microphone"** → records consent, fires the RECORD_AUDIO dialog.
- Ghost: **"Not now"** → dialog **"Skip the microphone?"**, body **"TACIT will detect the play but won't be able to hear the note, so nothing gets read. You can allow it later from Home."**
- Denied once: errorContainer card **"TACIT can't hear notes without this. It listens only while a note plays, never in the background of your day."** + **"Try again"**. Denied permanently: **"Open app settings"** + steps card (Permissions → Microphone → Allow while using the app).

### W7: Your library (index preparation)

Usually auto-skips (indexing started at W3). If still building: headline **"Learning your notes."**, body **"TACIT makes a small sound signature of each note so it can recognise them instantly. Signatures never leave this phone."**, ProgressCapsule **"Reading your library… 240 of 612"**, ghost **"Continue in the background"**.

Empty result: **"No voice notes on this phone yet. Your library fills up on its own once notes arrive."** + **"Continue"**. Suspicious-empty (WhatsApp installed, permission granted, zero audio resolves): ghost **"Expected notes here?"** → recovery sheet (section 3.5).

**Change:** the step no longer demands a nonzero count and always offers a way forward.

### W8: Ready (done, and the first 60 seconds)

1. Check-in-ring badge (existing spring).
2. Headline **"Every voice note, read."**
3. Body: **"Open WhatsApp and play any voice note. The words appear on their own, right over the chat."**
4. Conditional status card:
   - Pack downloading: **"The offline pack is still arriving · 68%. TACIT will recognise notes now, and start writing them the moment it lands."**
   - Waiting for Wi-Fi: **"The offline pack is waiting for Wi-Fi. Reading begins once it arrives."** Ghost **"Use mobile data"**.
   - Cloud path: **"TACIT Cloud is on. Your trial runs until {12 Jul} or 25 notes, whichever comes first."**
   - Steps skipped: Attention row **"Play detection is off. TACIT can't start on its own yet."** Ghost **"Fix it now"**.
5. Primary: **"Open WhatsApp"** (if WhatsApp missing, replaced by the ghost). Ghost: **"Take me home"** (clears back stack, existing behavior).

**The ready hint** (one-shot): the first time WhatsApp foregrounds after setup, the overlay shows its notice state once: **"Ready. Play any voice note and the words appear here."** Auto-fades after six seconds; dismissable by the close button only (tap-away rules do not apply to this hint). Persisted flag, never repeats.

If a note is played before the pack lands: the overlay matches as normal, then: **"Almost ready. The offline pack is at 68 percent. This note will be written the moment it lands."** The note queues and auto-transcribes when ready, so the promise is kept.

## 2. The prominent disclosures as Play policy artifacts

- **In-app disclosures**: W5 and W6 above; re-consent variants before every later settings redirect.
- **Play Console declaration** (paste-ready):

> TACIT uses the AccessibilityService API for a single, user-facing core feature: transcribing the WhatsApp voice note a user chooses to play. The service is bound to com.whatsapp only. It observes the on-screen elements of voice note messages (the play control the user taps, note duration, timestamp, and sender label) solely to (1) detect that the user pressed play and (2) label the resulting transcript. It does not read message text, does not operate in any other app, does not collect or share screen content, and stores only the sender name and note time alongside the user's own transcript. A prominent in-app disclosure describing this data use is shown, and affirmative consent collected, before the user is directed to enable the service. The app is not an accessibility tool.

- **The declaration video** (one continuous ~45 s capture, light theme): (1) TACIT opens to W5, disclosure fully visible, 3 to 4 s of stillness to read it; (2) tap "I agree, continue", guide appears, tap "Open Accessibility settings"; (3) enable Use TACIT, tap Allow; (4) back in TACIT the step checks and advances; (5) open WhatsApp, play a note, the card appears and the transcript renders (the benefit beat reviewers look for). A parallel 20 s clip of W6 through the mic dialog and a background capture (mic indicator plus notification shade visible) stays ready for the microphone declaration.
- Foreground-service and download notification copy is owned by doc 09 (channels `tacit_session`, `tacit_mic`, `tacit_progress`, `tacit_alerts`, `tacit_digest`). The rule that matters here: notification copy must restate the disclosure language, never contradict it, and "feasibility skeleton" and "Antiwispr" die.

## 3. The voice-note access migration

- **Manifest:** remove MANAGE_EXTERNAL_STORAGE from release; declare READ_MEDIA_AUDIO (API 33+) and READ_EXTERNAL_STORAGE maxSdkVersion 32 (minSdk is 30). File discovery moves to MediaStore-backed resolution of WhatsApp's voice-note folders with direct reads of resolved media files.
- **Deny once:** errorContainer card **"Without this, TACIT can't see any voice notes, so nothing can be read or searched. Audio files are read on this phone; nothing is uploaded unless you choose TACIT Cloud."** + **"Try again"**.
- **Deny twice (permanently denied):** button **"Open app settings"**, steps card **"1. Tap Permissions"** · **"2. Music and audio"** (11/12: **"Files and media"**) · **"3. Choose Allow"**. Re-check on return. Same component states serve the Home recovery row.
- **Suspicious-empty recovery sheet** (W7 and Home): title **"Can't see your notes?"**, body **"TACIT looks in WhatsApp's voice note folders. If notes exist but none appear: restart the phone (Android sometimes indexes new folders lazily), then tap Check again."**, primary **"Check again"**. Only after a failed re-check, ghost **"Allow full file access"** → the legacy all-files screen, explained: **"A rare Android setup needs broader file access. TACIT still reads only voice notes."** Whether MANAGE_EXTERNAL_STORAGE ships in the manifest at all is an open decision; the recommendation is to remove it from release builds and point this escape hatch at a support article instead, pending a device-lab pass. (Shipping the permission invites Play review friction.)
- **Existing sideload users:** if all-files is already granted, keep working, never ask again.

## 4. Setup health after onboarding

### 4.1 The Home health card

Renders exactly one of five states from SetupHealth; it is the only place "ready" is asserted. Full Home layout in doc 03; the states:

- **READY**: headline **"Listening for voice notes."**, body **"Play one in WhatsApp. The words appear right there."** Pills: `Detection` (Ok, tappable → health sheet), `Transcription · on phone` or `Transcription · Cloud` (Ok), `{n} notes` (Ok; empty flavor `Waiting for your first note`, Off dot). **Change:** the honest Transcription pill replaces the hardcoded "Whisper" pill.
- **GETTING_READY**: headline **"Nearly ready."**, rows with ProgressCapsules: `Offline transcription · 68%`, `Learning your notes · 240 of 612`, `waiting for Wi-Fi` variant with ghost **"Use mobile data"**.
- **NEEDS_SETUP**: headline **"Almost there."** One row per missing grant (red dot, label, one-line consequence, ghost **"Fix"**): **"Voice note access"** ("No notes can be seen."), **"The floating card"** ("Words have nowhere to appear."), **"Play detection"** ("TACIT can't notice the play tap."), **"Microphone"** ("TACIT can't hear the note."). Primary **"Finish setup"** jumps to the first missing step's screen, not the whole onboarding.
- **ATTENTION**: rows per section 4.2 and 4.3.
- **OFF**: **"TACIT is off."** · **"No listening, matching, or floating card. Search and Library still work."** Primary **"Turn TACIT on"**.

### 4.2 Revocation recovery flows

Each is an Attention row with a Fix that reuses the matching onboarding screen (re-consent variants included):
- **Play detection revoked**: "Android turned the service off. Notes can't start reading on their own." Fix → W5 re-consent variant (**"Turn play detection back on."**, same disclosure, mandatory before the settings redirect).
- **Floating card blocked**: "Android withdrew display over other apps." Fix → W4 variant. Runtime change: when a play is detected and the overlay cannot draw, the failure is recorded to SetupHealth immediately. **Change:** today updates are dropped silently into the log; the user taps play, nothing appears, and the app knows but never says.
- **Voice note access revoked** and **Microphone revoked**: same pattern via W3/W6 variants.
- **Offline pack missing** (deleted, storage cleared) with no Cloud: Fix → sheet **"Re-download the offline pack?"** ("A one-time 360 MB download. Notes queued meanwhile are read once it lands.").
- **Cloud-only and unreachable**: "New notes wait until you're back online. For offline reading, add the offline pack." Ghosts **"Retry"** / **"Get the pack · 360 MB"**.
- **Signed-in free, no pack, no plan**: **"Cloud reading needs Pro"** · "Start the trial or add the offline pack to keep reading." Ghosts **"See TACIT Pro"** / **"Get the pack · 360 MB"**.
- **WhatsApp missing**: "TACIT will be ready the moment it is." No Fix.
- **WhatsApp Business detected, standard WhatsApp absent**: **"TACIT reads the standard WhatsApp app for now."** One line, no Fix; W4B support sits on the roadmap (doc 11).

### 4.3 Detection degradation and the OEM keep-alive

DetectionHealth already knows when WhatsApp's control id disappears or the structural fallback engages; today that is buried in a developer log. User-facing levels:
- **Fallback in use** (still working): **"WhatsApp changed something"** · "TACIT switched to its backup detection. Everything still works; an update on our side will restore full speed." Ghost **"Run a check"**.
- **Detection likely broken**: **"Play detection may have stopped"** · "A WhatsApp update may have moved the play button." Ghost **"Run a check"**.
- **WhatsApp display language unsupported** (classification confidence low in a non-English locale): **"WhatsApp is in a language TACIT doesn't fully understand yet"** · "Detection may be less reliable until an update." (Engineering note: play/pause classification must move off English contentDescription strings to localized string tables plus the structural signal; India-first means Hindi, Tamil, Marathi WhatsApp locales are the norm, not the edge.)

**Run a check** (bottom sheet diagnostic): body **"Open WhatsApp and play any voice note in the next two minutes. TACIT will report what it saw."**, primary **"Open WhatsApp"**, persistent `Checking…` pill on Home. Results: **"All good. Detection and hearing both work."** / **"TACIT saw the play but couldn't hear it. Check the microphone row above, or start Precision listening for direct audio."** / **"TACIT didn't notice the play. This usually follows a WhatsApp update; an app update fixes it. Meanwhile, older transcripts, Search, and Catch up still work."** with ghost **"Send a report"** (user-initiated share sheet with the diagnostic log; nothing sends automatically).

**OEM keep-alive card** (new; the number one India reliability failure): on Xiaomi, Oppo, Vivo, Realme and similar ROMs, after setup completes, Home shows a one-time card: **"Keep TACIT running"** · **"{Brand} phones stop background apps to save battery, which can switch play detection off. Allow TACIT to auto-start and exempt it from battery optimisation."** Primary **"Open battery settings"** (per-OEM deep link where known, App info fallback). If the accessibility service drops twice within a week, the ATTENTION row escalates and names the phone: **"{Brand}'s battery saver keeps turning play detection off. The battery settings link below usually fixes it for good."**

### 4.4 Trust surfaces that persist

- **Settings → Privacy** screen: restates, in the disclosure language, what is read, what is stored, what leaves the phone and only when; links to the privacy policy and to account deletion. The accessibility disclosure is re-readable here.
- **Account deletion** (Play requirement): in-app flow specified in doc 05; a matching web deletion page is linked from the Play listing.
- **Sign out confirm** (today silent): body **"Your transcripts stay on this phone. Backup and TACIT Cloud reading pause until you sign in again."** If no offline pack is installed, the dialog adds: **"Without the offline pack, new notes can't be read until you sign in or download it."**

### 4.5 Contextual notification asks

POST_NOTIFICATIONS is requested only when a notification is about to matter:
1. First Precision listening start (the session notice is about to appear): pre-line under the button: **"Android will ask to allow notifications so the session notice can appear."**
2. Active pack download when leaving the app (one-time card): **"Want a heads-up when the pack lands?"** Ghost **"Notify me"**.
3. Turning on health alerts (Settings → Behaviour): **"Alert me if reading breaks"** · "A rare notification when a permission or the pack stops working." Default off.

Health-alert notifications: at most one per issue per week, auto-cancelled when resolved, deep-link to Home. Copy table in doc 09.

## 5. First-session aha and the doorways that moved out of first-run

### 5.1 The 60-second path

1. W8 **"Open WhatsApp"** launches WhatsApp (no chat deep link; none is reliable).
2. The one-shot overlay ready hint appears on WhatsApp's first foreground.
3. The user plays any note; the pipeline takes over (queued-note notice keeps the promise if the pack is mid-download).
4. Zero notes anywhere: Home empty state teaches the move: **"No voice notes yet? Send yourself one: open your own chat in WhatsApp, hold the mic, and say kuch bhi. Play it back and watch."**

### 5.2 Empty states before any transcript

- **Home Recent**: **"Nothing transcribed yet."** · **"Play a voice note in WhatsApp and it appears here."** Ghost **"Watch the demo again"** → replays the W1 demo full-screen. **Change:** the demo becomes re-watchable; today it is developer-only.
- **Library**: **"Nothing here yet. Transcripts arrive as notes play, or when you catch up older notes from Settings."**
- **Search hint**: final copy in doc 07.

### 5.3 The Offline summaries pack doorway (moved out of first-run)

The 1.6 GB pack is never offered during onboarding. Its ask appears the first time the user opens a Summary tab with no summary engine available: the reader shows **"Summaries turn each note into a short brief with action items."** with two buttons: **"Try TACIT Cloud"** (paywall/trial per doc 04) and **"Download the summaries pack · 1.6 GB"**. The download button is RAM-gated: on devices below the memory threshold the row reads **"This phone is better served by TACIT Cloud summaries"** with the download demoted to a "Download anyway" link (doc 06 owns the gate details). Wi-Fi guard and resume rules identical to the transcription pack.

## 6. The Play Store listing

- **Title** (30 char limit): **"TACIT. Voice notes, read."**
- **Short description** (80 chars): **"Voice notes become text as they play. Hindi, Hinglish and 21 more languages."**
- **Long description skeleton:** hook (the promise in two lines); how it works in three beats; Made for India (Hinglish stays Hinglish, any-script search, 23 languages with Cloud); Private by design (on-phone by default, nothing leaves unless you choose Cloud, see and delete everything); Free forever vs TACIT Pro stated plainly with the trial; an honest permissions paragraph naming the accessibility service and microphone in disclosure language; footer **"TACIT is an independent app and is not affiliated with, or endorsed by, WhatsApp LLC."**
- **Eight screenshot frames** (paper frames, Fraunces captions): 1 hero card over chat, **"The words appear right there."** 2 listening-to-matched montage, **"Play a note. TACIT recognises it in seconds."** 3 Summary with ACTIONS and chips, **"Every note becomes a brief with things to do."** 4 chain expanded, **"Five rapid-fire notes. One gist."** 5 cross-script search, **"Search in any script. Find in every script."** 6 Ask with citations, **"Ask your notes a question."** 7 privacy frame, **"Reads on your phone. Yours alone."** 8 TACIT Cloud frame, **"Sharper accuracy, 23 languages, everywhere you sign in."**
- **Data safety form:** free path collects nothing (mic audio processed ephemerally, never transmitted). Optional cloud path: email and name (account); transcripts, summaries, sender names, timestamps as user content (functionality, backup and sync, encrypted in transit, deletable in app); audio uploaded transiently for transcription, not retained. Backup rules (authored, no longer template TODOs): include transcript stores and prefs, exclude auth tokens and the index and packs; declare accordingly. applicationId leaves com.example.* before submission (doc 08 owns the full checklist).

## 7. New TacitIcons this doc needs

Shield, Cloud, Device, OverCard (card floating over chat lines), Tap (fingertip with ripples), NotesFolder, Download. Drawn in the existing 1.6 to 2 px round-cap stroke style.

## 8. Ledger of changes from today

1. Welcome hosts a real inline overlay demo; value before any ask.
2. A no-preselection engine fork (Cloud trial with Google sign-in, or offline pack) replaces the blocking Model step; trial starts only on the explicit tap.
3. The 360 MB download runs behind onboarding with a ribbon, cellular confirm, and Wi-Fi wait.
4. All-files access replaced by the audio media permission; legacy fallback demoted to a recovery escape hatch.
5. Accessibility and microphone get full prominent-disclosure consent screens; re-consent on every re-enable; declaration text and video scripted.
6. Notifications and the 1.6 GB summaries pack leave first-run; both become contextual.
7. One SetupHealth model, entitlement-aware, empty-library-friendly; onboarding entered once, Home owns all later breakage.
8. DetectionHealth surfaces as Attention rows plus Run a check; non-English WhatsApp gets its own state; OEM keep-alive card added.
9. Production copy everywhere ("feasibility skeleton", "Antiwispr", Server URL all gone); diagnostic dumping off by default.
10. Sign-out confirm, in-app account deletion, Privacy screen.

### Critical files (implementation reference)

- `app/src/main/java/com/example/antiwispr/ui/onboarding/OnboardingScreen.kt` (step enum, gating, every first-run screen)
- `app/src/main/java/com/example/antiwispr/ui/AppViewModel.kt` (SetupStatus → SetupHealth)
- `app/src/main/java/com/example/antiwispr/ui/home/HomeScreen.kt` (health card, pills, contextual asks, demo replay)
- `app/src/main/java/com/example/antiwispr/ui/overlay/OverlayPreviewDriver.kt` (promotion into DemoOverlayHost)
- `app/src/main/AndroidManifest.xml` (permission migration, service description string)
