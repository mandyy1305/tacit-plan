# 09 · Notifications and System Surface

Scope: the single binding notification table (channels, copy, caps), system polish (splash, predictive back, shortcuts, TalkBack, font scaling, RTL), the widget and share-target decisions, and the rebrand checklist. Quoting convention: current strings containing an em dash are quoted with `--` in its place.

## 1. Notification principles

Small icon everywhere: `ic_stat_tacit` (monochrome "T." monogram). Accent: amber. All channels silent (no sound, no vibration). **Never a per-transcript notification**: the overlay is the delivery surface; notifications exist for sessions, long jobs, and rare nudges. DND is always respected. Deep links build a synthetic stack (Home, then the target) so back never exits from a deep screen.

## 2. Channels

| Channel id | Visible name | Importance | Purpose |
|---|---|---|---|
| `tacit_session` | Precision listening | LOW | projection FGS, ongoing |
| `tacit_mic` | Microphone | LOW | mic FGS, transient |
| `tacit_progress` | Downloads and Catch up | LOW | pack downloads, Catch up runs |
| `tacit_alerts` | Setup and alerts | DEFAULT | rare nudges, health alerts, account notices |
| `tacit_digest` | Weekly digest | DEFAULT | opt-in digest (v1.1) |

Old channels `antiwispr_projection` and `antiwispr_mic` are deleted on upgrade via `deleteNotificationChannel`.

## 3. The binding notification copy table

| Notification | Channel | Title | Text | Actions / rules |
|---|---|---|---|---|
| Projection FGS (replaces `Transcription active` / `Listening to internal audio (feasibility skeleton)`) | `tacit_session` | `Precision listening is on` | `TACIT hears WhatsApp playback directly for cleaner matches. Audio is matched and discarded.` | `Stop` action; ongoing, silent, public visibility |
| Mic FGS (replaces `Antiwispr -- listening (mic)` / `Screen not shared; using microphone`) | `tacit_mic` | `Listening through the mic` | `Only while this voice note plays. Nothing is stored.` | `Stop`; auto-dismissed when capture ends |
| Pack download progress | `tacit_progress` | `Downloading offline transcription` (or `…summaries`) | progress bar, `212 of 360 MB` | `Pause` / `Cancel`; waiting variant `Waiting for Wi-Fi · 212 of 360 MB` |
| Pack complete | `tacit_progress` | `Offline transcription is ready` | `Voice notes now transcribe without internet.` | tap opens Settings › Transcription; auto-cancels |
| Catch up progress | `tacit_progress` | `Catching up on older notes` | `3 of 12 transcribed` | `Cancel`; completion `Caught up: 12 notes transcribed.` tap opens Library |
| Setup incomplete reminder | `tacit_alerts` | `Almost there.` | `A step or two left before voice notes read themselves.` | exactly one, 24 h after first launch, only if setup incomplete; never repeats |
| Play detection dropped | `tacit_alerts` | `TACIT stopped reading notes` | `Play detection was switched off. Tap to turn it back on.` | one per occurrence, max one per week; tap opens the disclosure screen |
| Floating card blocked | `tacit_alerts` | `The floating card is blocked` | `Android withdrew the display permission. Tap to fix.` | max one per week; requires the break-alerts toggle |
| Pack missing | `tacit_alerts` | `The offline pack is missing` | `Voice notes are waiting to be read. Tap to re-download.` | max one per week; requires the break-alerts toggle |
| Session reminder | `tacit_alerts` | `Precision listening is off` | `Today's note used the mic. Start a session for surer matches.` | max one per week, only after a real mic-fallback match; default on for Pro, off for free |
| Trial ending | `tacit_alerts` | `Your Pro trial is almost over` | `Cloud accuracy, sync, and Ask continue with Pro. Everything on this phone stays free.` | once, at 2 days or 5 notes remaining |
| Minutes at 80 percent | `tacit_alerts` | `Cloud minutes: 72 of 90 used` | `Top up anytime, or TACIT reads on this phone when they run out. Included minutes reset on 14 Aug.` | once per period |
| Payment grace / hold | `tacit_alerts` | `Payment issue` | `Update your payment method in Google Play to keep cloud features.` | once per state change |
| Win-back | `tacit_alerts` | `TACIT Pro` | `Cloud accuracy and sync are waiting when you want them. Your notes are kept.` | once, day 3 after lapse; never repeated |
| Founder preview ending | `tacit_alerts` | `The founder preview ends 4 Sep` | `Pro continues at Rs 129 a month, or Rs 999 a year. Everything on this phone stays free.` | once, 7 days before |
| Weekly digest (v1.1, opt-in, default off) | `tacit_digest` | `Your week in voice notes.` | `{n} notes read · {m} action points found.` | Monday 9:00 local; skipped under 3 notes; controlled by a Behaviour toggle that ships with the feature |

Quiet rules: nothing ever fires for an individual transcription, a match, a sync completion, or a sign-in. Contextual POST_NOTIFICATIONS ask moments are defined in doc 01 §4.5.

## 4. System polish inventory

1. **Splash-to-home continuity.** Keep the SplashScreen "T." monogram on paper/espresso; dismiss on first frame; exit: monogram scales to 1.08 and fades over 250 ms while the Home wordmark fades up beneath it, the full stop of "T." handing off to the full stop of "TACIT."
2. **Predictive back.** `enableOnBackInvokedCallback=true`; nav pop transitions drive the preview (page peels right, scales to 0.96). Only interceptors: onboarding disclosure screens (back returns to the previous step, never exits mid-disclosure) and an active download confirm sheet.
3. **Themed icon.** Already shipped (`ic_launcher_monochrome`); QA the monogram at launcher sizes in Material You light and dark tints.
4. **App shortcuts (v1).** Static, long-press on the icon: `Search notes` (`search?mode=search`), `Ask` (`search?mode=ask`), `Library`. Hand-drawn shortcut glyphs on the adaptive background.
5. **Widget: v1.1.** A 2x2 "Recent transcripts" Glance widget is a natural candidate, but the overlay already delivers value at the moment of need; revisit after launch metrics.
6. **Share target: v1.1.** `ACTION_SEND audio/*` chooser entry `Transcribe with TACIT` (the pipeline exists); introduces new states (non-WhatsApp audio, huge files, codecs) and a small result sheet; spec then, not now.
7. **TalkBack, in-app.** contentDescriptions on every icon button; section headers marked as headings; switches expose `stateDescription`; transcript cards read `{date}, {chat name}, {first line}` with a custom action `Copy transcript`; progress capsules announce politely at most once per 10 percent.
8. **TalkBack, overlay.** The card root is a polite live region announcing phase changes (`TACIT listening`, `Matched, 30 June, 42 seconds`, `Transcript ready`, `No confident match`). Close button labeled `Dismiss` with its touch target grown to 48 dp via padding (no window resize). Tabs, chain toggle, candidate rows, and entity chips are proper buttons with action labels (`Call {number}`, `Open address in maps`, `Add {date} to calendar`, `Copy amount {amount}`). Verify traversal given the non-focusable overlay window; if blocked, the fix is window-flag-level, not API-level.
9. **Font scaling.** All text in sp; test at 1.3 / 1.5 / 2.0. The overlay keeps its 60 percent height cap and scrolls internally; the matched meta line may wrap at 1.5x and above; buttons keep 52 dp height with two-line wrapping max.
10. **RTL readiness.** Keep `supportsRtl`; audit paddings to start/end; transcript and summary blocks set `textDirection = Content` so Urdu content aligns correctly inside LTR chrome.
11. **In-app error surfacing baseline.** Any background failure that changes what the user sees (sync, download, Catch up) must surface in its owning row or notification; nothing user-relevant may live only in the developer log.
12. **OEM keep-alive.** The one-time "Keep TACIT running" card and its escalation (doc 01 §4.3) ship v1; per-OEM deep-link table (Xiaomi autostart, Oppo/Realme app auto-launch, Vivo background power) maintained as a small in-app map with App info as the universal fallback.

## 5. Rebrand checklist (Antiwispr must not survive to production)

1. **applicationId**: `io.remotestar.tacit` recommended (founder-owned domain), `app.tacit.*` if a TACIT domain is secured first; namespace and source package rename in the same change; decided before the first Play upload, immutable after.
2. **Visible naming**: launcher label and wordmark `TACIT`; the lockup `TACIT.` only at Welcome, Done, splash, About footer, and store graphics; in prose always `TACIT`, never "Tacit".
3. **Verified leaks to purge**:
   - `MicCaptureService.kt`: notification title `Antiwispr -- listening (mic)` (contains a literal em dash) and channel `antiwispr_mic` → replaced per §3.
   - `ProjectionService.kt`: text `Listening to internal audio (feasibility skeleton)` and channel `antiwispr_projection` → replaced per §3.
   - `strings.xml` `accessibility_desc` (claims a sideloaded app where nothing leaves the phone) → the doc 01 W5 companion string.
   - Entity clipboard label `Tacit amount` → `TACIT amount`.
   - Settings footer `TACIT 1.0 · whisper-small · sherpa-onnx · fully on-device` → the About footer (doc 06 §9).
   - `StubTranscriber` / `StubVoiceNoteMatcher` and "feasibility skeleton" comments: internal, delete before audit.
   - Project root name `Antiwispr` (cosmetic; rename with the package move).
4. **Support and web**: support address and privacy-policy URL pend the domain decision; placeholders must be resolved before the listing goes live.

## 6. New drawable assets

`ic_stat_tacit` (status-bar monochrome "T."), `ic_shortcut_search`, `ic_shortcut_ask`, `ic_shortcut_library`. Compose TacitIcons are enumerated in docs 01, 02, and 04 (Shield, Cloud, Device, OverCard, Tap, NotesFolder, Download, Ask, Chain, Pause, Lock usage stays core, Spark, Meter, Export, Devices, Library).
