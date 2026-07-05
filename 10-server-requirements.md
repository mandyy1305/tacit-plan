# 10 · Server Requirements (tacit-cloud)

Scope: everything the Go server must add or change to support this design. Today it has seven endpoints (`/v1/me`, `/v1/transcripts` push and pull, `/v1/transcribe`, `/v1/summarize`, `/v1/ask`, `/v1/search` unused, `/healthz`), Firebase ID-token auth, MongoDB, and **zero metering, zero quotas, zero billing**. Costs are unbounded per user; nothing here is optional for a paid launch.

## 1. Data model additions (MongoDB)

- **`entitlements`**: `{ uid, plan: "free"|"trial"|"pro_monthly"|"pro_annual"|"founder", state: "active"|"grace"|"hold"|"paused"|"cancelled", purchase_token, product_id, base_plan_id, period_end_ms, trial_used: bool, trial_started_ms, trial_ends_ms, trial_notes_used, created_ms, updated_ms }`
- **`usage_counters`**: `{ uid, period_key (billing-anchored for Pro, calendar month for free), transcribe_seconds, summarize_calls, ask_calls, free_ask_used, updated_ms }`
- **`wallets`**: `{ uid, topup_seconds_balance, lifetime_topup_seconds, updated_ms }` (top-up minutes never expire; consumed only after the included allowance).
- **`purchases`**: append-only ledger of verified Play purchases and consumables `{ uid, kind: "sub"|"consumable", product_id, purchase_token, order_id, state, verified_ms }` (idempotency by purchase_token).
- **`devices`**: `{ uid, device_id, name, last_sync_ms }` (drives the Account devices list; pruned at 60 days).
- **`restores`**: `{ uid, restored_once: bool, restored_ms }` (the free one-time restore grant).
- **Transcript record schema additions**: `durationSec`, `source` ("local"|"cloud"), `outputStyle`, `language`, `originDeviceId`, `chainId`, `chainPart`, `chainCount`. Powers card durations, provenance badges, the "audio is on your other phone" reader state, and chain rendering on devices that never saw the audio.
- **`chains` collection**: synced chain briefs `{ uid, chainId, raw, updatedAtMs, deletedAtMs }`.

## 2. Endpoints

### Entitlement and trial

- **`GET /v1/entitlement`** → `{ plan, state, periodEndMs, trial: { used, endsMs, notesLeft }, minutes: { includedSeconds, usedSeconds, topupSeconds, resetsAtMs }, ask: { freeLeft, resetsAtMs }, transcriptCount, deviceCount }`. The app caches and refreshes on resume; every plan-aware surface renders from this one payload. (Extends or replaces `/v1/me`.)
- **`POST /v1/trial/start`** → starts the 7-days-or-25-notes trial. Only an explicit client tap calls this; signing in never starts it (restore and deletion flows must not burn the one trial). Idempotent; 409 if `trial_used`.

### Billing (Google Play)

- **`POST /v1/billing/play/verify`** `{ productId, purchaseToken }` → verifies against the Play Developer API, acknowledges, writes `purchases` and `entitlements` (subscription) or credits `wallets` (consumable minutes: `tacit_minutes_60` → 3600 s, `tacit_minutes_150` → 9000 s). Returns the fresh entitlement payload. Idempotent per token.
- **RTDN consumer** (Pub/Sub push endpoint): handles renewals, grace, hold, pause, cancel, revoke, resubscribe; updates `entitlements`; the client learns on next entitlement refresh.

### Metering and enforcement (on `/v1/transcribe`, `/v1/summarize`, `/v1/ask`)

- Transcribe: measure decoded audio duration server-side, round up to 5 s, deduct from included allowance first, then wallet. Summarize and Ask: count calls; free Ask decrements `free_ask_used` (allowance 5 per calendar month; trial allowance 50).
- **Error contract** (the client maps these to specific sheets, so shapes are binding):
  - `403 { "error": "not_entitled", "feature": "transcribe"|"summarize"|"ask" }`: signed-in free user calling a Pro endpoint (except the Ask taste). Client shows the paywall.
  - `402 { "error": "upgrade_required", "feature": "ask", "resetsAtMs": … }`: free Ask taste exhausted. Client shows the exhausted card.
  - `429 { "error": "quota_exceeded", "feature": "transcribe", "includedSeconds": 5400, "usedSeconds": 5400, "topupSeconds": 0, "resetsAtMs": … }`: wallet empty. Client flips to on-device, announces once on the overlay, offers the top-up sheet.
  - `402 { "error": "trial_expired" }`: trial over, no subscription. Client flips cloud routing off and shows the post-trial sheet.
- Internal abuse guards (not user-visible): 3,000 summarize calls and 200 cloud Ask calls per month return `429 quota_exceeded` with `feature` set accordingly.

### Sync and data

- **`PUT /v1/transcripts` and `GET /v1/transcripts?since=`**: unchanged mechanics (batch upsert, last-write-wins on updatedAtMs, tombstones, paging), extended with the new record fields. Push is rejected with `403 not_entitled` for free-plan accounts EXCEPT during an active one-time restore or the trial; pull is allowed for the one-time restore.
- **`POST /v1/restore/start`** → authorizes the free one-time restore (checks `restores`, marks used, opens a pull window). The lapsed user's own data is never hostage; continuous sync is what Pro sells.
- **`PUT /v1/chains` and `GET /v1/chains?since=`**: chain-brief sync, same cursor and tombstone pattern.
- **`GET /v1/export`** → streams a complete archive (JSON plus readable text) of the account's transcripts and briefs. Backs the web deletion page's "download first" affordance; the in-app export is client-local and does not need this.
- **`DELETE /v1/account`** → erases user record, transcripts, chains, counters, wallet, devices, purchases ledger (retaining only what tax law requires), revokes tokens; returns 202 with a completion window. Required by Play.
- **Web deletion page** (hosted): sign in with Google, confirm, calls the same deletion; linked from the Play listing.

### Housekeeping

- `/healthz` stays unauthenticated and cheap (client reachability probe).
- `GET /v1/search` is unused by the app: remove it or leave dormant behind a flag; do not document it publicly.

## 3. Production hardening (blocking)

1. **Remove the DEV_UID auth bypass** from production builds of the server (compile-time or config-refused in prod mode).
2. TLS only; the app's release build drops cleartext and bakes the production base URL (the user-facing Server URL field is gone; a debug-only field remains in the app's Developer section).
3. Rate limiting per uid and per IP on the expensive endpoints; request-size guards stay (audio 32 MB, text 24k chars, question 500 chars).
4. Secrets (ASR and LLM vendor keys, Play service account) via environment or secret manager; the Play Developer API service account needs the `androidpublisher` scope.
5. Idempotency on all billing writes; clock-skew tolerance on entitlement checks; structured logs for every metering deduction (the unit economics in doc 04 §2.3 must be verifiable from these logs).
6. Backups for MongoDB with the deletion endpoint propagating into backups per policy (document the retention window in the privacy policy).

## 4. Beta migration

- At billing launch, mark every account created before the cutoff as `plan: "founder"`, `period_end_ms: launch + 90 days`.
- Founder accounts get the standard 90-minute wallet and full Pro behavior; the client renders "Founder preview · Pro until {date}".
- At expiry, the standard downgrade flow applies (the client sheet swaps its title). Server sends nothing; the client reads the entitlement.
- Existing user data (transcripts already synced during beta) is retained regardless of plan.

## 5. Sequencing (server-side critical path)

1. Entitlements plus trial (unblocks the onboarding fork and all plan-aware UI).
2. Metering plus the error contract (unblocks quota UX; before this ships, cloud endpoints must at minimum be gated behind entitlement to stop unbounded spend).
3. Play billing verify plus RTDN (unblocks real purchases).
4. Wallet and consumables (unblocks top-ups).
5. Transcript schema additions and chain sync (unblocks provenance, durations, second-device chains).
6. Restore grant, export, account deletion, web page (unblocks Play submission).
7. DEV_UID removal, TLS, rate limits (hardening gate before any public traffic).
