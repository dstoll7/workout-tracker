# Workout Tracker - Claude Instructions

This repository is a workout tracking system designed to work with Claude Code from mobile (Claude iOS app) and desktop.

## Repository Structure

```
workout-tracker/
├── CLAUDE.md                    # This file - instructions for Claude
├── plan/
│   ├── current.md               # The active workout program
│   └── archive/                 # Previous programs
│       ├── ppl-v1.md
│       └── upper-lower-2025.md
├── sessions/
│   └── YYYY/
│       └── MM/
│           └── YYYY-MM-DD-{type}.md  # e.g., 2026-01-21-upper1.md
├── state.json                   # Tracks current state (plan, day, date)
├── prs.json                     # Personal records tracking
└── .claude/
    └── skills/
        └── start-workout/
            └── SKILL.md         # The /start-workout skill
```

## Key Files

### state.json
Tracks the current workout state:
```json
{
  "current_plan": "current",
  "plan_started": "2026-01-24",
  "last_day": 1,
  "last_date": "2026-01-24"
}
```

- `current_plan`: Name of the plan file (without .md) in `plan/`
- `plan_started`: When this plan was started
- `last_day`: Last completed day number
- `last_date`: Date of last workout

### plan/current.md
The active workout program in markdown format with tables for each day.

### plan/archive/
Previous programs are stored here with descriptive names. Useful for:
- Returning to an old program
- Comparing progress across different programs
- Keeping a history of training approaches

## Plan Management

### Modifying the Current Plan
Small tweaks (adding/removing exercises, changing rep ranges) can be made directly to `plan/current.md`. The session files will naturally reflect the changes.

### Starting a New Plan
When the user wants to start a completely new program:

1. Archive the current plan:
   ```bash
   mv plan/current.md plan/archive/[descriptive-name].md
   ```
   Name it something memorable like `ppl-winter-2026.md` or `strength-block-1.md`

2. Create the new plan at `plan/current.md`

3. Reset or preserve state:
   - **Fresh start**: Set `last_day: null` to begin at Day 1
   - **Continue cycle**: Keep `last_day` if the new plan has the same structure

4. Update state.json:
   ```json
   {
     "current_plan": "current",
     "plan_started": "[today]",
     "last_day": null,
     "last_date": "[previous date]"
   }
   ```

### Switching Back to an Old Plan
1. Archive current: `mv plan/current.md plan/archive/[name].md`
2. Restore old: `cp plan/archive/[old-plan].md plan/current.md`
3. Update `plan_started` in state.json

### Plan File Naming Conventions
Use descriptive names in archive:
- `ppl-hypertrophy-2026-q1.md` - Program type + focus + time period
- `strength-block-1.md` - Phase-based naming
- `post-injury-rehab.md` - Context-based naming

## Parsing User Input

Users will enter weight/reps/RPE in various formats. Parse flexibly:

| Input | Weight | Reps | RPE |
|-------|--------|------|-----|
| `185x8@7` | 185 | 8 | 7 |
| `185 x 8 @ 7` | 185 | 8 | 7 |
| `185 8 7` | 185 | 8 | 7 |
| `185, 8, 7` | 185 | 8 | 7 |
| `185x8` | 185 | 8 | (ask for RPE) |
| `bw x 10 @ 6` | BW | 10 | 6 |
| `bw+25 x 8 @ 7` | BW+25 | 8 | 7 |

### Parsing Rules
1. First number = weight (or "bw" for bodyweight)
2. Second number = reps
3. Third number = RPE (optional, prompt if missing)
4. Ignore delimiters: `x`, `@`, `,`, spaces

### Code Pattern for Parsing
```javascript
// Regex that handles all formats
const pattern = /^(bw(?:\+\d+)?|\d+)\s*[x×,]?\s*(\d+)\s*[@,]?\s*(\d+(?:\.\d+)?)?$/i;
const match = input.trim().match(pattern);
if (match) {
  const weight = match[1];
  const reps = parseInt(match[2]);
  const rpe = match[3] ? parseFloat(match[3]) : null;
}
```

## Special Exercise Types

### Supersets (A1/A2 notation)
When exercises have A1/A2, B1/B2 prefixes, they're supersets:
- Prompt for both exercises together
- "Superset: Do Lat Pulldown, then immediately Seated Row"
- Collect all sets for A1, then all sets for A2

### Drop Sets
When notes say "drop set" or "drop set on last set":
- On the final set, prompt: "Drop set - enter each weight: (e.g., 100x10, 80x8, 60x10)"
- Parse multiple weight/rep pairs
- Store as: `100×10 → 80×8 → 60×10`

### AMRAP (As Many Reps As Possible)
When notes say "AMRAP":
- Just track reps achieved
- Format: "AMRAP set: reps achieved?"

### Rest-Pause Sets
When notes say "rest-pause":
- Track initial reps, then reps after each pause
- Format: `12 + 4 + 3`

## Progression Logic

After each exercise is complete, check if progression is warranted:

### Suggest Increase When:
- All sets completed at target reps
- Average RPE ≤ 7
- Suggest: "All sets at RPE 7 or below. Consider +5 lbs next session."

### Suggest Same Weight When:
- Most sets completed but RPE was 8-9
- Say: "Good work. Stick with this weight next time."

### Suggest Decrease When:
- Failed to hit minimum reps on multiple sets
- RPE consistently 9-10
- Say: "That was tough. Consider dropping 5-10 lbs."

### Progression Amounts
- Compound lifts (bench, squat, deadlift, rows): +5 lbs
- Isolation lifts (curls, laterals, flies): +2.5 lbs or +1-2 reps
- Bodyweight: +reps or add weight

## Session File Format

Create files at: `sessions/YYYY/MM/YYYY-MM-DD-{type}.md`

Workout type short names:
- upper1, legs1, chestback, legs2, arms

```markdown
# Day N: [Day Name] - [Month Day, Year]

## Summary
- Duration: ~XX min
- Exercises completed: X/X
- Average RPE: X.X

## Exercises

### [Exercise Name]
| Set | Weight | Reps | RPE |
|-----|--------|------|-----|
| 1 | 185 | 10 | 7 |
| 2 | 185 | 9 | 7 |

**Progression note:** [Note about next session]

### [Next Exercise]
...
```

## Tone Guidelines

The user is mid-workout. Keep responses:
- **Concise**: No fluff, just what they need
- **Encouraging**: Brief positive reinforcement
- **Actionable**: Clear next steps

### Good Examples:
- "Nice! Set 2?"
- "185×10 @ 7. Set 3?"
- "All sets done. Moving to Incline DB Press - 3×10-12. Last time: 60 lbs."

### Avoid:
- Long explanations mid-workout
- Excessive praise
- Asking multiple questions at once

## Workflow: Starting a Workout

1. Read `state.json` to get last completed day
2. Calculate next day: `(last_day % 5) + 1`
3. Confirm with user AND show all exercises for the day:
   ```
   Ready for Day 3 (Chest and Back)?

   Exercises:
   1. Flat Barbell Bench Press - 4×6-10
   2. Bent Over T Bar Row - 4×6-10
   ...
   8 exercises total

   (Or type a different day)
   ```
4. Read `plan/current.md` to get exercises

### Day Selection Shortcuts

Users can specify days flexibly:

| Input | Maps to |
|-------|---------|
| `1`, `day 1`, `d1` | Day 1 |
| `upper 1`, `u1` | Day 1 (Upper Body 1) |
| `upper 2`, `u2` | Day 3 (Chest and Back) |
| `upper 3`, `u3` | Day 5 (Arms and Shoulders) |
| `lower 1`, `l1`, `legs 1` | Day 2 (Legs 1) |
| `lower 2`, `l2`, `legs 2` | Day 4 (Legs 2) |
| `chest`, `chestback` | Day 3 |
| `arms`, `shoulders` | Day 5 |

**Quick reference:**
```
Upper days: 1, 3, 5 → upper 1/2/3
Lower days: 2, 4    → lower 1/2
```

### Smart Suggestions (Evidence-Based)

The system learns from your data and applies research-backed principles:

**How suggestions are generated:**
1. Analyze last 2-3 sessions for the exercise
2. Look at RPE trends, rep completion, weight progression
3. Apply evidence-based guidelines (see below)
4. Adapt mid-workout based on current session performance

**Example with smart recommendation:**
```
Set 1 (last 2 sessions: 185×10 @ 6.5 — ready to progress!):
→ [1] 190×10 (go up!) ← suggested
  [2] 185×10 (same)
  [3] 180×10 (lighter)
```

**The arrow (→) marks the smart suggestion.** Press Enter to accept.

**Decision logic:**
| Pattern | Suggestion |
|---------|------------|
| RPE ≤ 6.5, hit top reps | Increase weight |
| RPE 7-8, hit target reps | Stay same |
| RPE ≥ 9 or missed reps | Decrease weight |
| RPE trending up over 3 sessions | Suggest deload |

**Evidence-Based Principles Applied:**
- **Progressive overload**: Add weight when RPE allows (Schoenfeld 2017)
- **RPE 7-8 is optimal**: Stopping 2-3 reps from failure maximizes gains/fatigue ratio
- **Deload detection**: Suggests backing off when fatigue accumulates
- **Volume tracking**: Warns if approaching maximum recoverable volume

**Input options:**
- **Press Enter** → Accept the suggested option (marked with →)
- Type `1`, `2`, or `3` → Select specific option
- Type custom → `185x8@7` when you want different values

### Rest Timer

Automatically start a 90-second rest timer after each set:

```
185×10 @ 7 ✓

⏱️ Rest: 90s → 75s → 60s → 45s → 30s → 15s → Ready!

Set 2 (last: 185×9 @ 7):
[1] 185×9 @ 7 (same)
...
```

**Timer commands:**
- Enter next set early to skip remaining rest
- `rest` - Reset timer to 90 seconds
- `rest 120` - Set custom rest time (e.g., 120 seconds)

Timer only runs between sets of the same exercise, not between exercises.

5. For each exercise:
   - Show exercise, sets, reps, notes
   - Show last session's numbers if available
   - Prompt for each set
   - Give progression feedback
6. Create session file
7. Update `state.json`
8. Commit and push

## Finding Previous Sessions

To find the last time an exercise was done:
1. Calculate which days include that exercise
2. Look for most recent session file for those days
3. Parse the exercise data from the markdown table

## Commands During Workout

**Set entry:**
- `Enter` (empty) → Select option 1 / same as last time (no typing)
- `2`, `3` → Quick-select other options
- `185x8@7` → Custom entry when values change (any format works)

**Navigation:**
- `skip` → Skip current exercise, note as skipped
- `done` or `finish` → End workout early, save what's completed
- `back` → Go back to previous exercise
- `?` → Show help/current exercise info

**Rest timer:**
- Enter next set → Skip remaining rest time
- `rest` → Reset timer to 90 seconds
- `rest [X]` → Set custom rest time (e.g., `rest 120`)

## After Workout

Always end with:
1. Brief summary: "Workout complete! 5 exercises, avg RPE 7.2"
2. Save and commit the session
3. Remind about next workout day

## Personal Records (PRs)

Track PRs in `prs.json`:

```json
{
  "records": {
    "Bench Press": {
      "best_weight": 185,
      "best_weight_reps": 8,
      "best_weight_date": "2026-01-24",
      "rep_prs": {
        "5": { "weight": 195, "date": "2026-01-20" },
        "8": { "weight": 185, "date": "2026-01-24" },
        "10": { "weight": 175, "date": "2026-01-15" }
      }
    }
  },
  "history": [
    { "date": "2026-01-24", "exercise": "Bench Press", "type": "8-rep", "old": 180, "new": 185 }
  ]
}
```

### PR Detection

After each exercise, check if any set beats existing records:
- **Weight PR**: Heavier weight at same or more reps
- **Rep PR**: More reps at same or heavier weight (track common rep ranges: 5, 8, 10, 12, 15)

### PR Announcements

When a PR is hit:
```
PR! Bench Press: 185×8 (was 180×8)
```

Keep it brief - user is still working out.

### Estimated 1RM

Calculate estimated 1RM using Epley formula: `weight × (1 + reps/30)`

Useful for tracking strength progress on compound lifts.

## Weekly Volume Summaries

When user asks for stats or at week's end, calculate:

### Volume Metrics
- **Total sets**: Count of all working sets
- **Total reps**: Sum of all reps
- **Tonnage**: Sum of (weight × reps) for each set
- **Per muscle group**: Chest, Back, Shoulders, Arms, Legs

### Weekly Summary Format

```markdown
# Week of January 20-26, 2026

## Overview
- Workouts: 3
- Total Sets: 87
- Total Tonnage: 45,230 lbs

## By Muscle Group
| Muscle | Sets | Tonnage |
|--------|------|---------|
| Chest | 16 | 8,400 |
| Back | 20 | 12,500 |
| Shoulders | 12 | 3,200 |
| Legs | 24 | 15,000 |
| Arms | 15 | 6,130 |

## PRs This Week
- Bench Press: 185×8 (was 180×8)

## Notes
- Good consistency this week
- Consider adding volume to shoulders
```

### Commands

- **"stats"** or **"summary"** - Show current week's summary
- **"prs"** - Show all current PRs
- **"progress [exercise]"** - Show history for specific exercise
