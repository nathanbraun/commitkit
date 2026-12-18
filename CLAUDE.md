# CLAUDE.md
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What Is This

CommitKit is a commitment accountability ecosystem — users set goals (productivity timers, screen time limits, habits), and the system enforces them through financial stakes via Stripe. This directory contains 7 independent projects (each with its own git repo) that work together.

Historical note: earlier there were separate `commitkit-timer` (standalone Tauri timer) and `commitkit-web` (Next.js web app for plans + AI evaluation) projects. Both were folded into `commitkit-desktop`, which now owns timer, screen-time, plans, and project features in a single Tauri app. If you see references to those old project names in commit history or stale docs, map them to `commitkit-desktop`.

## Projects

| Directory | What It Is | Stack |
|-----------|-----------|-------|
| `commitkit-desktop` | Desktop app — Goals (with AI evaluation), Limits (Goals of usage checks), productivity timers, projects. Subsumes the former `commitkit-web` and `commitkit-timer`. | Tauri 2, Next.js 16, Rust, SQLite |
| `commitkit-server` | Backend API for mobile + desktop; owns enforcement ledger and Stripe charges | Express, Drizzle ORM, PostgreSQL, Stripe |
| `commitkit-eval` | Activity evaluation library (pure logic used by desktop + CLI) | Rust 2024 |
| `commitkit-monitor` | macOS activity monitoring daemon + app warning system | Rust 2024 |
| `commitkit-rules` | Shared builder + HTTP helpers for the monitor's `/api/domain-rules` contract. Used by desktop and CLI so both produce an identical wire format. | Rust 2024 |
| `commitkit-data` | Shared SQLite operations on the desktop's `commitkit.db` — project/list resolution, list UUID↔id translation. Used by desktop and CLI so the union of template + project lists is computed identically. | Rust 2024 |
| `commitkit-mobile` | Phone app (Android; iPhone since 2026-12-09 without lists, the gate or limits, which iOS doesn't allow) — the phone's side of Goals: phone lists, the before-distractions gate (accessibility-service warning; Continue charges), and verdicts for usage checks on phone lists. Any commitment can be made and edited on the phone too (2026-12-17), days scheduled or not, with every kind of check; what only a Mac does is greyed out until the account has one (`users.desktop_seen_at`, stamped like `phone_seen_at` and served by `/api/user/preferences`). `PUT /api/plans/:id`'s `edit_report.waiting_requirement_ids` lists the checks locked days kept, so a client can say what an edit didn't reach. Its editor shares the desktop's `lib/commitment-core` as a copy (`commitkit-mobile/scripts/sync-core.sh`). | React Native 0.81, Expo 54, Kotlin |
| `commitkit-mobile-legacy` | **Retired (2026-10-30).** The old screen-time app (was `commitkit-mobile`; GitHub repo renamed and archived 2026-10-30). The current `commitkit-mobile` (formerly `commitkit-distractions`, renamed 2026-10-30) replaced it and the server's screen-time stack is gone. Kept for reference only. | React Native 0.81, Expo 54, SQLite, Stripe |
| `commitkit-cli` | Terminal focus timer (`commit` binary) — project-scoped; runs sessions that report completions counted toward Goal timer checks; pushes rules to the monitor; evaluates via commitkit-eval. (No longer stakes individual timers — Phase 2.) | Rust 2024 |
| `commitkit-site` | commitkit.com (2026-12-10): placeholder homepage, privacy policy, terms of service. The Google OAuth consent screen (project CommitKit, owned by nate@commitkit.com, In production since 2026-12-10, no logo so no brand verification) links to `/privacy` and `/terms`; keep both in step with what the apps and server do. Deploy is manual and only through `./deploy.sh` (Netlify site `commitkit-site`; DNS at Porkbun): a bare `netlify deploy` would remove the app download. The download is unlisted, not private: `https://commitkit.com/dl/<download-token>/CommitKit-<arch>.dmg`, token in the repo's `download-token`. The disk images aren't in git, so each deploy re-uploads them, fetching from the live site any chip it wasn't handed. | Astro 7, Netlify |

Six projects have their own `CLAUDE.md` with detailed architecture: `commitkit-desktop`, `commitkit-mobile`, `commitkit-mobile-legacy`, `commitkit-monitor`, `commitkit-rules`, `commitkit-cli`. Read those when working in a specific project. `commitkit-server`, `commitkit-eval`, and `commitkit-data` have no sub-CLAUDE.md yet.

## Common Commands

**JS/TS projects** use **pnpm** (not npm/yarn). Rust projects use **cargo**.

### commitkit-desktop (Tauri)
```bash
pnpm tauri:dev          # Full app (frontend + Rust backend)
pnpm dev                # Next.js frontend only
pnpm build              # Next.js static export
pnpm tauri:build        # Production binary
pnpm type-check         # tsc --noEmit
pnpm test               # Vitest
pnpm test:watch         # Vitest watch mode
pnpm clear-db           # Delete local SQLite DB
```
No lint script is configured.

**Building on another Mac** (e.g. the laptop): `./build-desktop.sh [--install]` from this root repo. It fast-forwards the desktop and its sibling repos (eval, rules, data, monitor, cli; a repo off `main`, dirty or diverged is skipped with a warning), writes `commitkit-desktop/.env` from Railway's server-service variables if it's missing, signs with the Developer ID Application cert (`bundle.macOS.signingIdentity`, team P6R38BY35Y, since 2026-11-09) when the keychain has it — copy it to a new Mac as a `.p12` export (cert + private key) from Keychain Access, and install Apple's `DeveloperIDG2CA.cer` intermediate there if `security find-identity -v -p codesigning` shows 0 valid (the script says so); otherwise ad-hoc, so TCC grants reset on each rebuild, and builds the `.app`. `--install` swaps `/Applications/CommitKit.app`. `--dmg` (2026-12-09) makes the copy to hand out: it notarizes the app, staples it, wraps it in a disk image (`hdiutil`, with an Applications link), signs, notarizes and staples that, and prints Gatekeeper's verdict; output is `commitkit-desktop/src-tauri/target/release/bundle/dmg/CommitKit-<version>-<arch>.dmg`, for this Mac's chip only. Since 2026-12-10 it then publishes that file as the download on commitkit.com (`commitkit-site/deploy.sh --dmg`; `--no-publish` keeps it local; a failed publish warns and leaves the old download). It needs the Developer ID cert and a `notarytool` keychain profile named `commitkit-notary` (`xcrun notarytool store-credentials commitkit-notary --apple-id … --team-id P6R38BY35Y`, with an app-specific password; `NOTARY_PROFILE` overrides the name). The Chrome extension is in the bundle since 2026-12-09 (copied to `~/.commitkit/extension/chrome` on app start, for people without the repo); on a dev Mac it still loads unpacked from `commitkit-monitor/chrome-extension` (and `firefox-extension`), and the script says when a pull changed them and they need a reload.

### commitkit-mobile (React Native/Expo, Android + iPhone)
See `commitkit-mobile/CLAUDE.md` — Expo Go doesn't work (custom native modules); build a dev client.

### commitkit-server (Express API)
```bash
pnpm dev                        # Dev server
pnpm build                      # TypeScript build
pnpm test                       # Vitest
pnpm test:watch                 # Vitest watch mode
pnpm db:studio                  # Drizzle Studio
pnpm cron:commitment-failures   # Unified: charges for missed check-ins, timer deadlines, and plan deadlines
pnpm cron:givedirectly-payout   # Batch penalty payouts to GiveDirectly via Mercury
```
The three old cron scripts (`cron:timer-failures`, `cron:plan-failures`, `cron:missed-checkins`) were merged into `cron:commitment-failures` — a single unified job that POSTs to `/api/cron/commitment-failures`.

### Rust Projects (commitkit-eval, commitkit-monitor, commitkit-rules, commitkit-cli)
```bash
cargo build             # Debug build
cargo build --release   # Release build
cargo test              # Run tests (commitkit-rules, commitkit-cli have them; commitkit-eval/monitor do not)
cargo run               # Run (commitkit-monitor daemon; commitkit-cli binary is `commit`)
```

`commitkit-cli` installs its binary as `commit` via `cargo install --path commitkit-cli`.

### Testing
```bash
# commitkit-desktop (Vitest)
cd commitkit-desktop && pnpm test        # Run tests
cd commitkit-desktop && pnpm test:watch  # Watch mode

# commitkit-mobile (Vitest)
cd commitkit-mobile && pnpm test         # Run tests
cd commitkit-mobile && pnpm test:watch   # Watch mode

# commitkit-server (Vitest)
cd commitkit-server && pnpm test         # Run tests
cd commitkit-server && pnpm test:watch   # Watch mode
```
Tests live in `__tests__/` in each JS project. Rust tests live inline (`#[cfg(test)]` modules). `commitkit-rules` and `commitkit-cli` have `cargo test` suites; `commitkit-eval` and `commitkit-monitor` do not yet.

## Railway (Production Infrastructure)

commitkit-server and its cron jobs run on Railway in the **CommitKit** project. The CLI is installed and authenticated.

```bash
# Link to the project (run from this directory)
railway link --project CommitKit --environment production

# Common operations
railway status --json                                    # Current context
railway service status --all --json                      # All services
railway logs --service commitkit-screentime-server --lines 100  # Server logs
railway logs --service missed-checkins-cron --lines 50   # Cron logs
railway variable list --service <svc> --json             # Service variables
```

### Services

| Service | What It Does |
|---------|-------------|
| `commitkit-screentime-server` | Main Express API (api.commitkit.com; the old api.screentime.commitkit.com was retired 2026-10-30) |
| `ck-st-prod` | PostgreSQL database (prod); `ck-st-dev` also exists for dev |
| `missed-checkins-cron` | Hourly at :05 — runs the unified `cron:commitment-failures` script (charges for missed Goal deadlines). Name is legacy — it once also charged screen-time check-ins and standalone timers. The :05 offset avoids racing client-side real-time reports for timers/plans that end on round times. |
| `givedirectly-payout-cron` | Batches GiveDirectly penalty payouts via Mercury. The cron service only POSTs to the server — the Mercury transfer code runs on `commitkit-screentime-server`, so all three `MERCURY_*` vars (`API_KEY`, `ACCOUNT_ID`, `RECIPIENT_ID`) must live **on the server service** (fixed 2026-07-14; they were misplaced on the cron service). Mercury expires API tokens after long disuse — payout volume is often below the $10 batch threshold, so expect to recreate the token occasionally (needs Read and Write — it POSTs transfers). The server has Railway Static Outbound IPs enabled (Settings → Networking; Pro plan), so the token's allowlist is `162.220.234.241`, `152.55.180.242`, `152.55.180.243` — not `0.0.0.0/0`. The IPs are shared with other Railway customers, and they change if the service moves region (update the allowlist first). Since 2026-10-26 the crons carry only `CRON_SECRET` (a `${{shared.CRON_SECRET}}` reference); keep `MERCURY_*` off them and out of shared variables. |

### Direct Database Access

`psql` is **not** installed on this machine. Use Node with the `pg` client that's already in `commitkit-server/node_modules` — no install needed:

```bash
DB_URL=$(railway variable list --service ck-st-prod --json | python3 -c "import sys,json; print(json.load(sys.stdin)['DATABASE_PUBLIC_URL'])")
cd commitkit-server && DATABASE_URL="$DB_URL" node -e "
const {Client} = require('pg');
(async () => {
  const c = new Client({connectionString: process.env.DATABASE_URL, ssl: {rejectUnauthorized: false}});
  await c.connect();
  const r = await c.query('SELECT id, email FROM users LIMIT 5');
  console.log(JSON.stringify(r.rows, null, 2));
  await c.end();
})();
"
```

(The Drizzle schema may not match what's in prod — column names like `frequency` or `device_type` from older snapshots may not exist. Inspect `information_schema.columns` first when in doubt.)

### Migrations

The server's Railway pre-deploy command is `pnpm run db:push` (drizzle-kit push against `schema.ts`). It applies **additive** changes (new tables/columns) automatically before the new code boots. Anything that would lose data (drops) it only prompts for, and the non-interactive default aborts — the deploy continues and nothing is dropped. So:
- **Additive:** edit `schema.ts`, write the `drizzle/NNNN_*.sql` file for the record, push. No manual step.
- **Drops and backfills:** hand-written `drizzle/NNNN_*.sql`, applied with `sh scripts/apply-migration.sh drizzle/NNNN_*.sql [...]` from `commitkit-server/` (each file in its own transaction). Drops go **after** the deploy that stops using the column; backfills go before the deploy that relies on them.
- A "THIS ACTION WILL CAUSE DATA LOSS" prompt in the deploy log means a drop migration hasn't been applied yet (2026-10-28: 0036, 0037, 0039 had piled up). Don't run drizzle-kit generate — the journal is abandoned past 0018.

For interactive sessions: `railway connect ck-st-prod` opens a psql shell using Railway's bundled binary (no local install needed).

### Deploying

The service is connected to its GitHub repo in the Railway console. **Deploying is `git push origin main`** — that's the whole procedure. Auto-deploy builds from the pushed commit.

**Do not use `railway up`.** It uploads your *working tree* as a one-off deployment that GitHub knows nothing about, so production ends up running code that exists in no commit, and the next push silently replaces it with whatever is on main. It also happily deploys uncommitted changes. (Learned 2026-07-15: a `railway up` shipped a prompt fix that only existed locally.)

Two ways a `railway up` goes wrong quietly, if you ever reach for it anyway:
- Run from the repo root instead of `commitkit-server/`, it ships only `docs/`, `.gitignore`, and this file, and dies at the Railpack stage. That's a *build* failure — Railway keeps the previous deployment serving, so `/health` still returns 200 and nothing looks broken.
- It returns as soon as the upload starts, so its output never reports the outcome.

Either way, never conclude a deploy landed from the command's output or from a "Server running on port 8080" line in `railway logs` (that's a stale boot from the *previous* deployment). Check the deployment's actual status:
```bash
railway service list --json | python3 -c "import sys,json; [print(s['name'], s.get('deploymentId'), s.get('status')) for s in json.load(sys.stdin)]"
```
(`railway service status --all` is deprecated.) To read logs for a *failed* build, pass its deployment id — the bare `--build` flag shows the last **successful** build, which looks fine and isn't yours:
```bash
railway logs <deployment-id> --service commitkit-screentime-server --build --lines 40
```

### Rotating secrets

Full rotation done 2026-10-26 after a Railway env-var exposure. Where each secret lives:
- **Server only**: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `ANTHROPIC_API_KEY` (key in its own `commitkit` Console workspace with a $25/mo spend limit), `JWT_SECRET` (rotating it logs every desktop/mobile user out once; `ckv_` tokens are unaffected), `MERCURY_*`. `ADMIN_EMAILS` (comma-separated, not a secret) is there too: who can open `/admin`.
- **Shared**: `CRON_SECRET` (server + both crons reference it), `GOOGLE_DESKTOP_CLIENT_ID` (public, not a secret).
- **Desktop build inputs, stored on the server service** (the server doesn't use them; `build-desktop.sh` reads them): `GOOGLE_DESKTOP_CLIENT_SECRET` (added 2026-11-02; a desktop OAuth client secret ships inside the app, so Google doesn't treat it as confidential) and `STRIPE_PUBLISHABLE_KEY`. Changing the desktop's Google client means updating both these and every Mac's `commitkit-desktop/.env`.
- **`DATABASE_URL`**: the server's is `${{ck-st-prod.DATABASE_URL}}`; on ck-st-prod every URL and `PGPASSWORD` derives from the literal `POSTGRES_PASSWORD`.

Stage all changes, then deploy once between :10 and :50 so the :05 cron doesn't hit a half-rotated state. Stripe: use **Roll** with a ~1h expiry on the old key/secret, so the overlap covers the deploy.

**Postgres password**: editing `POSTGRES_PASSWORD` does *not* change the real password (the image reads it only on first init — Railway warns about this). Order:
1. `railway connect ck-st-prod`, then `\password` at the psql prompt (keeps the value out of shell history). Use a hex password (`openssl rand -hex 32`); symbols break the URL.
2. Set `POSTGRES_PASSWORD` on ck-st-prod to the same value and deploy.
3. **Push to main to redeploy the server** (`git commit --allow-empty`). Changing the referenced variable did not redeploy it; it kept running the old `DATABASE_URL`, and new connections fail until it restarts. Confirm the deployment id changed and the boot log reaches "Changes applied" (the startup schema pull proves the DB connection).

## Cross-Project Dependencies

```
commitkit-desktop ──depends on──> commitkit-eval   (local Cargo path: ../../commitkit-eval)
commitkit-desktop ──depends on──> commitkit-rules  (local Cargo path: ../../commitkit-rules)
commitkit-desktop ──depends on──> commitkit-data   (local Cargo path: ../../commitkit-data)
commitkit-desktop ──bundles──> commitkit-monitor   (built in build.rs, bundled as Tauri resource)
commitkit-desktop ──reads from──> commitkit-monitor's SQLite DB (~/.commitkit/monitor/activity.db)

commitkit-cli ──depends on──> commitkit-eval   (local Cargo path: ../commitkit-eval)
commitkit-cli ──depends on──> commitkit-rules  (local Cargo path: ../commitkit-rules)
commitkit-cli ──depends on──> commitkit-data   (local Cargo path: ../commitkit-data)
commitkit-cli ──reads/writes──> commitkit-desktop's SQLite DB (~/Library/Application Support/CommitKit/commitkit.db)
commitkit-cli ──talks to──> commitkit-monitor's HTTP API (127.0.0.1:8787)

commitkit-desktop ──syncs with──> commitkit-server (api.commitkit.com)
commitkit-cli ──syncs with──> commitkit-server (via ckv_ API token + combined auth middleware)
```

## Data Ownership: Local vs Server

**Principle: local autonomy, server authority.** Local SQLite owns configuration and real-time detection. Server PostgreSQL owns enforcement and money. Once money is at stake, the server takes over.

| Data | Owner | Why |
|------|-------|-----|
| Lists | Local creates, server stores **and decides removals** (2026-10-29) | Desktop lists are shared across Macs (`device_type desktop`); phone lists are `device_type android`, edited online only. Goals reference lists by UUID (`client_id`). `/api/lists/sync` diffs against the stored row: a dropped item waits 48h in `pending_removals` (client-sent ones are ignored); `GET` returns `effective_apps/domains` |
| Timer sessions | Local | Real-time state; result reported to `/api/timer-completions`, which Goal timer checks count. |
| Activity data (monitor DB) | **Local only** | Too granular/sensitive for server; only compliance verdicts cross the boundary |
| Violations | **Server is ledger** | Server processes Stripe charges; mobile keeps a UI cache, the desktop none (local table dropped in schema v35) |
| Plans, requirements, evaluations | **Server only** | Web-managed, AI-evaluated, no local copy needed. `evaluation_logs` keeps each verdict; since 2026-11-16 also the judge's thinking summary (`analysis`) and the submitted text (`submission_text`, nulled by the hourly cron after 90 days; images only as hashes). A resubmit after a fail shows the judge the previous verdict and text. The grader is one general prompt (`commitkit-server/src/domain/grade-submission.ts`); a rule that misfires is fixed in the rule, not the prompt: the connector's `check_verdicts` / `test_rule` tools show a disputed fail and dry-run a rewording, and the edit goes through `edit_goal` under the usual akrasia lock. The desktop's failure box points there. |
| Text and image submissions | **Server only** | `POST /api/evaluate-submission` grades a `text` or `image_verification` check and records the verdict (rules in `commitkit-server/src/domain/submission-verdict.ts`, 2026-12-09). Accepted only while the day is `active` and before `due_at`, judged at arrival: a missed day stays `active` until settlement, and before this a late submission could undo the miss. A pass latches (a passed check refuses further submissions). The verdict is written under a row lock onto the day as it is after grading, so a breach recorded meanwhile is kept. `idempotency_key` (optional, unique per user on `evaluation_logs`, `drizzle/0051`) makes a retry return the stored verdict. Images must be JPEG/PNG/WebP/GIF (HEIC is refused, not relabelled). **Capture** (`src/domain/capture.ts`): an image check's `config.capture` is `screen` (default; screenshot captured in the Mac app) or `camera` (photo taken in the phone app); the server takes each only from that device (`x-commitkit-client`), so a phone can't photograph an old screenshot. The phone clients are `android` and `ios` (`isPhoneClient`, same file); they are alike for photos and rep sets, and only Android has lists and usage checks. Both apps capture in-app, never from a file or gallery. |
| Check verdicts on a Goal day | **Server only** | One write path since 2026-12-09: `commitkit-server/src/domain/check-verdict.ts`. Graded submissions, Claude reports, usage-report passes and the timer/schedule statuses re-derived after a completion or `/refresh` all lock the day (`SELECT … FOR UPDATE`) and lay a patch of check statuses over the row as it is now (`mergeCheckStatuses`), with one completion rule (every check passed completes an active day; a schedule check keeps it open until the deadline; a late all-pass retracts `missed_at`). Before this each writer wrote back the whole `evaluation_state` it had read earlier, so two that overlapped lost a verdict. A new verdict source goes through `recordCheckStatuses` / `withLockedGoalDay`, never a bare `update` of `evaluation_state`. Facts latch (submissions, usage passes, Claude reports); derived statuses don't. Not yet on it: the cron's settlement writes (`routes/cron.ts`, `record-verdicts.ts`, `finalize.ts`), which still write from the row they read, guarded by `status = 'active'`. Storage is still the day's JSON; a verdicts table is deferred until rep counting needs its own. |
| Activity checks (Goal checks of type `rep_requirement` and `timed_activity`), movements and activity sets | **Phone counts and times, server sums; movements on the server** | **Activities are taught, not listed (2026-12-17).** A check names any activity and asks for a count (`rep_requirement` `{activity, repCount, minRepsPerSet?}`) or an amount of time (`timed_activity` `{activity, minutes, photos?}`, photos absent = on; `commitkit-server/src/domain/activity.ts`). Before a staked day can be scheduled (422 `activity_not_set_up`, `src/domain/taught-guard.ts`; edits to a Goal with scheduled days too; $0 exempt) the user shows the phone 3 reps (which count) or 5 seconds; Claude checks stills of them against the name (`src/domain/grade-activity.ts`), and the joint positions are stored in `movements` (`drizzle/0054`, `src/domain/movements.ts`, `/api/movements`), one per user + kind + name, shared by every Goal naming it. Replacing one waits 48h after its first 10 minutes. Timed sessions arrive in stretches, each an `activity_sets` row with `active_seconds` and, unless `photos` is off, a photo graded on arrival and not kept; a stretch counts only when it passed (`timeCheckProgress`, served as `time_progress`). A graded-good stretch the phone didn't recognise is added to the movement (at most 6). Why and the measurements: `docs/timed-activity-checks.md`. Rep checks from before this have `exercise` (a built-in pullup, pushup or squat) and keep the hand-written counter, described next. 2026-12-09. "24 pullups today": the phone app counts reps with its camera and an on-device pose model (`commitkit-mobile/src/reps.ts`; frames and landmarks never leave it) and reports each set to `POST /api/activity-sets` (phone only, deduped on `device_id` + `started_at`, table `activity_sets`, `drizzle/0052`). A check `{exercise, repCount, minRepsPerSet?}` (`commitkit-server/src/domain/rep-check.ts`) passes when the reps of its exercise in sets that ended inside the day's window (`countsFrom`..`due_at`) reach the count; sets are facts shared across Goals, like timer completions, and the status is derived the same way (`repCheckProgress` in `evaluators.ts`, used by the cron, live propagation and the `rep_progress` each Goal day serves to the apps). More reps or a bigger minimum set is a stricter edit; a different exercise is ambiguous. The built-in exercises live in three places that must match: server `REP_EXERCISES`, phone `EXERCISES`, desktop `REP_EXERCISES`; don't add to them. Known gap, built-ins only: the phone's calibration of what a rep is (bounded to 60% of the default range) isn't stored with the Goal or akrasia-locked. |
| Claude checks (Goal checks of type `claude_check`) | **Server only** | 2026-10-30. The rule is the check's `template`; an agent verifies it and reports through the MCP connector (`POST /mcp`, OAuth, `commitkit-server/docs/mcp-connector.md`) or a script reports by `config.slug` with a `ckv_` token (`/api/claude-verifications/report`, credentials at `~/.commitkit/credentials.json`). The verdict and evidence live on the Goal instance (`claude_reports`); a pass latches. Contract: `commitkit-server/docs/claude-verification-contract.md`. The standalone `claude_verifications` templates and their mirror rows were retired the same day (`drizzle/0046` converted the Goal checks that used them). |
| Projects | **Local creates, server owns the rules** (2026-10-29) | Desktop/CLI keep a local copy (lists attach locally); the server owns `rules` (eval rules + working directories) so edits follow akrasia. `client_id` = local `projects.uuid` = completions' `project_uuid` |
| Stripe charges, payouts | **Server only** | Financial records |

**Key rules:**
- Commitments lock after 10 minutes — no softening rules after that. A stake is any whole-cent amount from $1 up (no ladder). **$1 minimum (2026-12-18)**: creating a Goal, changing its stake and a period's per-miss charge refuse less (`commitkit-server/src/domain/stake.ts`; the editors' `saveBlocker` and the connector's `stake_dollars` say the same). $0 was only there for the welcome screens' practice runs, which were replaced by a real first commitment. A Goal made before this keeps its stake until the stake is edited, so the `$0` branches below (no card needed, activity not taught) now only apply to those.
- **Screen-time stack and standalone Claude verifications retired (2026-10-30).** Gone from the server: the `commitments`, `templates`, `check_ins` and `claude_verifications` tables (`drizzle/0048`), `POST /api/checkin`, `/api/commitments`, `/api/templates`, `/api/violations`, `/api/claude-verification-commitments`, verification template CRUD, and the `screen_time` / `claude_verification` evaluators, finalizers and mirror rows. `GET /api/checkin/status` stays for the desktop (Goals only; `limits`/`timers` always empty). Kept as history: settled `scheduled_commitments` rows of the retired types (`0047` excused any still active) and every `violations` row (the charge ledger; `commitment_id` lost its FK). Vacation `types` is now just `plan`; retired values are accepted and ignored.
- `users.penalty_destination` is akrasia-locked (2026-07-14): switching to `givedirectly` is immediate; switching back to `platform` is scheduled 48h out (`pending_penalty_destination` + `penalty_destination_applies_at`, applied lazily on preferences GET/PUT and by the hourly cron before charging). A DB trigger rejects direct SQL flips unless a due pending switch authorizes them (`drizzle/0029`).
- **Before-distractions Goals (2026-10-12)**: a Goal with `must_complete_before_distractions` warns on every distraction-list app/tab focused while it's pending (from the instance's `gate_opens_at` until its deadline; the server also refuses a breach from before `gate_opens_at`). Go Back is free; **Continue is the breach** — monitor queues it → desktop reports `POST /api/plan-commitments/:id/distraction-breach` → server fails + charges the Goal immediately (same `finalizePlan` path and idempotency key as the cron; the evaluator also fails any active Goal carrying `evaluation_state.distraction_breach`). Passive activity never charges. Completion paths never flip a `failed` Goal back to `completed`. The gate does **not** need the desktop running (2026-10-27): the desktop pushes a 14-day schedule of gate windows that the monitor keeps enforcing from `domain-rules.json`, completion reports return `completed_gate_goal_ids` that the reporter forwards to the monitor to lift the warning, and the desktop launches at login. Root cause of the 2026-10-26 miss: app closed for ~2 days, so the monitor's watchlist was a stale "open right now" snapshot. **Lock-only Goals (2026-10-30)**: `plans.charge_on_miss` (default true, `bool_true_strict`; off requires the gate, `drizzle/0044`) — off, the Goal charges only for a breach ("math unlocks r/baseball": doing neither is free). A missed one waits out settlement (a breach from before the deadline can still be reported), gets no `missed_at`, and settles `excused` with `evaluation_state.free_miss` (desktop labels it "Skipped — no charge"). UI wording is "unlocks / locked until done / unlock early"; code keeps `must_complete_before_distractions`/`distraction_list_ids`. **Gates overlap**: one warning lists every pending Goal that locks the target, and unlocking early breaches each (monitor app watcher, both extensions, and the phone gate). List edits follow akrasia per Goal-day: once a Goal's deadline is inside the akrasia window its apps/domains are locked (`gate_target_locks`, union with current lists — additions apply, removals don't), and Goals further out pick up removals immediately.
- **A staked day needs a card (2026-12-09)**: scheduling refuses (402 `payment_method_required`; the connector's `create_goal` / `schedule_goal` fail with the same words) when the stake is above $0 and the Stripe customer has no default payment method (`commitkit-server/src/domain/payment-guard.ts`). A $0 stake needs none. If Stripe can't be asked it's let through. Before this a day could be scheduled, missed and settle as "No payment method on file" with nothing charged and nothing said. A card removed after scheduling is still settlement's case.
- **Goal-day deletes lock (2026-10-30)**: `DELETE /api/plan-commitments/:id`, `/api/plan-periods/:id` and `/api/plans/:id` 409 while any ACTIVE day they'd remove was scheduled >10 min ago and is due within the akrasia window (`goalDaysDeleteLock`, `src/domain/commitment-guards.ts`). Days further out (or just scheduled) can go. Before this only the desktop calendar checked, and the routes were open. Known gap: deleting a whole Goal still hard-deletes its settled (charged/failed) days — should become a soft delete like screen-time commitments.
- **Start over and the admin page (2026-12-16)**: `POST /api/user/reset` (`src/domain/account-reset.ts`; desktop Settings → Advanced → Start over) returns an account to just-signed-in. The `users` row stays (sign-in, card, penalty destination, API tokens) and everything it made, charge ledger included, moves to a new `reset-<id>@archived.invalid` user, so nothing settled is lost; `evaluation_logs` and `edit_reviews` stay so a used image or an AI "no" can't be re-rolled. 409 while any active day is locked (the delete rule above, plus recorded breaches and any period older than 10 minutes); unlocked active days are deleted. `https://api.commitkit.com/admin` (`src/admin/`) is a testing tool that lists accounts (commitments unnamed) and excuses all of one's active days, locked or not (`evaluation_state.admin_cleared_at`), so a test account can then start over. It exists only where `ADMIN_EMAILS` is set, signs in only those Google accounts, and refuses to clear them. Unset it to turn the page off.
- **Check edits rank per check; unrankable ones can be AI-reviewed (2026-10-30).** `applyPlanEdit` ranks each edited check on its own (`src/domain/check-compare.ts`): added or stricter checks (more/longer timers, fewer projects, lower usage max, wider usage windows, more required Goals…) apply to locked days at once, looser ones wait, and ambiguous ones (any text/image/Claude-check wording, type changes, schedule date ranges, per-project set changes) wait but come back in `edit_report.reviewable`. `POST /api/plans/:id/edit-review` sends those to Claude (`src/domain/edit-review.ts`, Opus, approve = at least as strict with confidence ≥ 80) and applies approvals to the locked, not-yet-due days. Same for a pending project `eval_context` (`reviewable_fields`, `POST /api/projects/:clientId/rules-review`). Verdicts are stored in `edit_reviews` keyed by a hash of old→new, so a "no" can't be re-rolled, and each check/project gets at most 3 new reviews per 48h (`MAX_REVIEWS_PER_WINDOW`) so rewording until one passes is bounded; a clear loosening is never sent. Past-due days awaiting settlement take only cosmetic edits (no checks, stake or other contract changes).
- **One akrasia length**: 48h — server `AKRASIA_MS` (`src/domain/apply-edit.ts`), Rust `commitkit_data::AKRASIA_WINDOW_SECS`, desktop frontend `lib/akrasia.ts`, and the phone's display-only `AKRASIA_S` (`commitkit-mobile/src/screens/Lists.tsx`). Keep them in sync. Every list removal serves it (`pending_removals`), regardless of what uses the list — except in a list's first 10 minutes (`LIST_GRACE_MS`, `src/domain/list-edit.ts`; 2026-10-30), so a list suggested at onboarding can be trimmed at once.
- **Settlement (2026-10-27)**: every past-due commitment settles at `due_at + 24h` (`SETTLEMENT_GRACE_HOURS`, `commitkit-server/src/domain/settlement.ts`). Work done before the deadline that syncs inside that window still counts; going offline can't dodge the charge because it lands at +24h regardless. The first cron run after the deadline that evaluates a row as failed stamps `evaluation_state.missed_at` (row stays `active`); APIs then report it as failed with `charges_at`, and a late pass retracts it. Distraction breaches charge immediately. Replaced the client-liveness deferral (per-user/per-device last-seen + 72h bound), which never settled for an always-online desktop.
- **Goal windows (2026-10-29)**: every plan instance carries absolute timestamps on its `scheduled_commitments` row — `opens_at` (submissions accepted, timer checks count) and `gate_opens_at` (before-distractions gate), both ending at `due_at`; a CHECK makes `opens_at` required for plan rows. The Goal template only holds the rules that produce them (`plans.submission_opens` / `plans.gate_opens`: `{days_before, at: "HH:MM"}`, `{when_scheduled: true}` or `{week_start: true}` — midnight on the Monday of the instance's week, added 2026-10-30; it has no fixed rank, so edits to or from it are structural), resolved in the user's timezone at scheduling (`src/domain/goal-window.ts`; period day-slots always open on their own day). Readers use the stamped columns only — submissions 409 before `opens_at`, cron and live re-eval share `countsFrom`, which counts from `opens_at` **clipped to the same Goal's previous instance's `due_at`** (2026-10-30: completions aren't consumed, so overlapping windows — "that week" scheduled Mon/Wed/Fri, "when scheduled" on a block of days — let one session pass several days; served to the desktop as `counts_from`), the desktop watchlist pushes `gate_opens_at..due_at` to the monitor. Edits follow akrasia and re-stamp: a later submission opening / earlier gate applies now, the reverse waits 48h on locked instances. Replaced `span_days` (2026-10-28) and the desktop's global `pre_distraction_reset_hour` setting; migrations 0040 before deploy, 0041 drop after.
- `violation_tracking_starts_at` = grace period for mid-day rule creation (forward-looking, not retroactive)
- **Desktop Limits are Goals (2026-10-29).** A Limit is a Goal whose checks are all `usage_limit` (`{usageListIds, usageMode, usageMetric, usageMax, usageWindows}`, server `src/domain/usage-limit.ts`). The desktop measures usage from the monitor and reports only the verdict to `POST /api/plan-commitments/:id/usage-report`: over the limit fails + charges the Goal at once (a `usage_breach`; claim + settle shared with the gate breach in `src/domain/breach.ts`), under passes the check once its last window closes, and an unreported check stays pending until settlement (due + 24h) and then fails — not stamped `missed_at` at the deadline, which would drop the Goal from `?status=active`, the list the reporting devices read (fixed 2026-11-02; before that no window-less Limit could pass). Stake, schedule, lock, akrasia, days off and settlement are the Goal machinery. **A usage check belongs to one device type** (2026-10-29): all its lists are desktop or all phone (`plans.ts` 400s a mix), and only that kind of device measures and reports it — the desktop skips checks with any non-local list, `commitkit-mobile` takes checks whose lists are all phone lists (block mode only).
- **Gate on every device (2026-10-29)**: a Goal's `distraction_list_ids` can mix Mac and phone lists; each device warns for its own (a second Mac works off the same server Goals), and a Continue anywhere charges once. The phone's gate is `commitkit-mobile/modules/commitkit-gate` (see its CLAUDE.md).
- **Project rules follow akrasia (2026-10-29)**: `PUT /api/projects/:clientId` runs rule edits through the `project` entry of `commitment-types.ts` (`src/domain/project-rules.ts`): turning a `require_*` on, adding a file pattern or a working directory applies now; turning one off, adding a neutral domain, removing/moving a directory, or changing the eval context waits 48h as `pending_rules` + `rules_apply_at`. A project's first 10 minutes are free. The desktop needs the server for a rule edit, mirrors `pending_rules` locally, and both it and the CLI read rules through `commitkit_data::project_rules::effective_project_rules` (a due loosening applies without a round trip); the 5-minute pull rewrites local rules, so editing the SQLite row directly reverts. Goal timer checks name projects by `project_uuid` (name only as a label/legacy fallback); with `timerCountsPerProject` each listed project needs its own `count` (`timerCheckSatisfied`, `evaluators.ts`).
- **Timers are never individually staked (Phase 2, 2026-06-18).** A timer is only a *timer check inside a Goal* (internally a `plan`, UI-branded "Goal") plus a *session* that reports a completion to `/api/timer-completions`. The server counts passing completions toward a Goal's timer check; the **Goal** owns the only stake. There is no standalone staked-timer commitment anymore: the timer-assignment and timer-template subsystems (server routes, `/api/violations/timer`, desktop commands, local tables) were deleted 2026-10-27, and `timer_templates` is dropped by `drizzle/0037`. Historical `type='timer'` `scheduled_commitments` rows remain as settled history; the evaluator has no `timer` entry, so one could never charge. See memory `project_plan_to_goal_rename`.
- Raw activity data never leaves the device — only `was_compliant` + `actual_usage` vs `limit_value`
- **Local integer IDs stay local.** SQLite `INTEGER PRIMARY KEY` autoincrement values are the efficient intra-local identifier and fine for joins / FKs / in-process references. **They must never leak into anything that outlives the local-ID space** — not into snapshots (`contract_snapshot` / `identity_snapshot`), not into API payloads, not into logs, not into anything sent across devices. When a value crosses that boundary, translate to the row's UUID at the write edge and back to a local integer at the read edge. Leaks produce silent "no distractions configured"–style bugs when local IDs drift (reinstall, list delete+recreate, cross-device). See `docs/list-ids-uuid-migration.md` — the `list_ids` case is now fixed; the doc records the incident and the shape of the migration for reference.

## Runbook: Manually passing a timer that false-failed

When a timer was *legitimately completed* but failed because of a bug or unfair verdict (e.g. the diff-eval false-negative on no-diff app/web work), correct it by flipping **both** databases — the server `timer_completions` row is what the cron counts; the local `timer_sessions` row is only the UI/source-of-truth cache. Flipping just one leaves them inconsistent.

1. **Find the session.** Local:
   ```sh
   sqlite3 "$HOME/Library/Application Support/CommitKit/commitkit.db" \
     "SELECT id, status, evaluation_passed, datetime(started_at,'unixepoch','localtime') AS started, server_completion_id, project_id FROM timer_sessions ORDER BY id DESC LIMIT 6;"
   ```
   Note `server_completion_id` (= server `timer_completions.id`).

2. **Flip the server completion** (what the cron counts). `psql` isn't installed — use the node-pg pattern in *Direct Database Access* above, DB URL from `railway variable list --service ck-st-prod`:
   ```sql
   UPDATE timer_completions SET evaluation_passed = true,
     evaluation_summary = 'Manually passed <date>: <reason>'
   WHERE id = '<server_completion_id>';
   ```

3. **Flip the local session** for consistency:
   ```sql
   UPDATE timer_sessions SET status='completed', evaluation_passed=1,
     evaluation_summary='Manually passed <date>: <reason>' WHERE id = <local_id>;
   ```

4. **Assess the *actual* charge risk — flipping may not be enough.** A timer charges nothing on its own; it feeds the **timer checks of Goals**. The cron evaluator (`commitkit-server/src/domain/evaluators.ts`, `timerCheckSatisfied`) counts passing `timer_completions` with `duration_minutes >= timerDurationMinutes` and `ended_at` between the instance's count start (`opens_at`, clipped to the Goal's previous instance's `due_at` — `countsFrom`) and `due_at`, optionally project-filtered (`timerProjectRequirements[]` by `project_uuid`, else `project_name`; **no filter = any project counts**; with `timerCountsPerProject` each listed project also needs its own `count`). **Completions are shared across checks** — one morning timer counts toward every Goal whose check it matches. So: query the user's `scheduled_commitments` (`type='plan'`, `status='active'`, `due_at` ahead) with `timer_requirement` checks, and confirm the flip pushes the count to `>= timerCount`. If it's still short, the shortfall is **real** (the user simply did fewer timers than required) — flipping won't prevent that charge; only more passing timers before `due_at` will. Don't move `due_at` to dodge a charge: that violates the user's "commitments lock, no softening" rule.

5. **Timezone quirk (do not "fix" it).** Server timer timestamps are stored **+5h from true UTC**, but *consistently* — `timer_completions.ended_at` and `scheduled_commitments.due_at` are both shifted, so the cron's in-frame comparisons are correct. When reading back, remember `::text`/`to_char` renders roughly true-UTC; a `due_at` of `17:00` in the stored frame is the user's local **noon**.

6. **Timing.** The cron is Railway `missed-checkins-cron`, hourly at **:05**. The :05 run *after* a commitment's `due_at` is the one that charges, so there's until then to land additional passing timers.

## Shared Patterns

- **Path alias**: All JS/TS projects use `@/*` mapping to the project root
- **UI**: `commitkit-desktop` uses plain Tailwind CSS 4 with shadcn-style design tokens but no shadcn primitives (hand-rolled buttons/inputs/modals — see `commitkit-desktop/CLAUDE.md`); `commitkit-mobile-legacy` used NativeWind + React Native Reusables
- **Tauri IPC**: Frontend calls `invoke("command", { args })` → Rust `#[tauri::command]` returns `Result<T, String>`
- **Local-first data**: Tauri and Expo apps use SQLite as source of truth, syncing to server opportunistically
- **Cross-device sync**: Desktop lists are shared across all desktop devices for the same user (keyed by `device_type` not `device_id`); Goals live on the server, so every device sees the same ones.
- **Static export**: `commitkit-desktop` uses Next.js `output: 'export'` (no SSR)
- **Auth**: The desktop and the phone app use Google Sign-In (native SDK → server verifies ID token → issues JWT). Server auth via `google-auth-library` + `jsonwebtoken`. Routes that need to serve both the desktop (JWT) and external clients like commitkit-cli (`ckv_` tokens) use `authenticateJwtOrApiToken` from `src/middleware/combined-auth.ts` — the `/api/timer-completions` and `/api/evaluate-session` routes (`/api/claude-verifications/report` is `ckv_`-only via `authenticateApiToken`).

## Data Storage Locations (macOS)

- `~/Library/Application Support/CommitKit/commitkit.db` — commitkit-desktop SQLite
- `~/.commitkit/monitor/activity.db` — commitkit-monitor SQLite (read by commitkit-desktop)
- `~/.commitkit/bin/commitkit-monitor` — installed monitor daemon binary
- `~/Library/LaunchAgents/com.commitkit.monitor.plist` — monitor launchd service
- `~/.commitkit/timer.lock` — cross-process flock; only one CommitKit timer (CLI or desktop) runs at a time on a given machine. Auto-released on process exit. See `commitkit-data/src/lock.rs`.
