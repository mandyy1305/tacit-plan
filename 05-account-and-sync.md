# 05 · Account, Sync, and Data Controls

Scope: the new Account screen, sync UX and error surfacing, the second-device landing, export, cloud-data deletion, account deletion, and sign-out. Play requires the in-app account deletion flow here plus a matching web deletion page (server deliverable, doc 10).

## 1. Routes and placement

- New route `account`, pushed from Settings. The Settings "Account" section collapses to: the signed-out pitch (doc 04 §6) or, when signed in, a single LinkRow into `account` titled with the account email and subtitled with the plan state: **"TACIT Pro · renews 14 Aug"** / **"Pro trial · 5 days left"** / **"Pro trial · 9 notes left"** / **"Pro until 14 Aug · will not renew"** / **"Free plan"** / **"Payment issue · fix in Google Play"** (error tint) / **"On hold · cloud paused"** (error tint) / **"Founder preview · Pro until 4 Sep"**.
- New route `welcomeback` (section 3), shown once after sign-in on a fresh install with existing cloud data.
- Rationale for a dedicated screen: meters, devices, export, and deletion do not fit a settings section, and "Manage subscription" must live in exactly one never-hunted-for place.

## 2. The Account screen

Full screen, back arrow, title **"Account"**. Loads from cache instantly, refreshes from the entitlement endpoint. Top to bottom:

1. **Profile block**: 48 dp avatar (primaryContainer circle, Fraunces initial), display name, email.
2. **PlanCard** (states):
   - Pro: **"TACIT Pro"** · **"Monthly · renews 14 Aug · Rs 129"** (or annual equivalent). LinkRow inside: **"Manage subscription"**, subtitle **"Opens Google Play"** → the Play subscriptions deep link. The only place this link exists.
   - Trial: **"Pro trial"** · **"5 days or 9 notes left · then Rs 129 a month or free"** + compact **"Keep Pro"** → paywall.
   - Cancelled but active: **"Until 14 Aug · will not renew"** + ghost **"Resume Pro"**.
   - Grace: Attention pill **"Payment issue · Pro until 17 Aug"**, body **"Google Play could not renew your subscription. Update your payment method to keep cloud features."**, button **"Fix in Google Play"**.
   - Hold: Attention pill **"On hold · cloud features paused"**, same fix button; features behave as free while on hold.
   - Pending purchase: breathing Active pill **"Payment processing"**.
   - Free: **"Free plan"** · **"Everything on this phone, free forever."** + compact **"See what Pro adds"**.
   - Founder: **"Founder preview"** · **"Pro until 4 Sep, our thanks for testing."**
3. **USAGE THIS MONTH** (Meter icon). Pro or trial:
   - MeterRow **"Cloud minutes"**: **"62 of 90 included · resets 14 Aug"**; at 80 percent the caption tints amber with an Attention pill **"Running low"**. Beside the meter, ghost **"Add minutes"** → top-up sheet (doc 04 §5.3).
   - Value row **"Top-up balance · 45 min"**, caption **"Never expires."** (rendered only when nonzero).
   - Value row **"Cloud questions · 38 asked"** (fair use never rendered unless reached).
   - Free plan: single MeterRow **"Free cloud questions · 2 of 5 · resets 1 Aug"**.
   - Loading: shimmer capsules. Offline: cached values + caption **"Offline · last updated 2 h ago"**.
4. **BACKUP AND SYNC** (Cloud icon).
   - Status row: **"Synced 4 min ago"** / **"Syncing…"** / **"Not synced yet"** / free plan: **"Backup paused on the free plan"**. Ghost **"Sync now"** (Pro/trial only).
   - **Sync problems become visible** (today they are silent): if the last three sync attempts failed, the status row swaps to an Attention state: **"Backup hasn't run since 2 Jul"** with ghost **"Retry"** and a one-line reason in plain words: **"TACIT Cloud was unreachable."** / **"Your session expired. Sign in again."** A paying user must be able to tell backup is broken.
   - Free plan with an existing backup: **"412 notes are backed up. Bring them to this phone free, or keep both phones in step with Pro."** + ghost **"Bring my notes here"** (the one-time restore) + ghost **"See TACIT Pro"**.
   - **Devices** (Devices icon): rows of device name + relative last sync; this phone gets a tertiary **"THIS PHONE"** tag. Caption: **"A device drops off this list 60 days after its last sync."** No remove action in v1 (sign out on that device instead).
5. **YOUR DATA**.
   - LinkRow (Export icon) **"Export your notes"**, subtitle **"Save every transcript and summary as a file."** → system create-document flow → `tacit-notes-2026-07-05.zip` containing `notes.txt` (readable, grouped by chat, dated) and `notes.json` (machine-readable). Entirely local; also available signed out from Settings. States: **"Preparing your export…"** (indeterminate capsule) → snackbar **"Saved. Your notes are in one file."** / **"Could not save the export. Try again."**
   - LinkRow **"Delete cloud copy"**, subtitle **"Removes your notes from TACIT Cloud. This phone keeps its own."** Confirm: title **"Delete your cloud copy?"**, body **"Every note backed up to TACIT Cloud is removed. Notes on this phone stay. Backup starts fresh if you sync again."**, buttons **"Delete cloud copy"** (error color) / **"Cancel"**. Success snackbar **"Cloud copy deleted."**
   - LinkRow **"Delete account"** (error-tinted), subtitle **"Deletes your account and everything in TACIT Cloud."** → sheet:
     - Title **"Delete your account?"**; bullets: **"Your cloud copy of every note"** · **"Your usage records and minutes balance"** · **"Your account itself"**.
     - Checkbox **"Also erase notes from this phone"** (off by default).
     - Note: **"Subscriptions are billed by Google Play. Deleting your account does not cancel a subscription; cancel it in Google Play too."** + LinkRow **"Open Google Play subscriptions"**. (Skipping this warning is a guaranteed support ticket.)
     - Button (error colors) **"Delete forever"** → final dialog **"This cannot be undone."** · **"Your account and cloud data are erased immediately."** → full-sheet **"Deleting…"** capsule → signed out, popped to Settings, snackbar **"Your account is deleted."** Failure: **"Could not finish deleting. Nothing was removed. Try again."**
6. **Sign out** (ghost, full width, bottom). Confirm dialog (today sign-out is instant and silent): title **"Sign out?"**, body **"Your notes stay on this phone. Backup, cloud features, and Pro pause until you sign in again."** If no offline pack is installed, add: **"Without the offline pack, new notes can't be read until you sign in or download it."** Buttons **"Sign out"** / **"Cancel"**.

Accessibility: every row at least 48 dp; meters expose TalkBack values ("Cloud minutes, 62 of 90 used, resets 14 August").

## 3. Second-device sign-in: the `welcomeback` landing

Trigger: sign-in completes on an install whose local store is empty or near-empty, and the account reports existing transcripts. Shown once. Skipped when the count is zero.

**Pro or trial account (sync entitled):**
- Ring-check badge (the MATCHED motif). Title (Fraunces): **"Welcome back."** Body: **"412 notes from your other phone are on their way."**
- ProgressCapsule: **"Bringing your library… 180 of 412"** (sync continues in background if the user leaves).
- Button **"Take me home"**; if device grants are incomplete, it routes into the remaining setup steps with the caption **"Next, set up listening so notes transcribe here too."**

**Free account (the strongest Pro hook, honestly played):**
- Cloud icon. Title: **"Your library is waiting."**
- Body: **"412 notes are backed up from your other phone. Bring them here free. Pro keeps both phones in step and backs up every new note."**
- Primary **"Bring my notes here"** → runs the one-time free restore with the same progress capsule. On completion, a quiet card: **"From here on, new notes sync only with Pro."** + ghost **"See TACIT Pro"**.
- Ghost **"Not now"** → Home. The Account backup section keeps the persistent echo (§2.4).

Design rule: the user's own words are never held hostage. The restore is free; continuity is what Pro sells.

## 4. Sync behavior (user-visible contract)

- Sync triggers: app start, resume, after sign-in, after every successful transcription, on deletion (tombstone), manual Sync now. Push then pull, batched, last-write-wins on update time, tombstones for deletions (existing engine, unchanged).
- What syncs: transcripts (now including duration, source, output style, language, chain membership, origin device), chain briefs (new), and deletions. What never syncs: Ask history, the sound-signature index, audio files.
- First full sync and any restore respect a Wi-Fi-preferred default with a **"Use mobile data"** override (large libraries are megabytes of text; cheap, but the principle is stated).
- Undo interplay: local deletes are soft for 6 seconds (docs 03); tombstones queue only after the undo window expires. A device syncing inside the window may briefly resurrect a record on the other phone; accepted trade, last-write-wins resolves it.

## 5. Change ledger

1. A real Account screen exists: plan, wallet meters, devices, data controls; Settings keeps only a doorway row.
2. Sync failures surface with a reason and a retry; backup can no longer break silently.
3. Second-device landing with a free one-time restore; the lapsed-user data-hostage path is designed out.
4. Export (local zip, txt plus json) for everyone, signed in or not.
5. Cloud-copy deletion, full account deletion with the Play-subscription warning, and a sign-out confirm that states exactly what pauses.

### Server dependencies (contract in doc 10)

Entitlement payload with wallet and device list; one-time restore grant for free accounts; export endpoint (optional server-side variant); DELETE account; chain-brief sync; transcript schema additions.
