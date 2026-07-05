# 07 · Copy System

This is the binding copy deck. Where another doc and this one disagree on a final string, this doc wins; where a behavior (button, deep link) is attached to a string, docs 02 to 06 win on behavior. Notification copy lives in doc 09 (single table there). Quoting convention: current in-app strings that contain an em dash are quoted with `--` standing in for that character; no final string in this document contains an em dash.

## 1. Voice and tone rules (binding)

1. Sentence case everywhere: titles, buttons, rows, dialogs. The only uppercase is overline badges (`TACIT`, `MATCHED`, `CHAIN · 4 NOTES`, `ACTIONS`, `PART 2 · THIS NOTE`, `PRO`, `CLOSE MATCHES`, section headers) and the `COPY` / `COPIED ✓` affordance.
2. No em dashes, ever. No exclamation marks in UI chrome. No emoji in UI. The `✓` and `·` glyphs are typographic and allowed; `⚠` is banned from user-facing strings (developer log only).
3. Short sentences. Full sentences end with a period; fragments and button labels do not.
4. The ellipsis character `…` marks only genuinely ongoing work: `Listening…`, `Backing up…`, `Counting…`.
5. Hinglish appears in example content, hints, and placeholders only (search hint, Ask hint, demo transcript), never in system status, errors, or legal-adjacent copy.
6. Times: `just now` (under 1 min), `{n} min ago` (under 1 hr), `{n} hr ago` (under 24 hr), `yesterday`, else `30 Jun`, with the year only when not current (`30 Jun 2025`). Durations `0:42`. Dates use the `d MMM` skeleton, locale-aware.
7. Money: rupee amounts keep Indian grouping (`₹1,50,000`). Prices in commerce copy render from Play ProductDetails.
8. The user is "you". TACIT calls itself TACIT, never "we", except in transient reassurances where "we" reads warmer (`We'll keep trying.`).
9. Never name vendors, models, files, or servers. The glossary below is the only permitted vocabulary.
10. Never promise more than the path delivers: "any script" became "almost any spelling" because the folding engine has known misses; copy follows capability, not ambition.

## 2. Product language glossary (binding)

| Internal thing | Product language |
|---|---|
| whisper-small / sherpa-onnx on-device ASR | "Offline transcription" (the downloadable is "the offline transcription pack, 360 MB"; in casual prose "the offline pack") |
| Qwen 2.5 1.5B on-device LLM | "Offline summaries" (the downloadable is "the offline summaries pack, 1.6 GB") |
| Sarvam saaras v3 via the Go server | "TACIT Cloud" / "TACIT Cloud accuracy" |
| gpt-4o-mini summaries and Ask | "TACIT Cloud summaries" / "Ask, powered by TACIT Cloud" |
| The subscription plan | "TACIT Pro" (what you buy; "Pro" after first mention) |
| Firebase Auth / Credential Manager | "your Google account" |
| Server URL, google-services.json, node tree | never surfaces anywhere |
| MediaProjection internal-audio capture | "Precision listening" |
| Fingerprint index / index build | "your notes" / "Preparing your notes" / "sound signatures" in privacy copy |
| AccessibilityService detection | "play detection" (in Privacy copy: "an accessibility connection to WhatsApp") |
| Backfill | "Catch up" (feature name); "catch up on older notes" in prose |
| Sync | "Backup" in user copy (`Backed up 5 min ago`); "sync" allowed in Pro feature descriptions ("keeps both phones in step") |
| History screen | "Library" |
| Cloud usage meter | "cloud minutes", "included minutes", "top-up minutes" |

Feature-name capitalization in prose: TACIT Cloud, TACIT Pro, Precision listening, Ask, Library, Catch up. Everything else lowercase.

## 3. Copy deck: overlay

| Current | Final | Where |
|---|---|---|
| `TACIT` / `Voice note` / `Dismiss` | unchanged | card header |
| `Listening…` / `Preparing your notes…` | unchanged | listening status |
| (new) | `Still listening…` | after 7 s without a match |
| `Couldn't hear the note` | warn `Couldn't hear the note.` body `The mic may be muted by the system. Screen share is more reliable.` + button `Share screen` | silent capture |
| `Mic couldn't start -- tap 'Share screen' for capture.` | `The mic couldn't start.` + button `Share screen` | mic FGS failed |
| `No capture -- grant mic or tap 'Share screen'.` | `TACIT can't hear anything. Allow the microphone in TACIT, or share the screen.` + button `Share screen` | no capture path |
| `Screen not shared -- using mic` + `Share screen` | `Using the mic for this one.` / `Screen share hears notes directly. Surer matches.` + button `Share screen` | mic banner |
| `MATCHED`, `30 Jun · 0:42`, `Part 2 of 4 · …` | unchanged | matched line |
| (new) | `TACIT paused the note. Play again in WhatsApp anytime.` | pause-on-match caption |
| (new) | `Transcribing on this phone…` / `Transcribing with TACIT Cloud…` | transcribing caption |
| (new) | `Long note. This can take a minute on this phone.` | long on-device jobs |
| `Transcribe all 4` / `All 4 notes ✓` | unchanged | chain toggle |
| `Transcript` / `Summary`, `COPY` / `COPIED ✓` | unchanged | tabs, copy |
| `PART 2 · THIS NOTE`, `transcribing…` | unchanged | chain parts |
| `Summarizing on this phone…` / `Summarizing 4 notes…` | unchanged; cloud variant `Summarizing with TACIT Cloud…` | summary shimmer |
| `Summaries need a one-time model download -- open TACIT → Settings → Summaries.` | `Summaries need a one-time setup.` + button `Set up summaries` | summary unavailable |
| `No confident match` / `Try replaying the note -- TACIT listens again from the start.` | `No confident match` / `Replay the note and TACIT listens again from the start.` + buttons `Listen again` / `Close` | no match |
| (new) | `CLOSE MATCHES` / `Not sure which one this was.` / `Pick the note you played.` + rows + `None of these` | candidate picker |
| (new) | `Wrong note?` | result footer affordance |
| (new) | `Ready. Play the note again.` | after Listen again |
| `The Whisper model isn't downloaded yet -- open TACIT and finish setup.` | `Transcription isn't set up yet.` + button `Finish setup` | notice |
| `Whisper isn't ready yet -- try again in a moment.` | `The transcriber is still warming up.` + button `Try again` | notice |
| `No speech detected in this note.` | `No speech detected in this note.` | notice |
| `Couldn't read this note's audio.` | unchanged | notice |
| `Something went wrong while matching -- try again.` | `Something went wrong while matching.` + button `Listen again` | notice |
| `[this note isn't on this phone]` | `This note's audio isn't on this phone.` | notice |
| (new) | `Cloud minutes are used up. This note was read on this phone.` + button `Add minutes` | quota flip, once per period |
| (new) | `Almost ready. The offline pack is at {68} percent. This note will be written the moment it lands.` | pack mid-download |
| (new) | `Ready. Play any voice note and the words appear here.` | one-shot ready hint |
| (new) | `ON-DEVICE` / `CLOUD` | SourceMark |

Rule reaffirmed: bracketed internal codes never render raw; every code maps above, and the fallback humanizer strips brackets and capitalizes.

## 4. Copy deck: screens

| Current | Final | Where |
|---|---|---|
| `History` | `Library` | screen title, route, links |
| `Nothing here yet.` + `Transcripts appear as notes are played, auto-transcribed, or synced from your cloud account.` | `Nothing here yet.` / `Transcripts appear as notes play, or sync from your other phone.` + ghost `Catch up older notes` | Library empty |
| `1 transcript` / `{n} transcripts` | unchanged (plurals resource) | counts |
| `Listening for voice notes.` / `Play one in WhatsApp -- the transcript appears right there.` | `Listening for voice notes.` / `Play one in WhatsApp. The words appear right there.` | Home ready card |
| `Almost there.` / `TACIT needs a few things before it can read voice notes.` | unchanged | Home checklist |
| checklist rows `File access`, `Whisper model`, `Voice-note index` | `Voice note access`, `Transcription`, (index row removed from the grant list; it is a GETTING_READY state) | Home checklist |
| `Whisper` pill | `Transcription · on phone` / `Transcription · Cloud` | Home pills |
| (new) | `Waiting for your first note` | Home pill, empty library |
| (new) | `Auto-read · off` | Home pill when Transcribe automatically is off |
| `All processing happens on this phone.` | `Everything stays on this phone.` (free) / `On this phone, backed up to your TACIT Cloud.` (trial or Pro) | Home footer |
| `Screen share lets TACIT hear the note directly instead of through the microphone -- cleaner audio, faster matches. One consent per session.` | `TACIT hears the note directly instead of through the mic. Cleaner audio, surer matches. Android asks for one consent per session, and a session lasts until you stop it or the phone restarts.` | Precision listening card |
| `Start screen share` / `Stop listening session` | `Start a session` / `Stop session` | Precision listening buttons |
| `Transcribed {relative} · {chat}` | `Transcribed {relative} on this phone` / `Transcribed {relative} with TACIT Cloud · {style} · {language}` (chat name is now the title) | Reader meta |
| (missing state) | `The audio is on your other phone. The words synced here.` | Reader, synced record |
| (missing state) | `This note's audio isn't on this phone anymore. The words are saved.` | Reader, deleted audio |
| (missing state) | `Couldn't play this audio.` | Reader, decode error |
| `Summaries turn each note into a short brief with action items -- on this phone, or via your cloud account.` | `Summaries turn each note into a short brief with action items.` + buttons `Try TACIT Cloud` / `Download the summaries pack · 1.6 GB` | Reader summary pitch |
| `Set up summaries`, `Regenerate`, `Try again`, `Copy` / `Copied ✓`, `Share` | unchanged | Reader |
| `Re-transcribe this note?` / `Replaces the saved transcript and summary using your current transcription settings.` | `Transcribe this note again?` / `The saved words and summary are replaced using your current settings.` | dialog |
| `Delete transcript?` dialog | removed; replaced by snackbar `Transcript deleted. Replaying re-transcribes it.` + `Undo` | Reader and Library delete |
| (new) | `{n} transcripts deleted` + `Undo` · `Copied {n} transcripts.` | Library multi-select |
| `PART 2 OF 4 · SENT TOGETHER · MOM` | unchanged | chain card header |
| `Summarize the chain (4 notes)` / `Summarizing 4 notes…` | unchanged | chain card |
| `[note 3 of 4 isn't on this phone]` | `Some parts are only on your other phone.` | chain card disabled state |
| `[couldn't transcribe note 2 of 4: …]` | `Couldn't transcribe note 2 of 4.` + `Try again` | chain error |
| (new) | `2 of 4 parts were transcribed on your other phone. Play the rest there to complete this chain.` | second-device chain |
| `Couldn't re-transcribe -- {reason}` | `Couldn't re-transcribe. Try again.` | toast |

## 5. Copy deck: Search and Ask

| Current | Final | Where |
|---|---|---|
| `Search transcripts…` | `Search your notes…` | placeholder |
| `Ask about your notes…` | unchanged | placeholder |
| search hint (`Every word of every transcript is searchable -- Hindi bhi…`) | `Every word is searchable, in almost any spelling.` / `Typing ghar finds घर. Hindi bhi, chaahe kisi bhi script mein ho.` / `Type at least 2 characters.` + caption `Only transcribed notes appear here. Catch up older notes from Settings.` | search idle |
| `No matches for "{q}".` | `No matches for "{q}".` / `Try fewer or different words. Older notes may need catching up first.` | search empty |
| (new) | `match: {घर}` · `found in summary` · `found in chat name` | MatchHintChip |
| `Anyone ▾` / `Any time ▾` | unchanged | filter chips |
| Ask hint | `Ask in your own words.` / `"kya address bheja tha Rahul ne last week?"` / `TACIT reads your matching notes and answers from them.` | ask idle |
| (new) | `RECENT QUESTIONS` + `Clear` | ask history |
| `Searching your notes…` / `Thinking…` | `Finding the right notes…` / `Reading {6} notes…` (+ `Still working…` past 20 s) | ask running |
| `From your notes` | `FROM YOUR NOTES` (cited) / `NOTES SEARCHED` + in-card caption `TACIT couldn't point to exact notes for this answer.` (uncited) | ask sources |
| (new) | `Answered on this phone` / `Answered by TACIT Cloud` | answer footer |
| (new) | `{3} of 5 free cloud questions left this month` · `Cloud questions used. Answering on this phone.` | free-taste counter |
| (new) | `Ask without limits.` / `Cloud questions return on {1 Aug}. TACIT Pro asks without counting, with sharper answers.` + `See TACIT Pro` / `Not now` | exhausted card |
| `[no matching notes found -- try different words]` | `No matching notes. Try different words.` | ask error |
| `[ask unavailable -- no model and no cloud connection]` | `Ask needs the offline summaries pack, or a TACIT Cloud account.` + `Set up summaries` / `See TACIT Cloud` | ask setup state |
| `[answer empty -- try again]` | `The answer came back empty.` + `Try again` | ask error |
| (new) | `Ask needs a connection. Try again when you're online.` | ask offline (cloud path) |

## 6. Copy deck: sync, account, commerce

Backup status set: `Backing up…` · `Backed up just now` · `Backed up {n} min ago` · `Backed up 30 Jun` · `Not backed up yet` · error `Couldn't reach TACIT Cloud. We'll keep trying.` · stale `Backup hasn't run since {2 Jul}.` + `Retry` · offline `You're offline. Backup resumes when you're back.` · free `Backup paused on the free plan`.

Plan state lines: `TACIT Pro · renews 14 Aug` · `Pro trial · 5 days left` · `Pro trial · 9 notes left` · `Pro until 14 Aug · will not renew` · `Free plan` · `Payment issue · fix in Google Play` · `On hold · cloud paused` · `Founder preview · Pro until 4 Sep`.

Commerce set (full flows in doc 04): `Start free trial` (+ caption `7 days or 25 notes, whichever comes first. No card needed.`) · `Go Pro` · `Resume Pro` · `Restore purchase` · `Pro is on.` / `Cloud accuracy from your very next note.` · `Payment processing` / `Google Play is confirming your payment. Pro unlocks the moment it clears, usually within a few minutes.` · `Google Play could not complete the purchase. You have not been charged.` · `No purchase found for this Google account.` · wallet: `62 of 90 included · resets 14 Aug` · `Top-up balance · 45 min` / `Never expires.` · `Running low` · `Add minutes` · `Minutes added. Cloud accuracy is back.` · `This month's included minutes are used.` / `Notes keep transcribing on this phone, so nothing stops. Add minutes to keep cloud accuracy, or wait for {14 Aug}.`

Sign-in and account: `Couldn't sign in. Check that a Google account is set up on this phone, then try again.` · `You're offline. Connect and try again.` · `No Google account on this phone. Add one in your phone's settings, or continue on this phone alone.` · sign-out dialog `Sign out?` / `Your notes stay on this phone. Backup, cloud features, and Pro pause until you sign in again.` · deletion set per doc 05 §2.5.

## 7. Copy deck: permission and system states

| State | Final string | Where |
|---|---|---|
| Overlay permission missing while a note plays | recorded to SetupHealth; Home row `The floating card is blocked` / `Android withdrew display over other apps.` + `Fix`; optional alert per doc 09 | Home, notification |
| Voice note access revoked | row `Voice notes are out of reach` / `The audio permission was turned off.` + `Fix` | Home |
| Accessibility disabled | row `Play detection is off` / `Android turned the service off. Notes can't start reading on their own.` + `Fix` | Home |
| Mic revoked | row `TACIT can't hear notes` / `The microphone permission was turned off.` + `Fix` | Home |
| Pack missing, no cloud | row `The offline pack is missing` / `Notes are waiting to be read.` + `Fix` | Home |
| Cloud-only, unreachable | row `TACIT Cloud is out of reach` / `New notes wait until you're back online. For offline reading, add the offline pack.` + `Retry` / `Get the pack · 360 MB` | Home |
| Signed-in free, no pack, no plan | row `Cloud reading needs Pro` / `Start the trial or add the offline pack to keep reading.` + `See TACIT Pro` / `Get the pack · 360 MB` | Home |
| WhatsApp missing | `WhatsApp isn't on this phone. TACIT will be ready the moment it is.` | Home |
| WhatsApp Business only | `TACIT reads the standard WhatsApp app for now.` | Home |
| Detection fallback | `WhatsApp changed something` / `TACIT switched to its backup detection. Everything still works; an update on our side will restore full speed.` + `Run a check` | Home |
| Detection broken | `Play detection may have stopped` / `A WhatsApp update may have moved the play button.` + `Run a check` | Home |
| WhatsApp locale unsupported | `WhatsApp is in a language TACIT doesn't fully understand yet` / `Detection may be less reliable until an update.` | Home |
| OEM keep-alive | `Keep TACIT running` / `{Brand} phones stop background apps to save battery, which can switch play detection off. Allow TACIT to auto-start and exempt it from battery optimisation.` + `Open battery settings` | Home, once |
| Storage full mid-download | `Not enough space. Free up {n} MB and resume.` + `Resume` | Settings, notification |
| Cloud fell back mid-note (offline) | reader caption `Transcribed on this phone (offline just now).` | Reader |

## 8. Localization plan

1. **v1, blocking:** externalize every user-facing string to `res/values/strings.xml` with family-prefixed keys (`overlay_`, `home_`, `library_`, `search_`, `ask_`, `reader_`, `settings_`, `account_`, `paywall_`, `onboarding_`, `notif_`, `dialog_`, `error_`), plurals via `<plurals>` (`transcript_count`, `notes_to_catch_up`, `minutes_left`), positional args everywhere. Today almost everything is hardcoded in Compose; this is the prerequisite for any translation and for copy QA.
2. Default locale: English written for India (`values`, no separate en-IN). Hinglish is content inside English strings (hints, examples), not a locale.
3. **v1.1:** `values-hi` Hindi translation. Feature names TACIT, TACIT Cloud, TACIT Pro, Ask stay in Latin script. RTL audit (`textDirection = Content` on transcript and summary blocks) ships in v1 so Urdu content renders correctly inside LTR chrome.
4. Further UI locales (Tamil, Telugu, Bengali, Marathi) only after demand data.

## 9. QA checks for every copy change

- Grep the diff for the em dash character and for the jargon terms (vendor names, model names, Server URL); both must be zero in user-facing strings.
- Every `…` string must be attached to genuinely ongoing work.
- Every error string must either carry an action or sit next to one.
- Plurals through resources, never string concatenation.
- Strings referencing prices must render from Play ProductDetails.
