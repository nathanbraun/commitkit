# Inline Goal Detail Cards on the Dashboard — Design

**Date:** 2026-07-17
**Status:** Implemented 2026-07-17, pending manual verification (see checklist).
**Scope:** commitkit-desktop frontend only. No Rust, no server changes.

> **Amended during implementation (2026-07-17):** read-only is decided by
> **status**, not date — `readOnly = status !== "active"`. The old view let
> future-dated *active* goals be opened and submitted (e.g. scheduling
> tomorrow's plans early), and that capability is preserved; the "other dates
> read-only" line below is superseded for active goals. Also, the running
> `SessionRunner` renders at the **top** of the expanded card (the live thing),
> not below the checks list, and the auto-attach/auto-expand match is guarded
> by `duration_minutes === timerDurationMinutes` so a second expanded goal
> with its own timer check can't claim the same running session.
>
> **Amended again (2026-07-17, post-review):** the evaluation template is not
> a collapsed disclosure inside the form after all — it's its own card at the
> **top** of the detail body (above the checks list), showing a 3-line
> clamped preview by default; click toggles the full text. Applies to the
> selected text/photo check; auto-evaluated types keep their explainer panels.
>
> **Amended a third time (2026-07-17, post-review):** the accordion became a
> **sidebar panel**. Clicking a goal card no longer expands it in place —
> `GoalDetailPanel` (goal-detail.tsx, rendered by dashboard.tsx) shows the
> detail at the **top of the right sidebar**, spanning above the Goals and
> Limits columns, with the goal's name/status and an X to close. One goal
> open at a time (`openGoalId` owned by `Dashboard`, closed on date
> navigation, replacing the expanded-id Set); the clicked card stays in the
> day view as a ring-highlighted summary row, and the panel scrolls into view
> on open. This supersedes the "multiple cards open at once" goal and
> checklist item 5 — the multi-open ambiguities (which card owns a shortcut
> capture, N claude polls) go away with it. `GoalDetail` itself is unchanged.

## Summary

Clicking a goal on the dashboard (e.g. "Early AM Kickstart", "Daily Review & Plan")
currently swaps the entire dashboard for a full-screen three-column view
(`components/plans/plan-submission-view.tsx`). Replace that with **in-place
expansion**: the goal's card in the day view expands to show its checks,
submission forms, and timer controls, single-column, right on the dashboard.
Multiple cards can be open at once; each closes independently. The three-column
view is deleted.

Key enabling fact: the app has no routing — the detail view is a `useState` swap
in `dashboard.tsx` (line ~364), and `PlanSubmissionView` is a pure function of a
`PlanCommitment` + callbacks with zero route coupling. All its data loads and
mutations work unchanged inside a card.

## Context

- Dashboard composition: `dashboard.tsx` → left column `DayView` + `CalendarView`,
  right sidebar (`PlansList`, limits, days off, status).
- Today's goals are listed in `day-view.tsx` (`TodayView`, "Goals" section
  ~line 580) as `ScheduledPlanCard`s (~line 720): accent bar, name, status badge,
  metadata line (`x/y timers`, `x/y checks`, stake), Refresh + "+2m" buttons.
- Card click → `onSubmitPlan(planCommitment)` → dashboard sets
  `submittingPlanCommitment` → whole dashboard replaced by `PlanSubmissionView`.
- The three columns today:
  1. **Left** — the day's other goals as switch buttons, plus embedded
     `SessionRunner` when a timer is running.
  2. **Middle** — checks ("requirements") list + the selected check's
     submission form, branched by type.
  3. **Right** — "Submit Evidence" header, close button, and the selected
     check's evaluation-template / "what to include" details.

## Goals

- The day's goal info is readable on the dashboard without leaving it — status
  of every check, timer block progress, evaluation results.
- All actions work inline: start a timer block, submit text/photo evidence,
  refresh a Claude verification, re-evaluate, extend deadline.
- Multiple goals expandable simultaneously; independent close.
- Completed/failed goals (the "Earlier" section) expandable **read-only** to see
  check results and evaluation summaries — today they're not clickable at all.
- Delete `plan-submission-view.tsx` when done — one rendering path, not two.
  (Memory note `project_timer_requirement_semantics` lists it as one of three
  timer-requirement sync sites; the new component replaces it in that trio.)

## Non-goals

- No changes to evaluation logic, timer mechanics, `SessionRunner`, or any
  server/Rust code.
- No persistence of expanded state across app restarts (plain component state).
- Not fixing the `schedule_plans` local-persistence gap (memory
  `project_unsynced_check_charge_risks`) — though this change *helps*: the
  schedule check will now re-evaluate whenever its card is expanded on the
  dashboard, not only inside a dedicated view.
- Mobile/CLI untouched.

## Design

### Layout: three columns → one card body

The left column (goal switcher) is **deleted** — the dashboard's goal list *is*
the switcher now. The right column collapses into a disclosure inside the form.
Everything else becomes the expanded card body:

```
┌─ ▸ Early AM Kickstart      Due 6:00 AM ─┐   collapsed (unchanged look +
│   1/3 timers · $10 stake     [⟳] [+2m]  │   chevron; whole header toggles)
└──────────────────────────────────────────┘

┌─ ▾ Daily Review & Plan     Due 9:00 PM ─┐
│   2/4 checks · $25 stake     [⟳] [+2m]  │
├──────────────────────────────────────────┤
│  ✓ Inbox Zero            photo           │   checks list: status icon,
│  ✓ Schedule plans        auto  2 missing │   name, type, compact status
│  ● Daily review          text   ← open   │
│  ○ Claude: GTD audit     auto      [⟳]  │
│  ┌────────────────────────────────────┐  │
│  │ ▸ What to include                  │  │   selected check's form
│  │ [Text ▾]  ┌──────────────────┐     │  │   (old middle column);
│  │           │ textarea         │     │  │   "what to include" is the
│  │           └──────────────────┘     │  │   old right column, now a
│  │                        [Submit]    │  │   collapsed disclosure
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

- **Expansion state:** `expandedGoalIds: Set<string>` (plan_commitment ids) in
  `TodayView`, mirroring the `lists-manager.tsx` pattern (~lines 90–146):
  chevron with `rotate-90` transition, `{expanded && <div className="border-t …">}`
  body. Header click toggles; Refresh/+2m buttons keep `stopPropagation`.
- **One form open at a time per card** (`selectedReqId` local to the card, as
  today). Auto-select the first incomplete check on expand, same as the current
  view's initial selection.
- **New component:** `components/plans/goal-detail.tsx` — the single-column body,
  extracted from `PlanSubmissionView`'s middle+right columns. Props:
  `{ planCommitment, readOnly, onCompleted, onDataChanged }`. Rendered by
  `ScheduledPlanCard` when expanded.

### Per-check-type rendering (all extracted, not rewritten)

| Check type | Row (always visible) | Expanded form |
|---|---|---|
| `timer_requirement` | `2/3 blocks` + status icon | "Start Timer / Start Next Block" button; when running, `<SessionRunner embedded>` mounts **inside this card's body** |
| `text` / `image_verification` | status icon + last verdict | method selector, textarea / capture button + thumbnail, Submit; evaluation summary shown inline after eval |
| `schedule_plans` | `N goals missing plans` summary | per-goal missing-dates breakdown (read-only, as today) |
| `claude_verification_requirement` | verdict + [⟳] | purple verdict panel; 30s polling **only while the card is expanded** |

- **"What to include" / evaluation template** (old right column): a collapsed
  `▸ What to include` disclosure at the top of the text/photo form. Default
  collapsed — it's reference material, not status.
- **Evaluation results** stay visible in the card after submit (pass/fail +
  summary) — that's the "info via the dashboard" the user wants.

### Timer specifics

- Only one timer runs machine-wide (flock), so at most one `SessionRunner` ever
  mounts. It lives inside the owning goal's expanded card.
- On dashboard mount, the existing `getActiveTimer()` check moves up from
  `PlanSubmissionView` (~line 285): if a timer is running for a goal's
  requirement, **auto-expand that card** and mount the runner, so an in-flight
  block is never invisible.
- Timer completion → existing `refreshTimerRequirements` path re-derives
  progress via `countTimerRequirementProgress` (`lib/timer-progress.ts`,
  unchanged — it remains the shared helper with the day-card metadata line).

### Read-only expansion (Earlier / other dates)

- Completed, failed, and excused cards in "Earlier" get the same chevron;
  `readOnly` hides Submit/Start buttons and shows final verdicts + evaluation
  summaries. This is new capability (they're currently inert).
- `OtherDateView` (future dates): same read-only treatment — checks preview,
  no actions.

### Interactions & cleanup

- **Cmd/Ctrl+Enter submit** is currently a document-level listener
  (plan-submission-view ~line 564). With multiple forms possibly mounted, move
  it to `onKeyDown` on the textarea itself.
- **Auto-completion effect** (all checks pass → toast + `onCompleted`): keep;
  `onCompleted` triggers the dashboard's existing data reload and collapses the
  card (it re-renders in "Earlier", expandable read-only).
- **Capture flow** (`evidence-capture-taken` event, pending-capture pickup from
  the 2026-07-15 capture spec): the listener moves into the photo form; gate
  auto-attach on that form being the open one so a shortcut capture can't land
  on the wrong check. On-mount pickup now happens when the card/form is
  expanded rather than on view open — same 10-min TTL applies.
- **Lazy loads** (`getPlans` for schedule checks, `getTimerSessions`,
  `listClaudeVerificationCommitments`) run on card expand, gated exactly as the
  current view gates them on mount. Claude polling stops on collapse/unmount.
- Delete from `dashboard.tsx`: `submittingPlanCommitment` state, the
  early-return swap (~lines 364–383), `onSubmitPlan` threading, and the
  `onSwitchPlan` concept (obsolete). Delete `plan-submission-view.tsx`.

## Is anything too much for the dashboard?

Assessment: **no cuts needed.** "Daily Review & Plan" is the heaviest goal and
its bulk was always one-form-at-a-time; the truly bulky pieces are handled by
disclosure:

- Evaluation template ("what to include") — default collapsed.
- Schedule-check missing-dates breakdown — summary line, expand for detail.
- The old left column is pure redundancy inline and is simply deleted.

If a card still feels tall in practice, the first knob to turn is collapsing
*passed* checks' rows to a single "✓ 3 passed" line — noted as a follow-up, not
in v1.

## Files touched

- `components/plans/goal-detail.tsx` (new) — single-column detail body
  extracted from `plan-submission-view.tsx` (forms, per-type panels, submit /
  capture / claude-poll / timer-start logic)
- `components/dashboard/day-view.tsx` — expandable `ScheduledPlanCard`
  (chevron, `expandedGoalIds`, renders `GoalDetail`), read-only expansion for
  Earlier/other-date cards, active-timer auto-expand
- `components/dashboard/dashboard.tsx` — remove `submittingPlanCommitment`
  swap + prop threading; pass a data-reload callback down
- `components/plans/plan-submission-view.tsx` — **deleted**
- `components/timer/session-runner.tsx` — unchanged (already has `embedded`)

## Verification checklist (manual — `pnpm tauri:dev`)

1. Timer goal (Early AM Kickstart): expand on dashboard → block progress
   correct; Start Timer mounts SessionRunner inside the card; finish a block →
   progress updates, day-card metadata line agrees.
2. Kill and relaunch the app mid-timer → dashboard auto-expands the owning
   card with the running session visible.
3. Plan goal (Daily Review & Plan): expand → all four check types render;
   submit text evidence inline → AI verdict + summary appear in the card;
   Cmd+Enter submits only the focused form.
4. Photo check: in-app capture and global-shortcut capture both attach to the
   open photo form; a shortcut capture with a *different* check's form open
   does not attach to it.
5. Two goals expanded at once: forms, submits, and refreshes don't cross-talk;
   collapsing one leaves the other open.
6. All checks pass → toast, card collapses and reappears under "Earlier";
   expanding there shows read-only verdicts. Failed/excused cards also expand
   read-only.
7. Refresh (⟳) and +2m buttons on the header still work without toggling
   expansion.
8. `pnpm type-check` and `pnpm test` stay green; grep confirms no remaining
   imports of `plan-submission-view`.
