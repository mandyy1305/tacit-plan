# 04 · Monetization: TACIT Pro, the Minutes Wallet, and Every Paywall

Scope: how TACIT makes money without betraying "everything on-device stays free forever." Tier structure, India-first pricing and unit economics, the minutes wallet and top-up packs, the trial, every paywall and upgrade surface, Play Billing states, win-back, and beta migration. The Account screen and data controls live in doc 05; the server contract in doc 10.

Copy rules throughout: no em dashes, no exclamation marks in UI chrome, no vendor or model names, calm editorial voice. Prices always render from Play `ProductDetails`, never hardcoded.

## 1. Tiers and naming

- The free tier is simply **TACIT** (labeled **"Free plan"** where a plan name is needed).
- The subscription is **TACIT Pro**. This is what the user buys.
- **TACIT Cloud** is the engine, not the plan. Feature rows and provenance say Cloud; plan cards and paywalls say Pro. They never compete.

| Capability | Free (TACIT) | TACIT Pro |
|---|---|---|
| Overlay card, detection, matching | Included | Included |
| On-device transcription (Offline transcription pack, 360 MB) | Included, forever | Included |
| On-device summaries (Offline summaries pack, 1.6 GB) | Included, forever | Included |
| Search, chains, action chips, Library | Included | Included |
| Cloud transcription, 23 Indian languages, 5 output styles | No | Yes, 90 cloud minutes a month included, top-ups beyond |
| Cloud summaries and action items | No | Yes |
| Ask on this phone (with the summaries pack) | Included, unlimited | Included |
| Ask by TACIT Cloud | 5 free questions a month (signed in) | Yes, fair use 200 a month |
| Backup and sync across devices | One-time free restore of an existing backup | Continuous |
| Catch up (older notes) | Last 7 / 30 / 90 days, on this phone | plus last 180 days, cloud accuracy |
| Chain briefs | Manual, on this phone | Generated on first open, synced across devices |

Two rules that protect the brand promise:
1. **Nothing ever stops.** Every cloud limit falls back to on-device, visibly (doc 02 §2.J), never silently.
2. **Cloud spend is user-initiated only.** Play, Catch up, re-transcribe, Ask, sync. Chain briefs generate on first open, never on arrival. The background watcher is on-device only.

## 2. Pricing and unit economics (India-first)

### 2.1 Price points

| Product | Price | Notes |
|---|---|---|
| Pro Monthly (India) | **Rs 129 / month** | Between music-app anchors (Rs 119) and OTT mobile plans (Rs 149). Daily-utility positioning. |
| Pro Annual (India) | **Rs 999 / year** | Effective Rs 83 a month, "Save 35%". Under the Rs 1,000 line. |
| Pro Monthly / Annual (global fallback) | **$1.99 / $14.99** | Play templates other regions from USD. |
| Top-up: Minutes 60 | **Rs 49** | Consumable, 60 cloud minutes |
| Top-up: Minutes 150 | **Rs 99** | Consumable, 150 cloud minutes, "Better value" tag |

Play Console: one subscription `tacit_pro` with base plans `monthly` and `annual`; two consumable in-app products `tacit_minutes_60`, `tacit_minutes_150`. No Play-side free trial (the trial is server-granted). One developer-determined win-back offer at launch: 3 months at Rs 99 a month on the monthly plan.

### 2.2 The minutes wallet (founder decision)

Pro includes **90 cloud transcription minutes per month**. Beyond that, the user buys top-up packs.

- Included minutes reset on the billing anniversary. **Top-up minutes never expire** and are consumed only after the included minutes are gone. (A pack a user paid for must never evaporate; expiring paid minutes is the single fastest way to a one-star review.)
- Metering unit: audio duration measured server-side from the uploaded file, rounded up to the next 5 seconds per request. Only transcription consumes minutes; summaries and Ask are metered separately as calls (invisible fair-use caps: 3,000 summaries, 200 cloud questions a month).
- When the wallet is empty, cloud transcription flips to on-device for the rest of the period (or until a top-up). The flip is announced once on the overlay (**"Cloud minutes are used up. This note was read on this phone."** with **"Add minutes"**, doc 02 §2.J) and once as a sheet in-app (§5.3). Nothing ever stops.

### 2.3 Stated unit economics (assumptions to validate before pricing goes public)

1. Median Pro user cloud-transcribes about 3 minutes a day, ~90 minutes a month; the included allowance is deliberately set at the median, so roughly half of active Pro users will buy packs in a heavy month.
2. Cloud ASR assumed at **Rs 0.30 per audio minute** at committed volume. Included-90 ASR cost: Rs 27.
3. Cloud LLM (summaries, chain briefs, Ask): ~Rs 10 a month at typical usage. Infra and storage: ~Rs 8.
4. Median COGS: **~Rs 45 a month**. Monthly plan nets Rs 110 after the 15 percent Play fee: **~59 percent gross margin**. Annual nets Rs 70.75 a month: ~36 percent, acceptable (annual buyers skew lighter and prepaid).
5. Top-up margins: Minutes 60 nets Rs 41.65 against Rs 18 ASR (**~57 percent**); Minutes 150 nets Rs 84.15 against Rs 45 (**~46 percent**). Packs are margin-accretive at the assumed rate.
6. **Single biggest financial risk:** the assumed ASR rate. At Rs 0.50 per minute the included-90 COGS rises to Rs 63 and monthly margin falls to ~43 percent; the pack prices then need revisiting. Resolve the vendor contract before prices are public.

## 3. The trial

**Structure (founder decision): 7 days or 25 cloud notes, whichever ends first.** Server-granted at an explicit tap (**"Start free trial"** on the onboarding fork or any paywall), no card, no Play involvement, one per Google account ever (`trial_used`). Signing in alone never starts the trial (restoring a purchase or deleting an account must not burn it).

- One line of UI copy everywhere: **"Free for 7 days or 25 notes, whichever comes first."**
- During the trial: plan lines read **"Pro trial · 5 days left"** or **"Pro trial · 9 notes left"** (whichever bound is nearer). Full Pro behavior; trial Ask allowance 50 questions.
- **Nearing the end** (2 days or 5 notes remaining, whichever fires first): one notification: **"Your Pro trial is almost over"** · **"Cloud accuracy, sync, and Ask continue with Pro. Everything on this phone stays free."** Cloud-only users (no offline pack) also get a sheet on next open: title **"Your trial is almost over."**, body **"Keep cloud accuracy with Pro, or download the free offline pack so notes keep transcribing on this phone. Either way, everything you have transcribed stays."**, buttons **"Keep Pro · Rs 129 a month"**, **"Download the offline pack · 360 MB"**, ghost **"Later"**.
- **Expiry: the graceful downgrade.** On first open after expiry, the post-trial sheet, once: overline **"TACIT PRO"**, title **"Your Pro trial has ended."**, body **"Everything you transcribed stays, and TACIT keeps reading notes on this phone, free forever. Cloud accuracy, sharper summaries, sync, and Ask beyond the monthly five now need Pro."**, buttons **"Keep Pro · Rs 129 a month"** / ghost **"Stay free"**. If the offline pack is absent, an amber inline card above the buttons: **"Notes need a reader. Download the free offline pack (360 MB) so transcription continues on this phone."** with ghost **"Download now"**.

**Downgrade matrix** (applies equally to refunds, holds, and founder-plan expiry). Nothing is deleted, ever:

| Surface | Pro / trial | After downgrade |
|---|---|---|
| Cloud transcription toggle | On | Forced off; row keeps its place with a PRO tag; tap opens the paywall |
| Output style and language pickers | Visible | Hidden (cloud-only controls) |
| Cloud summaries and Ask toggle | On | Forced off, PRO tag |
| Sync | Continuous | Paused; cloud copy retained; one-time free restore stays available (§7) |
| Catch up 180 days | Available | PRO tag, opens paywall |
| Ask | Cloud | On-device if the pack exists, plus 5 free cloud questions a month |
| Unused top-up minutes | Spendable | Kept; spendable again the moment Pro resumes (they never expire) |
| All transcripts | n/a | Kept, forever, locally |

**Win-back:** day 3 after any lapse, one notification (**"Cloud accuracy and sync are waiting when you want them. Your notes are kept."**). Day 21: the Rs 99 x 3 months Play offer becomes available and renders as an offer chip on the paywall. Never more than that; Library and Search never nag.

## 4. The paywall screen (`paywall?source=`)

Full screen, scrollable, paper background. Sources: onboarding, ask, backfill, settings, trial_end, welcome_back, account.

1. Top bar: back arrow only. No timers, no fake urgency.
2. Header: Spark TacitIcon, title (Fraunces) **"TACIT Pro."**, subtitle **"Cloud accuracy, sharper summaries, and your notes on every phone."**
3. Contextual line by source: ask **"You have used this month's five free questions."** · backfill **"Catch up as far as 180 days with cloud accuracy."** · welcome_back **"412 notes are backed up from your other phone."** (live count) · others omit.
4. Feature table (FREE and PRO check columns): reads as they play (✓/✓); transcription and summaries on this phone (✓/✓); search, chains, action chips (✓/✓); cloud accuracy in 23 Indian languages (·/✓); five output styles (·/✓); sharper summaries and action items (·/✓); Ask without the monthly five ("5 a month"/✓); backup and sync across devices ("one-time restore"/✓); Catch up to 180 days ("90 days"/✓); chain briefs on every device (·/✓); **"90 cloud minutes a month included"** (·/✓, caption **"top-ups from Rs 49"**).
5. Price row: two PriceCards. Monthly **"Rs 129" / "per month"**; Annual (default selected) **"Rs 999" / "per year"**, tag **"SAVE 35%"**, caption **"Rs 83 a month"**. Win-back offer chip renders above when Play grants it: **"3 months at Rs 99 a month"**.
6. Primary CTA: trial unused → **"Start free trial"** (caption beneath: **"7 days or 25 notes, whichever comes first. No card needed."**); trial used or expired → **"Go Pro"** (Play billing flow; if signed out, inline **"Pro is tied to your Google account, so sign in first."** then the sign-in sheet); lapsed subscriber → **"Resume Pro"**.
7. Ghost: **"Restore purchase"** (queries Play, re-attaches server-side; success → confirmation; none → **"No purchase found for this Google account."**).
8. Legal footer: **"Billed through Google Play. Cancel anytime in Play; access continues to the end of the period. Terms · Privacy Policy."**

States: loading (price cards shimmer, CTA disabled); Play unreachable (**"Google Play is unreachable. Check your connection and try again."** + **"Retry"**; the feature table still renders, the sell lands offline); success (lower half crossfades to the ring-check badge, title **"Pro is on."**, caption **"Cloud accuracy from your very next note."**, button **"Done"**); pending (breathing Active pill **"Payment processing"** + **"Google Play is confirming your payment. Pro unlocks the moment it clears, usually within a few minutes."**, mirrored on the Account plan card; common with UPI); declined (**"Google Play could not complete the purchase. You have not been charged."**); user-cancelled sheet (silent return).

## 5. The minutes wallet UX

### 5.1 The meter

Lives on the Account screen (doc 05): **"Cloud minutes"** MeterRow, caption **"62 of 90 included · resets 14 Aug"**; when top-up minutes exist a second value row: **"Top-up balance · 45 min"** with the caption **"Never expires."** A compact **"Add minutes"** ghost button sits beside the meter at all times.

### 5.2 At 80 percent of included minutes

No interruption. The meter caption tints amber with an Attention pill **"Running low"**. One notification per period: **"Cloud minutes: 72 of 90 used"** · **"Top up anytime, or TACIT reads on this phone when they run out. Included minutes reset on 14 Aug."**

### 5.3 At 100 percent: the top-up sheet

Trigger: the first metered call returning the server's `quota_exceeded` response. The client flips routing to on-device immediately (the overlay announces it once, doc 02 §2.J) and shows this sheet on next app open, once per period:

- Overline **"TACIT CLOUD"**, title **"This month's included minutes are used."**
- Body: **"Notes keep transcribing on this phone, so nothing stops. Add minutes to keep cloud accuracy, or wait for {14 Aug}."**
- Pack rows (PriceCard style): **"60 minutes · Rs 49"** and **"150 minutes · Rs 99"** (tag **"BETTER VALUE"**).
- TacitButton: **"Add minutes"** (launches the Play consumable flow for the selected pack; on success, snackbar **"Minutes added. Cloud accuracy is back."** and routing flips to cloud).
- Ghost: **"Continue on this phone"** → dismiss.

Ask at the Pro fair-use cap behaves the same shape, without commerce: **"This month's cloud questions are used. They reset on 14 Aug."** with on-device fallback per doc 03 §4.3.

## 6. Every upgrade surface (inventory with triggers)

| Surface | Trigger | Primary copy |
|---|---|---|
| Onboarding fork (doc 01 W2) | First run | Card: "Free for 7 days or 25 notes. Then TACIT Pro, Rs 129/month, cancel anytime." |
| Ask exhausted card (doc 03 §4.3) | 6th cloud question in a month, free user | "Ask without limits." |
| Ask idle caption | Signed-out free user in Ask | "Five cloud questions free each month when you sign in. On this phone, Ask is always free with the summaries pack." |
| Catch up sheet, 180-day row | Free user opens the sheet | PRO tag; "Bring half a year of notes back, with cloud accuracy." → paywall(source=backfill). The row never computes counts for non-entitled users (never do the work before the sale). |
| Settings account section | Signed out | "TACIT reads every note on this phone, free forever. Pro adds cloud accuracy, sharper summaries, Ask, and your notes on every device." + "Sign in with Google" + link "See what Pro adds" |
| Post-trial sheet | First open after expiry | "Your Pro trial has ended." |
| Top-up sheet | Included minutes exhausted | "This month's included minutes are used." |
| Second-device landing (doc 05 §3) | Sign-in on a fresh install with cloud data | "Your library is waiting." with the free restore plus the Pro sync pitch |
| Cloud toggles, free user | Tap on a PRO-tagged row | Paywall(source=settings) |

The overlay card itself never upsells; its only commercial copy is the once-per-month quota notice, which leads with what happened.

## 7. Lapsed users are never data-hostaged

Any signed-in account, regardless of plan, can perform a **one-time free restore** of its existing cloud backup onto a device (pull only, no ongoing sync). What Pro sells is continuous sync, not access to your own words. Surfaces:
- Second-device landing, free account: primary **"Bring my notes here"** (runs the free restore) with the Pro pitch beneath (doc 05 §3).
- Account screen, free plan with a backup: **"412 notes are backed up. Bring them to this phone free, or keep both phones in step with Pro."**
- Cloud-side export also exists (doc 05 §4): the server can produce a complete export archive on demand.

## 8. Catch up sheet (quota-aware)

Rows: **"Last 7 days"**, **"Last 30 days"**, **"Last 90 days"**, **"Last 180 days"** (PRO). Live counts kept ("counting…" → **"{n} notes to catch up"** / **"nothing new"**). Entitled users with cloud transcription on see **"· about {m} cloud minutes"** and **"· about {MB} upload"** appended, plus a **"Wait for Wi-Fi"** checkbox when on metered data (a 180-day run can upload hundreds of MB; data packs are real money). If the estimate exceeds the wallet: amber line **"About 160 cloud minutes, but 58 remain. The rest transcribes on this phone."** Selection proceeds with mixed routing; consistent with nothing-ever-stops. Free users see no cloud captions at all (on-device is the default story, not a caveat).

## 9. Play Billing flow reference

| Play state | Entitlement | User sees |
|---|---|---|
| PURCHASED | Pro after server verify | Paywall confirmation "Pro is on." |
| PENDING (UPI, cash) | Unchanged | "Payment processing" pill on paywall and plan card |
| Declined / error | Unchanged | "Google Play could not complete the purchase. You have not been charged." |
| Cancelled, in period | Pro until period end | Plan card "Until 14 Aug · will not renew" + "Resume Pro" |
| Grace period | Pro, temporarily | Attention pill "Payment issue · Pro until 17 Aug" + "Fix in Google Play" + one notification |
| Account hold | Free behavior | "On hold · cloud features paused" + fix button + one notification |
| Paused | Free behavior | "Paused · resume in Google Play" |
| Revoked / refunded | Free immediately | Silent downgrade; sheet titled "Pro has ended." on next open |
| Consumable PURCHASED | Wallet credited after server verify | "Minutes added. Cloud accuracy is back." |
| Consumable PENDING | Unchanged | "Payment processing" on the top-up sheet |
| Restore | Per verification | Success "Pro is on." / "No purchase found for this Google account." |

Entitlement truth lives on the server (every Pro feature requires the server anyway); the client caches the last-known entitlement for rendering only. **"Manage subscription"** lives in exactly one place: the Account screen plan card (deep link to Play subscriptions).

## 10. Beta migration (current no-billing users)

- At billing launch the server marks every pre-cutoff account as plan `founder`, expiring 90 days after launch. Plan card: **"Founder preview · Pro until {date}, our thanks for testing."** Standard wallet applies.
- 7 days before expiry, one notification: **"The founder preview ends {date}"** · **"Pro continues at Rs 129 a month, or Rs 999 a year. Everything on this phone stays free."** At expiry: the standard graceful downgrade with the sheet title **"The founder preview has ended."**
- Release builds ignore any persisted developer Server URL and use the baked production endpoint; sign-in state is preserved so beta users keep accounts and libraries without re-auth.

## 11. New components and icons

- **ProTag** (amber-outline "PRO" capsule), **PlanCard**, **PriceCard** (selection fades and scales, no height animation), **MeterRow** (label + ProgressCapsule + caption), **FeatureTable** (FREE and PRO check columns).
- New TacitIcons: Spark (Pro accent glyph), Meter (usage gauge), Export (tray with rising arrow), Devices (two offset phones). Cloud is already required by doc 02.

## 12. Change ledger

1. Money exists: subscription, wallet, top-ups, entitlements; today there is none of this.
2. The 90-minute wallet replaces both unbounded spend and a silent fair-use cap; the flip to on-device is always announced and top-ups are one tap.
3. Trial is explicit, card-free, and double-bounded (7 days or 25 notes); it can never start by accident.
4. Downgrades are graceful and lossless; top-up minutes survive lapses; lapsed users keep a free path to their own data.
5. Every technical string in the money path is de-jargonized (full map in doc 07).
6. The Server URL field and developer messages leave user builds.

### Server dependencies (full contract in doc 10)

Entitlement endpoint with plan, state, trial bounds, and wallet; trial-start endpoint; Play purchase and consumable verification plus RTDN; metering on transcribe, summarize, ask; 403 `not_entitled`, 402 `upgrade_required`, 429 `quota_exceeded` response shapes with wallet fields; free-question counter; founder migration flag.
