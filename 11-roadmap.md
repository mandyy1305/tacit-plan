# 11 · Roadmap (post-v1)

Everything here is explicitly out of v1. Ordering reflects expected value against effort, grounded in the constraint set (no blanket background cloud spend, bounded Catch up, frozen overlay window behavior).

## v1.1 candidates (fast follows)

1. **Reply drafting (insert, never send).** From the overlay Summary tab and the Reader: a "Draft a reply" action that writes a suggested reply into WhatsApp's input field via the existing accessibility connection. Hard rules: the draft is inserted, never auto-sent; the user always presses send themselves; the feature is disclosed in the accessibility disclosure before it ships (re-consent flow exists, doc 01 §2). Free tier drafts on-device; Pro drafts with TACIT Cloud. This was on the founder's original roadmap and is the most-requested follow-up action after reading a note.
2. **Translation.** A third tab or an action on the Reader: translate the transcript to English (or the UI language). On-device path via the transcription pack's translate task; cloud path via the existing summarize contract. The output-style picker already teaches the mental model ("Translate to English" exists as a cloud style); this brings it to single notes on demand.
3. **Weekly digest notification** (spec ready, doc 09 §3): opt-in, Monday morning, `{n} notes read · {m} action points found.` Ships with its Behaviour toggle.
4. **Share-audio-into-TACIT** (spec sketch in doc 09 §4): `ACTION_SEND audio/*` target "Transcribe with TACIT", minimal result sheet, saves into Library under "Shared audio". The pipeline exists; the work is the edge states (huge files, unsupported codecs, non-WhatsApp audio).
5. **Hindi UI** (`values-hi`, doc 07 §8) once strings are externalized in v1.

## v1.2 and beyond

6. **WhatsApp Business support.** Bind the accessibility config to `com.whatsapp.w4b` alongside `com.whatsapp`, extend the voice-note folder resolution, QA the detection ids. The SMB segment (shopkeepers, agents) is exactly the paying persona; the Home "standard WhatsApp for now" state (doc 01 §4.2) is the honest placeholder until this ships. Dual-app/cloned WhatsApp instances are a separate investigation (OEM-specific package names).
7. **Recent transcripts widget** (2x2 Glance, doc 09 §4): three latest first-lines, tap opens the note.
8. **Lighter transcription pack.** Evaluate a smaller on-device model tier for sub-4 GB devices (faster, less accurate, ~75 MB class): changes the RAM-gate story from "Cloud is better for this phone" to a real on-device choice. Decide from benchmark data on budget hardware.
9. **Smarter Catch up.** Per-chat Catch up ("catch up everything from Mom") within the same bounded-period rule; counts and estimates per chat. Never a whole-backlog button (founder rule stands).
10. **Ask improvements.** Conversation memory within a session (follow-up questions), date-aware retrieval ("last week" resolves against note timestamps), and optionally synced Ask history (local-only today by design).
11. **Multi-messenger.** Telegram voice notes are architecturally reachable (files on disk, playback detectable); it doubles the detection surface and the policy narrative, so it waits until WhatsApp reliability metrics are boring.
12. **Weekly minutes sachet.** A Rs 35 to 39 per week Play offer experiment for users who balk at Rs 129 monthly; the wallet architecture (doc 10) already supports it as another consumable or a short base plan. Decide from conversion data, not before.

## Explicitly rejected (do not revisit without new evidence)

- **Blanket background cloud transcription of arriving notes**: founder rule; also the quota and disclosure model depend on user-initiated cloud calls.
- **"Transcribe my entire backlog" button**: founder rule; Catch up stays bounded.
- **Movable or resizable overlay window, height animation**: frozen constraints (stutter and IPC cost proven in development).
- **Re-theming**: Editorial Ink is settled.
- **Bottom navigation**: the app is a dive-and-return library, not a tabbed destination (doc 06).
