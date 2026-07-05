# 08 · Play Store Compliance and Launch Checklist

Scope: everything Google Play will review or reject on, plus the listing itself. The two policy-critical items are the AccessibilityService declaration and the storage permission migration; both are designed in doc 01 and summarized here as the compliance artifacts.

## 1. AccessibilityService (policy-critical)

Google Play permits non-accessibility use of the AccessibilityService API only with: an in-app prominent disclosure shown during normal use BEFORE directing the user to enable the service, describing the data accessed and why, with affirmative consent; a Play Console declaration; and a screen-recording video of that flow. Enforcement tightened with the January 2026 policy wave. TACIT's posture:

- **`isAccessibilityTool` stays unset** (TACIT is not an assistive technology and must not claim to be).
- **The prominent disclosure** is onboarding screen W5 (doc 01 §1, exact copy there), full screen, consent timestamp persisted, re-shown before every later redirect to Accessibility settings (revocation recovery included). It is also revisitable at Settings › Privacy › "How TACIT reads WhatsApp".
- **Console declaration text**: paste-ready in doc 01 §2. Purpose category: app functionality.
- **The declaration video** (~45 s, one continuous capture, script in doc 01 §2): disclosure visible and readable, affirmative tap, system settings enable, return, then the benefit beat (play a note, card appears, transcript renders). A parallel 20 s microphone-disclosure clip stays ready.
- **The system-settings service description** is rewritten (doc 01 §1 W5) to match the disclosure and the cloud reality; the current string ("Personal sideloaded app; nothing leaves this phone") contradicts TACIT Cloud and must not ship.
- **Behavioral honesty rules** the review compares against: detection bound to `com.whatsapp` only; no screen content stored beyond sender name and note time on the user's own transcript; diagnostic node-tree dumping OFF by default in release (a default-on dump contradicts the disclosure); the "Listen again" mic re-arm is named in the mic disclosure so disclosed behavior and real behavior never diverge.
- **If the disclosure copy materially changes in an update**, the disclosure screen is shown once on next launch before detection resumes (re-consent).

## 2. Storage: MANAGE_EXTERNAL_STORAGE leaves the manifest

Play's permitted-uses list for All-files access (file managers, antivirus, device migration) does not cover reading another app's media folder, and declaring it invites rejection. The migration (doc 01 §3):

- Release manifest declares **READ_MEDIA_AUDIO** (API 33+) and **READ_EXTERNAL_STORAGE maxSdkVersion 32** (minSdk 30). WhatsApp voice notes live under `Android/media/com.whatsapp/…`, which is media-scanned; discovery moves to MediaStore-backed resolution.
- **MANAGE_EXTERNAL_STORAGE is removed from the release manifest.** The suspicious-empty recovery sheet's escape hatch points to a support article rather than the all-files screen. Precondition: a device-lab pass across Xiaomi, Oppo, Vivo, Realme, Samsung on Android 11 to 15 confirming MediaStore resolves the voice-note folders; if a blocking OEM quirk is found, the fallback is a debug-flagged build variant, never the Play release.
- Existing sideload users with all-files already granted keep working; the app never asks for it again.

## 3. Microphone and MediaProjection

- **RECORD_AUDIO** carries its own prominent disclosure (doc 01 W6) covering background capture, the mic indicator, the FGS notification, and the discard-within-seconds promise. The mic FGS (`foregroundServiceType="microphone"`) and projection FGS (`mediaProjection`) keep their typed declarations; Console foreground-service declarations name the user-visible feature each type serves.
- MediaProjection consent is per-session by Android design; the product copy says so honestly (doc 03 §1.3).

## 4. Account requirements

- **In-app account deletion** (required for apps with account creation): the Account screen flow (doc 05 §2.5) deletes the account, cloud data, usage records, and optionally local notes.
- **Web deletion page** (required): a hosted page (sign in with Google, confirm, same server endpoint) linked in the Play Console Data safety section. Server deliverable (doc 10).
- Sign-in is optional for core functionality, and the listing and data safety form say so.

## 5. Data safety form (mapping)

| Question | Answer |
|---|---|
| Data collected, free on-device path | None. Mic audio is processed ephemerally on-device and never transmitted. |
| Data collected, signed-in path (marked optional) | Email and name (account management). User-generated content: transcripts, summaries, sender names, note timestamps (app functionality, backup and sync). |
| Audio files | Uploaded transiently for cloud transcription when the user enables it; processed ephemerally, not retained. Declared as voice or sound recordings, ephemeral processing. |
| Sharing with third parties | None sold, none shared for advertising. Cloud processing uses service providers under contract (named in the privacy policy, not in the form's sharing section per its definitions). |
| Encryption in transit | Yes (TLS only in release; the debug cleartext flag never ships). |
| Deletion path | In-app account deletion plus the web deletion URL. |
| Purchases | Subscription and in-app products via Play Billing. |

**Android backup rules** (currently untouched templates, must be authored): include `transcripts.bin`, `chains.bin`, and SharedPreferences (`tacit_toggles`, `tacit_cloud`) minus auth token entries; exclude `fpindex.bin` (rebuildable), the model packs (huge, re-downloadable), and any credential material. Rationale: device-to-device migration should carry a free user's library; tokens must not ride along. The Data safety form's backup answers must match this choice.

## 6. Identity and build hygiene (blocking before first upload)

1. **applicationId leaves `com.example.antiwispr`** (Play rejects com.example.*). Recommendation: **`io.remotestar.tacit`** (reverse of the founder's owned domain), with `app.tacit.*` as the alternative if a TACIT-branded domain is secured before listing. The applicationId can never change after the first upload; decide first. Namespace and source package rename in the same change.
2. versionCode discipline: increments per upload; versionName `1.0`; the About row renders `1.0 (1)`.
3. **R8 enabled for release** (currently off): smaller APK, basic obfuscation; requires a keep-rules pass for the ASR/LLM runtimes and Compose.
4. ABI decision, made consciously: current build is arm64-v8a only. Either add armeabi-v7a via APK splits (the ASR runtime supports it; reaches the 32-bit budget segment this pricing targets) or accept and document the device-catalog exclusion. Recommendation: evaluate v7a on real budget hardware before launch; decide from performance, not by default.
5. Antiwispr leak purge (full list in doc 09 §5): notification titles, channel ids, `Tacit amount` clipboard label, stale accessibility description, stub classes, project name.
6. Debug-only cleartext manifest stays debug-only; release talks HTTPS to the baked production endpoint; the DEV_UID server bypass is removed in production (doc 10).

## 7. The listing

- **Title:** `TACIT. Voice notes, read.` (carries the brand full stop; WhatsApp stays out of the title for trademark safety).
- **Short description:** `Voice notes become text as they play. Hindi, Hinglish and 21 more languages.`
- **Long description skeleton** and the **eight screenshot frames**: doc 01 §6. Footer line required: `TACIT is an independent app and is not affiliated with, or endorsed by, WhatsApp LLC.`
- **Category:** Tools (or Productivity; decide by competitive set at submission). Content rating: Everyone. Ads declaration: none.
- **In-app products:** subscription `tacit_pro` (base plans `monthly`, `annual`; win-back offer 3 months at Rs 99), consumables `tacit_minutes_60`, `tacit_minutes_150`.

## 8. Review-readiness rehearsal (do before submitting)

1. Record the accessibility declaration video and the mic clip on a clean device.
2. Fresh-install run-through of onboarding with every deny path (screenshots for the review notes).
3. Verify the disclosure screens render fully on a small device (no scrolling required to reach consent buttons; if scrolling is unavoidable, the consent button stays pinned).
4. Data safety form dry-run against a network capture of the free path (must show zero egress) and the cloud path (TLS only, expected endpoints only).
5. Grep release resources for banned strings: `Antiwispr`, `feasibility`, `whisper`, `sherpa`, `Qwen`, `Sarvam`, `gpt-4o`, `Server URL`, `google-services`, and the em dash character.
6. Confirm account deletion works end to end (in-app and web) against production.
7. Reviewer access notes: a short reviewer guide explaining that the app needs WhatsApp with at least one voice note, with a test video attached (reviewers without WhatsApp must still understand the flow).
