# Activity checks: for a time, or a count (custom calibrated poses)

Status: built 2026-12-17 (server, phone, desktop editor), not deployed and not
yet tried on a real phone. How it works now is in the two `CLAUDE.md` files
(root: data ownership; `commitkit-mobile`: Activities). This note keeps the
reasons and the measurements.

Two kinds, asked when the Goal is made (Nathan, 2026-12-17):
- **For a time** (piano, golf, teeth): record about 5 seconds. Most of this note.
- **A count** (usually an exercise): do 3 reps. See "Counting".

"Practice piano 30 min", "practice golf 20 min", "brush teeth 2 min": anything
a body does for an amount of time. The user records a short example once; after
that the phone's camera counts the time they spend doing it, and one photo at a
random moment is graded as proof.

## Decided with Nathan

- Pose for the minutes plus a random photo for proof. Pose is built first.
- Calibrated by the user from a recording, not a fixed list of activities.
- Pauses are normal: in 30 minutes of piano the hands leave the keys sometimes.
- Must work from about 2 minutes (teeth) to 30 or more (piano), and for
  intermittent activities (a golf swing every 30-60 s).
- The range should be flexible, learned from the recording where possible, and
  extendable by adding clips (like adding another edge of a fingerprint).

## Design (revised with Nathan 2026-12-16, after a Neon pass)

Numbers here are starting guesses, to be set from the traces.

**What the user sees.** A timed session: a 30-minute timer that they practise
and pause through as normal. No "time in position" figure and no score. If they
are idle long enough that the timer is about to stop, a warning; if it stops,
it says so and starts again when they are back. It never fails the session.

**The clip.** About 5 seconds of any movement or held position; nothing in the
code knows an activity by name (Nathan, 2026-12-16: not piecemeal). From it: where
every visible joint sits relative to the shoulders, in shoulder widths, and how
much the body moves. Time counts when the joints are close to the clip on
average, no single one is far off, and, if the clip moves, the body moves at
least 35% as much. A clip that holds still asks for no movement. Pose answers
"doing this?" loosely; a photo answers "is it really piano?".

**Getting better with use** (proposed by Nathan 2026-12-16). When someone is in
view but hasn't matched for 5 seconds, those 5 seconds and a photo go to the
server; if Claude says they're plainly doing it, they become another example at
once. At most 6, and 2 tries a session. An unsure photo fails here, where
elsewhere it passes. A still moment of a moving activity is never learned: it
would make standing between golf swings count. That costs some coverage (golf
ended at 92% of its second half instead of 98%, jump rope stayed at 66%).

A Goal can have several clips (full swings, chipping), and matching any one of
them counts; they are compared separately, never averaged. Each extra clip
loosens the rule, so adding one later is locked like any other loosening.

**The clock.** The timer runs on an idle allowance the user never sees. Time in
position adds to it, idle time uses it up, and at zero the timer stops. With a
60% bar, each second in position earns 2/3 s of idle, up to a cap (about 2 min
in a long session, much less for a 2-minute one). So:
- Normal pauses cost nothing, and there is no pause length to learn.
- Time can't be banked: after 18 minutes straight, walking off stops the timer
  about 2 minutes later.
- 3 s of playing every 22 s runs the timer for about 5 s in each 22.
- Leaving the frame is idle like any other (spitting, fetching a ball).
Golf may need a lower bar than piano, and the clip can't set it, since it has no
pauses. The full-session traces decide whether one bar fits. If not: ask for the
pace at setup ("steady" or "stop and go"), locked with the Goal.

**The photos.** Taken at random moments while the timer runs. On by default, with
an opt-out per Goal that also turns off learning (Nathan, 2026-12-17). A
session is cut into stretches (a third of the Goal, 2 to 10 minutes), each with
its own photo, so one bad photo doesn't lose 30 honest minutes. Pose alone will
probably pass someone on the piano bench with a phone.

## Counting

The user gets into the starting position and does 3. From those: each joint's
place at rest and how it moves to the far end, all relative to the shoulders.
Going most of the way out (70%) and back (30%) is a rep. The result is an
`Exercise` for the existing counter in `reps.ts`, so it can replace the
hand-written pullup, pushup and squat. Knowing there were 3 makes it check
itself: if it doesn't find exactly 3, it asks again. The 3 count toward the
first day.

Results, 2026-12-17 (public videos through the iPhone model, except Nathan's
pullups, Android). Learned from each 3 reps in a row, then counted the whole video:

| Video | True | Learned | Hand-written |
|---|---|---|---|
| Pushups | 21 | 21 every time | 10 |
| Barbell squats, side | 10 | 10 every time | 10 |
| Overhead press | 8 | 8 every time | |
| Romanian deadlift | 10 | 10 every time | |
| Lateral raise | 9 | 9 every time | |
| Kettlebell swing | 16 | 16 every time | |
| Jumping jacks (animation) | 97 | 97 every time | |
| Pullups (Nathan; true count is the hand-written counter's) | 6 | 6 every time | 6 |
| Barbell squats 2, bar hides the body | 8 | 7 | 7 |
| Bodyweight squats, captions over the body | 54 | 49-52 | 33 |
| Dips (two videos) | 10 | 5-6, often refused | |

- Squats learned from one lifter counted the other one's 10 as 10.
- Reps shrunk to half size: 0, except 1 in two barbell examples and, from two
  of the bodyweight squat examples, 1 and 17.
- Idle, teeth, piano bench, jogging, boxing, golf, jump rope: 0, except 2 for
  lateral raise on jump rope and a stray 1 twice. Arms alone can pass: lateral
  raise counts jumping jacks.
- Not usable: shoulders out of view (bench filmed from the feet, close-up
  presses), something in front of the body (deadlift plates). Setup must refuse these.
- Not tested: alternating sides (lunges), situps, burpees.
- The limits were adjusted on these same videos.

**The 3 reps are the rule**, so shallow ones make an easy Goal, and unlike the
hand-written exercises nothing knows how deep a pushup should be. So Claude
checks a still of the start and of the far end against the activity's name, at
setup. The example is stored on the server and locked.

**Noticing the 3 are done** (`createRepSetup`). It tries the recording every
0.7 s and stops at the first moment it finds exactly 3, so nobody has to reach
the phone. If getting into position spoils the whole recording, it tries only the
latest part. Started at five different moments, every usable exercise recording
in the table set itself up, the pullups included (they begin with the jump to
the bar). Standing idle was refused every time.

## Results, 2026-12-16

Sixteen recordings through the iPhone model: public videos (boxing x2, jumping
jacks, jogging, jump rope, kettlebell swings, squats, forward fold, tree pose,
wall sit, piano x2, golf) and Nathan's teeth, standing and piano-bench takes. One
5-second clip, scored on the rest of the same recording and on all the others.

Percent of time matched (median of 6 clips; `self` is worst/median; `frozen` is one
frame of it held still; `held` clips ask for no movement):

```
clip      move null self(min/med) frozen | boxing boxing  jacks    jog jumpro kettle squats   fold   tree wallsi piano1 piano2   golf  teeth idleSt idleBe
boxing    0.24 0/6   82/ 98      5   |     --     78      1     95     51      0     29      0     22      0      0      0      2      0      0      0
boxing2   0.00 0/6   98/ 98   held   |     88     --      1     56      3      0      2      0     19      0      0      0      0      0      0      0
jacks     1.21 0/6    4/ 96      0   |      0      0     --      0      0      0      0      0      0      0      0      0      0      0      0      0
jog       0.43 0/6  100/100      0   |     60      4      0     --     71      2     93      0     21      7      0      0      3      0      0      0
jumprope  0.17 0/6   27/ 70      1   |     26      3      0    100     --      0     93      0     11      4      0      0      1      0      0      0
kettle    0.71 0/6   91/ 94      0   |      9      0      0      0      5     --      5      0      8      0      0      0      4      0      0      0
squats    0.41 0/6   93/ 95      0   |     41      3      0    100     71      2     --      0     12     24      0      0      3      0      0      0
fold      0.00 4/6   26/ 26   held   |      0      0      0      0      0      0      0     --      0      0      0      0      0      0      0      0
tree      0.00 0/6   21/ 66      0   |      0      0      0      0      0      0      0      0     --      0      0      0      0      0      0      0
wallsit   0.00 0/6  100/100   held   |     29      2      0    100     68      0     93      0     21     --      0      0      8      0      1      0
piano1    0.00 1/6   98/ 98   held   |      0      0      0      0      0      0      0      0      0      0     --      0      0      0      0      0
piano2    0.00 0/6   20/ 79   held   |      0      0      0      0      0      0      0      0      0      0      0     --      0      0      0      0
golf      0.28 0/6   17/ 23      0   |      0      0      0      0      0      3      0      0      0      0      0      0     --      0      0      0
teeth     0.00 0/6  100/100   held   |      0      0      0     30      0      0     10      0      0      3      0      0      0     --      6      0
idleStand 0.00 0/6   94/ 94   held   |      0      3      4    100     69      2     91      0      5    100      0      0     11      0     --      0
idleBench 0.00 0/6   11/ 68   held   |      0      0      0      0      0      0      0      0      0      0     18      0      0      0      0     --
tol 0.5 move 0.35: self median-of-clips 98,98,96,100,70,94,95,26,66,100,98,79,23,100 | cross>25%: 20/210 | frozen 5,0,0,1,0,0,0,0
```

- Learning (first half of a recording, scored on the second, every missed
  stretch taken as graded good): golf 27% -> 98% after 4 added clips, jump rope
  66% -> 100% after 2, jumping jacks' worst clip 0% -> 100% after 1. Tree pose and
  piano 2 gained nothing: what they missed never came up in the first half.
- Similar upright exercises pass for each other (squats, jogging, wall sit).
- The iPhone model loses a body folded over on the floor, so a forward fold
  can't be timed. Setup has to check the body is seen and say so.
- Average distance alone let hands down pass as brushing; hence the limit on
  the worst joint. Torso length is no good as the unit: hips at the edge of the
  picture come and go.
- One phone's example on the other (2026-12-17, Nathan's five takes read by both
  models): brushing taught on either scores the same on both (92-100%).
- The other side (2026-12-17, from Neon's review): mirrored recordings scored 0
  on 7 of 9 exercises and on brushing, which is also what tapping Flip after
  setup did. Every example now matches its mirror image too, with the same
  scores both ways. The cross-activity table above is from before that.
- Not tested: another day or phone position (beyond one second take of the
  teeth), exercises other than pullups on Android's model, a real iPhone camera.

## Settled while building

- **Where the example lives.** One per user, kind and name (`movements` on the
  server), not one per Goal: every Goal that says "pushups" uses the same one.
  Replacing it waits 48 hours, except in its first 10 minutes.
- **When it's taught.** Before a day with a stake can be scheduled (Nathan,
  2026-12-17): some activities can't be taught (a folded body, probably
  alternating lunges), and that day could only be missed. Scheduling, and edits
  to a Goal with days scheduled, are refused until then (`taught-guard.ts`). The
  phone's Activities screen teaches one from a Goal or by name. $0 stakes are exempt.
- **Counted Goals** have only the setup stills, no photos while counting.
- **Older Goals** on the built-in pullup, pushup and squat keep the hand-written
  counter.

## Open

1. Counted Goals have no photo after setup, so easier versions of a movement
   (knee pushups, an empty bar) can pass. One photo per set would cover it.
2. A new room or angle can fail an honest session, and replacing the example
   waits 48 hours. Timed activities can learn their way out; counted ones can't.

## Known problems

- **Photo prompts are untested.** The wording in `grade-activity.ts` has never
  been run against the model.
- **Framing.** Shoulders and the moving joints must be seen.
- **Long sessions.** Screen on and camera running for 30 minutes. The timer
  analyses 10 frames a second to stay cool; heat and battery aren't measured.
- **One idle bar (60%) for everything.** Golf may need a lower one. Only whole
  honest sessions can say.
