# 00 · Product Overview

## The promise

You play a WhatsApp voice note. The words appear right there, floating over the chat, before the note finishes. That is the whole product in one sentence, and every design decision defends it.

Tagline: **"Every voice note, read."**
Brand: **TACIT.** (serif wordmark, full stop included; calm, editorial, a little literary.)

## Why people will pay

Voice notes are how India talks on WhatsApp: family groups, tailors, brokers, tuition teachers, suppliers. They are also the least skimmable medium ever invented. You cannot search them, cannot read them in a meeting, cannot find "that address Rahul sent last week" without replaying four minutes of audio. TACIT turns every voice note into text you can read in place, a brief with action items, chips you can tap to call or navigate, and a library you can search in any script and even question in plain words.

The free tier does all of this on the phone, forever. TACIT Pro makes it sharper (cloud transcription tuned for 23 Indian languages with output styles), smarter (better briefs and cloud Ask), and bigger than one device (sync and backup, deeper Catch up).

## Personas

1. **The family-group reader (free, converts on accuracy).** 28 to 45, receives 10 to 30 notes a day, half Hinglish. Reads notes in meetings and on commutes. Free on-device serves them; the trial shows them what cleaner transcripts feel like.
2. **The SMB operator (Pro core).** Shopkeeper, contractor, agent. Voice notes are purchase orders, addresses, and amounts. Needs the entity chips, search, and a second device (shop phone + personal phone). Sync is the hook; minutes top-ups match busy months.
3. **The NRI family node (Pro annual).** Lives elsewhere, family speaks Malayalam or Gujarati into WhatsApp. Output style "Translate to English" plus Ask over months of notes. Least price-sensitive.

## Tier map

| Capability | TACIT (free) | TACIT Pro |
|---|---|---|
| Overlay transcripts while a note plays | Yes, on this phone | Yes, TACIT Cloud accuracy |
| Languages | Auto-detected, on-device quality | 23 Indian languages, 5 output styles |
| Summaries with action items | Yes, with the offline summaries pack | Yes, sharper, no pack needed |
| Action chips (call, map, calendar, copy) | Yes | Yes |
| Chains (bursts read as one) | Yes | Yes, plus chain briefs sync |
| Search, any script | Yes | Yes |
| Ask (question your notes) | On this phone; 5 cloud questions/month when signed in | Cloud Ask |
| Catch up (older notes) | 7 / 30 / 90 days | plus 180 days |
| Sync and backup across devices | One-time free restore of an existing backup | Continuous |
| Cloud minutes | n/a | 90 min/month included, top-ups available |

Price: **Rs 129/month, Rs 999/year** (about $1.99 / $14.99 outside India). Trial: **7 days or 25 cloud notes**, whichever first, no card.

## How it works (one paragraph, for orientation)

An accessibility service scoped to WhatsApp notices the moment you tap play on a voice note. TACIT then listens to a few seconds of the playing audio (through screen-share capture when a Precision listening session is on, otherwise the mic), fingerprints it, and matches it against an index of the voice-note files already on your phone. The matched file is transcribed (on-device pack or TACIT Cloud), cached, summarized on demand, and shown in the floating card. A background watcher keeps the index fresh and pre-transcribes new arrivals on-device only, so most notes read instantly. Nothing is uploaded except when you use a Cloud feature.

## The feature inventory this plan covers

Detection (accessibility play-tap), fingerprint matching, two capture modes, the background watcher and index, on-device and cloud transcription, summaries with actions, chains, entity chips, cross-script search, Ask, Catch up, sync and account, the overlay card, and the app's seven screens. Each is specified in docs 01 through 06; strings live in 07; policy in 08; system surface in 09; server in 10.

## What changes most from today's beta

1. **Value before permissions.** Onboarding opens with a working interactive demo, then asks for each grant exactly when needed, with Play-compliant disclosure screens. (01)
2. **No silent failures.** Every error state names itself and carries one recovery action, in the card, on Home, or as an opt-in alert. (02, 03)
3. **Money exists.** Entitlements, a minutes wallet, a trial, paywalls that respect the free promise, and server metering. Today there is none of this. (04, 10)
4. **Consumer language.** No vendor names, no Server URL, no "feasibility skeleton". A binding glossary and copy deck. (07)
5. **Play-ready.** Storage permission migrated, accessibility declared with prominent disclosure, account deletion, new applicationId. (08)
6. **India reliability.** OEM battery-killer countermeasures, non-English WhatsApp detection, low-RAM gating for the big pack, metered-data guards. (01, 03, 06, 09)

## Competitive frame (one line each)

Voice-to-text keyboards transcribe what YOU say; TACIT reads what you RECEIVE. Note-taker apps record calls and meetings; TACIT lives inside WhatsApp's own flow with zero extra steps. WhatsApp's built-in transcripts (where available) are per-note, buried behind a long-press, English-biased, and have no library, no chains, no Ask, no chips. TACIT's moat is the zero-step overlay plus the searchable, questionable library.

## Success metrics for v1

- Activation: percent of installs that reach one real overlay transcript within 24 h (target 45 percent).
- Aha depth: percent of activated users who open Summary or tap a chip in week 1 (target 30 percent).
- Trial start rate among signed-in users (target 60 percent) and trial-to-paid conversion (target 12 percent).
- Reliability: percent of play-taps that end in a transcript or an actionable error card (target 97 percent; silent deaths are the enemy).
- Retention: week-4 retention of activated free users (target 35 percent).
