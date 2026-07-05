# TACIT Design Docs

This repo is the production design plan for TACIT ("Every voice note, read."), the Android app that lives in `AndroidStudioProjects/Antiwispr` and the Go server in `AndroidStudioProjects/tacit-cloud`. It covers every feature, every screen, the complete onboarding flow, monetization, Play Store compliance, and the server work needed to charge money. It was produced from a full codebase inventory, four parallel design workstreams, and an adversarial completeness audit whose findings are folded in.

These documents describe the app as it SHOULD ship. Where a doc changes something that exists today, it says so and why. Nothing here is implemented yet; the founder reads, edits, and green-lights before any code changes.

## Reading order

| Doc | What it covers | Read when |
|---|---|---|
| `00-product-overview.md` | Positioning, tiers, personas, feature map, glossary | First |
| `01-onboarding.md` | First-run flow, permission ladder, disclosure screens, aha moment | Second |
| `02-core-loop-overlay.md` | The floating card over WhatsApp, every state and tap | Third |
| `03-app-screens.md` | Home, Library, Reader, Search and Ask | Third |
| `04-monetization.md` | Pricing, minutes wallet, trial, every paywall surface | Fourth |
| `05-account-and-sync.md` | Account screen, data controls, sync UX | Fourth |
| `06-settings.md` | Full settings restructure, downloads, toggles | Fifth |
| `07-copy-system.md` | Voice rules, string tables, de-jargonization, localization | Reference |
| `08-play-compliance.md` | Accessibility declaration, storage migration, listing, data safety | Before submission |
| `09-notifications-and-system.md` | Notification channels and copy, polish inventory | Reference |
| `10-server-requirements.md` | Everything tacit-cloud must add | Engineering |
| `11-roadmap.md` | Post-v1 candidates | Last |

## Fixed business decisions

These were decided by the founder and are treated as fixed inputs everywhere:

- Free tier: everything on-device stays free forever. Local transcription, local summaries, search, chains, entities, the overlay.
- Paid tier: **TACIT Pro**, a Google Play Billing subscription. Pro is powered by **TACIT Cloud**: sharper transcripts in 23 Indian languages with output styles, better summaries, cloud Ask, multi-device sync and backup, deeper Catch up.
- Price: Rs 129/month or Rs 999/year. Pro includes 90 cloud transcription minutes per month; more minutes are bought as top-up packs.
- Trial: 7 days or 25 cloud notes, whichever ends first. Server-granted, no card, started by an explicit tap, one per account.
- Ask: free on-device; signed-in free users also get 5 cloud questions per month.
- Distribution: Google Play first. Audience: India first (INR, Hinglish-comfortable copy, WhatsApp assumed).

## Hard constraints (violating any of these is a design bug)

1. **No em dashes.** Anywhere. Not in UI copy, not in these docs. Commas, periods, colons, parentheses.
2. **Editorial Ink is settled.** Paper `#FAF7F2`/ink `#1A1714` light, espresso `#141210`/cream `#ECE6DC` dark, burnt amber `#C4622D` accent, sage for ok-states, Fraunces display serif + Inter body. No re-theming. The overlay card is always dark.
3. **The overlay window never animates its height.** Height snaps; perceived motion is fades, slides, and scales only. The card is not movable or resizable. `OverlayController`'s public API is frozen.
4. **Cloud calls fire only from user-initiated events**: play, Catch up, re-transcribe, Ask, sync. The background watcher works on-device only. No arrival-time cloud spend, ever. No "transcribe my whole backlog" button; Catch up stays a bounded period choice.
5. **material-icons-extended is banned.** New glyphs are hand-drawn TacitIcons; each doc lists the icons it needs.
6. **Play policy is a first-class constraint.** Prominent disclosure with affirmative consent before the accessibility enable, no `isAccessibilityTool`, no `MANAGE_EXTERNAL_STORAGE` in the release manifest, in-app account deletion.
7. **No technical vendor or model names in user-facing copy.** The de-jargonization map in `07-copy-system.md` is binding.

## Glossary (binding across all docs)

| Term | Meaning |
|---|---|
| TACIT Pro | The subscription plan you buy |
| TACIT Cloud | The engine Pro unlocks (cloud transcription, summaries, Ask, sync) |
| Library | The full list of transcripts (was "History") |
| Reader | The transcript detail screen |
| Catch up | Bounded backfill of older notes (was "Make older notes searchable") |
| Offline transcription pack | The 360 MB on-device speech model (was "Whisper model") |
| Offline summaries pack | The 1.6 GB on-device summary model (was "Summary model / Qwen") |
| Precision listening | The screen-share capture session (MediaProjection) |
| Chain | A burst of consecutive voice notes sent together |
| Minutes | Cloud transcription time, metered per month, topped up in packs |
