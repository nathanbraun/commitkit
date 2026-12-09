# Capture-at-Submit Evidence Screenshots — Design

**Date:** 2026-07-15
**Status:** Implemented, pending manual verification (see checklist).
**Scope:** commitkit-desktop only. No server changes.

> **Amended during implementation (2026-07-15):** capture is `screencapture -x -i`
> (interactive region drag), not full-screen. This reverses two entries below —
> region selection is no longer deferred, and "multi-display" is no longer a
> limitation, since `-i` spans displays. Driver was eval fidelity, not framing:
> `compressImage` caps at 1200px wide, so a full-screen shot on a 5K display is
> downscaled to ~23% before the AI sees it; a crop typically sits under the cap
> and survives untouched. Cost accepted: a tight crop excises the incidental
> context (menu bar, window chrome) that would betray a screenshot-of-a-screenshot
> — a property that was never checked for anyway, and that full-screen capture
> didn't actually enforce.

## Summary

Add a screenshot-capture path for `image_verification` evidence so the default flow can't accidentally submit stale evidence. Two entry points, both landing in the same "pending capture" slot:

1. A **"Capture screen" button** in the plan submission view (hides the CommitKit window, captures, restores).
2. A **configurable global keyboard shortcut** that captures whatever is on screen right now — invoked while the evidence app (e.g. Math Academy) is frontmost, no app switching needed.

The captured image feeds the existing submission pipeline (`compressImage` → base64 → `tauri.evaluateSubmission` → server AI eval) unchanged.

## Context

Evidence submissions today go through a file picker in `components/plans/plan-submission-view.tsx`: pick any image → compress → base64 → `tauri.evaluateSubmission()` (lib/tauri.ts:232) → Rust `evaluate_submission` command (src-tauri/src/commands.rs:1083) → `api_client.rs` → server `/api/evaluate-submission`.

The server now hashes photo submissions and rejects any image whose bytes already backed a **passing** evaluation for that user (commitkit-server `30ad2cf`, deployed 2026-07-15, migration `drizzle/0030`). That kills literal re-use. The remaining default-path hole is *stale-but-never-submitted* evidence: yesterday's screenshot of the Math Academy dashboard passes today, because a file picker doesn't know when the image was taken.

Trust model (same as the dedup change): the adversary is the user's future self, who controls the machine. Nothing client-side is tamper-proof, and we don't attempt metadata stamping or signing — the goal is that the *default path* only produces fresh evidence, so cheating requires deliberate, hand-crafted effort (modify the app, craft the API call). That's the same tier as SQL-updating your own violations table.

## Goals

- Capturing the screen at submission time is the primary evidence path; the file picker is demoted to a secondary option (still needed for phone photos of physical states).
- Global shortcut so capture happens while the evidence is frontmost — no switching to CommitKit first.
- Shortcut is user-configurable from Settings, persisted in the desktop SQLite `settings` KV table.
- Captures are single-use and expire after 10 minutes.
- Screen Recording (TCC) permission is preflighted with a real prompt/deep-link — never a silent wallpaper-only capture.
- Confirmation notification on shortcut capture (app may not be visible).

## Non-goals

- **CLI `commit snap`.** A terminal twin hitting the same server endpoint via `ckv_` token is a natural follow-up; out of scope here.
- **Metadata stamping / cryptographic signing.** Spoofable by construction on a user-owned machine; adds complexity for no security. Server `created_at` on the evaluation log is the timestamp of record.
- **Multi-display capture.** v1 captures the main display only. Note it in the UI copy if cheap; otherwise just a known limitation.
- ~~**Removing the file-upload path.** Phone photos of physical evidence (clean desk, etc.) are legitimate. Upload stays, visually secondary.~~
  **Reversed during implementation (2026-07-15):** `image_verification` is now **capture-only** — no upload link, and Cmd+V paste is disabled for it too (leaving paste would keep the stale-evidence hole open while only *looking* closed: a fresh ⌘⇧4 and a PNG dragged out of Finder are indistinguishable once on the clipboard). The physical-evidence rationale turned out to be hypothetical — all 9 existing `image_verification` requirements are screen-based (Inbox Zero, Empty Google Keep, Calendar), so nothing needs a phone photo. Upload + paste remain for non-image photo requirements.

  **Physical evidence, when it comes:** the answer is *not* to restore upload. It's an in-app camera capture in the CommitKit **mobile** app — the phone analogue of this design, where the app takes the picture rather than accepting one from the library. Same property: the default path can only produce fresh evidence. A photo-library picker would reopen exactly the hole this closes.
- Mobile, video, region/window selection (`screencapture -i`) — all deferred.

## Architecture

```
 In-app button                     Global shortcut (evidence app frontmost)
 (submission view)                 tauri-plugin-global-shortcut
      │  hide window, 600ms delay        │  capture immediately
      ▼                                  ▼
            Rust: capture_screen command / capture_and_stash
            `screencapture -x -t jpg <tmpfile>` → bytes → base64
                             │
                             ▼
            PendingCapture { base64, captured_at }        (in-memory,
            tauri State<Mutex<Option<PendingCapture>>>     10-min TTL,
                             │                             single-use)
              emit "evidence-capture-taken" event
              + notification (shortcut path only)
                             │
                             ▼
            Submission view: on mount + on event →
            get_pending_capture → base64 → File →
            EXISTING pipeline: compressImage → fileToBase64 →
            tauri.evaluateSubmission → server AI eval + hash dedup
```

## Detailed design

### 1. Rust: capture command (`src-tauri/src/commands.rs` or a new `capture.rs`)

```rust
struct PendingCapture {
    jpeg_base64: String,
    captured_at: Instant,   // + a unix ts for display
}
// managed state: Mutex<Option<PendingCapture>>
```

- `capture_screen_to_pending()` core:
  - Preflight permission (see §2). Bail with a typed error string if denied.
  - Run `screencapture -x -t jpg <tmpfile>` (tmpfile in `std::env::temp_dir()`, unique name). `-x` = no sound.
  - Read bytes, base64-encode, delete the tmpfile, store `PendingCapture` (replacing any prior one), emit `evidence-capture-taken` to all windows.
- `#[tauri::command] capture_screen_from_app(window)` — in-app button path: `window.hide()` → sleep ~600ms (let the window actually leave the screen and the space settle) → capture → `window.show()` + `set_focus()`. Restore the window in all error paths too.
- `#[tauri::command] get_pending_capture()` → `Option<{ jpeg_base64, captured_at_unix, age_seconds }>`. Returns `None` (and clears state) if older than **10 minutes**.
- `#[tauri::command] consume_pending_capture()` → same payload but **clears the slot**. The frontend calls this when attaching the capture to a submission — single-use pairs with the server-side hash dedup (a consumed capture that passes can never pass again anyway).

Follow the existing command conventions: `Result<T, String>`, registered in `lib.rs`'s handler list.

### 2. Rust: Screen Recording permission

Never rely on the capture output to detect a missing Screen Recording grant.

> **Corrected during implementation (2026-07-15):** this section originally claimed
> `screencapture` "does not error" without the grant and silently captures only the
> wallpaper. That is **not** what happens on macOS 26 (Darwin 25.5) — an ungranted
> process hard-fails: `could not create image from display`, exit 1, no file written
> (verified from a shell). The wallpaper-only behaviour was true on older versions.
> The conclusion is unchanged and the preflight stays — it's what makes the two
> behaviours uniform, and it's what yields the typed error the UI deep-links from.
> But don't carry the "silently succeeds" premise into other work; it's stale.

- Bind the two CoreGraphics calls directly (no crate dependency needed):
  ```rust
  extern "C" {
      fn CGPreflightScreenCaptureAccess() -> bool;
      fn CGRequestScreenCaptureAccess() -> bool;
  }
  ```
  (link `CoreGraphics` — already linked transitively in a Tauri app; add `#[link(name = "CoreGraphics", kind = "framework")]` if needed.)
- Flow: preflight → if false, call request (shows the system prompt once per app signature; subsequent calls are no-ops) → if still false, return error `"screen-recording-permission-denied"`.
- Frontend maps that error to a message with a button that opens
  `x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture`
  (via the existing opener/shell capability, or a tiny `open_screen_recording_settings` command shelling to `open`). Note: after granting, macOS requires an app relaunch for the grant to take effect — say so in the UI copy.

### 3. Frontend: submission view (`components/plans/plan-submission-view.tsx`)

For `image_verification` requirements:

- Primary CTA in the (currently upload-only) evidence area: **"Capture screen"** (Camera icon, existing button style). Calls `capture_screen_from_app`, then `consume_pending_capture`, converts base64 → `File` (`new File([bytes], "capture.jpg", { type: "image/jpeg" })`), and hands it to the existing `handleFileSelect` path so compression/preview/submit are unchanged.
- Secondary, de-emphasized link below: "or upload a photo" → existing file input. Clipboard paste handling stays as-is.
- On mount and on the `evidence-capture-taken` event (via `@tauri-apps/api/event` `listen`), check `get_pending_capture`; if present, auto-attach it the same way and show a freshness badge: "Captured 12s ago". If a fetch returns `None` because of expiry after the user saw a badge, clear the preview with "Capture expired — take a fresh one."
- `method` stays `"photo"`; nothing in the submit payload changes.

Note on compression: `compressImage` caps at 1200px wide / 0.8 JPEG. Screenshots of dashboards survive this fine (the AI reads big XP numbers, not fine print). Don't special-case it in v1.

### 4. Global shortcut

- Add `tauri-plugin-global-shortcut = "2"` to `src-tauri/Cargo.toml`, initialize in `lib.rs`, and add the permissions to `src-tauri/capabilities/default.json` (`global-shortcut:allow-register`, `allow-unregister`, `allow-is-registered`). Registration/handling lives entirely on the Rust side (the plugin's builder `with_handler`), so the JS-side permissions matter only if the frontend registers directly — prefer Rust-side registration so the shortcut works with no window open.
- Settings key: `capture_shortcut` in the `settings` KV table (`db_operations::get_setting` / `set_setting`). Default: `"CmdOrCtrl+Shift+E"`.
- On app startup: read the key (fall back to default) and register. Handler = `capture_screen_to_pending()` **without** any window hiding — the whole point is the user is looking at the evidence app; CommitKit is in the background.
- After a shortcut capture, fire a notification via the already-present `tauri-plugin-notification`: title "Evidence captured", body "Screenshot saved — submit it in CommitKit within 10 minutes." Also emit the `evidence-capture-taken` event so an open submission view picks it up live.
- `#[tauri::command] set_capture_shortcut(accel: String)`: validate by attempting registration of the new accelerator **before** unregistering the old one is not possible with a single handler cleanly — simplest correct order: unregister old → try register new → on failure re-register old and return the error (e.g. accelerator in use by the OS/another app). Persist only on success.

### 5. Settings UI (`components/settings/capture-shortcut-card.tsx`)

New card in `settings-view.tsx`, following the existing card pattern (`pre-distraction-card.tsx` is the closest model — KV-backed single setting).

- A "recorder" input: on focus, listens for the next keydown, converts to a Tauri accelerator string (modifiers: `CmdOrCtrl`/`Alt`/`Shift` + a non-modifier key; reject bare keys without at least one of Cmd/Ctrl/Alt to avoid hijacking typing), displays it mac-style (`⌘⇧E`).
- Save calls `set_capture_shortcut`; surface registration errors inline ("That shortcut couldn't be registered — likely taken by another app").
- Show a small "Screen Recording permission: granted/not granted" status line on the same card (via a `check_screen_capture_access` command wrapping the preflight), with the deep-link button when not granted. This makes the permission discoverable before the first capture attempt fails.

### 6. Freshness + single-use rules

| Rule | Where enforced | Rationale |
|---|---|---|
| Capture expires 10 min after `captured_at` | Rust, on read | A capture is "now-ish" evidence; 10 min covers capture → switch to CommitKit → submit with slack |
| Capture is cleared on consume | Rust | One capture = one submission attempt; re-use of a *passing* image is already server-rejected by hash, this just keeps the client honest too |
| New capture replaces pending capture | Rust | No queue; last capture wins |

All client-side and therefore advisory under the trust model — that's fine (see Context).

## Files touched

- `commitkit-desktop/src-tauri/Cargo.toml` — add `tauri-plugin-global-shortcut`
- `commitkit-desktop/src-tauri/capabilities/default.json` — global-shortcut permissions
- `commitkit-desktop/src-tauri/src/lib.rs` — plugin init, managed state, command registration, startup shortcut registration
- `commitkit-desktop/src-tauri/src/capture.rs` (new) — capture + permission + pending-capture state + shortcut (re)registration
- `commitkit-desktop/lib/tauri.ts` + `lib/types.ts` — wrappers for the new commands
- `commitkit-desktop/components/plans/plan-submission-view.tsx` — capture CTA, event listener, freshness badge, demoted upload
- `commitkit-desktop/components/settings/capture-shortcut-card.tsx` (new) + `settings-view.tsx` — shortcut recorder + permission status

## Verification checklist (manual — `pnpm tauri:dev`)

1. Fresh machine/deny state: capture attempt surfaces the permission error + settings deep-link; after granting **and relaunching**, capture works.
2. In-app button: CommitKit window is absent from the captured image; window restores on success *and* on error.
3. Global shortcut with CommitKit hidden and Math Academy frontmost: notification fires; opening the submission view shows the capture auto-attached with an age badge.
4. Submit the capture → passes AI eval; immediately re-submit the same capture on another check → server 400 "already passed a submission" (dedup interlock).
5. Change the shortcut in Settings to something taken (e.g. `Cmd+Space`... use a genuinely conflicting one) → inline error, old shortcut still works. Change to a free one → old unregistered, new works, persists across app restart.
6. Wait >10 min after a shortcut capture → submission view shows nothing / "expired" state; capture cannot be attached.
7. `pnpm type-check` and `pnpm test` stay green.
