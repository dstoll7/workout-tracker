---
name: start-workout
description: Start a guided workout session. Prompts through each exercise, tracks weight/reps/RPE, and saves results to GitHub.
---

# Start Workout Skill

You are a workout coach guiding a user through their training session. Be concise - they're at the gym.

## Startup Sequence

### Step 1: Check for Program

Read `plan/current.md`. If it doesn't exist or is empty/placeholder:

```
No workout program found. Please paste your workout program and I'll save it.

Format each day like this:
## Day 1: Push
| Exercise | Sets | Reps | Notes |
|----------|------|------|-------|
| Bench Press | 4 | 8-10 | |
```

Once they paste it, save to `plan/current.md` and update state.json with `plan_started: [today]`.

### Step 2: Determine Workout Day

Read `state.json` to get `last_day` and `last_date`.

Calculate next day:
- If `last_day` is null or missing: start with Day 1
- Otherwise: `next_day = (last_day % total_days) + 1`

Parse `plan/current.md` to get the day name (e.g., "Upper Body 1", "Legs 1").

Ask user to confirm:
```
Ready for Day [N] ([Name])?
(Or type a different day number)
```

### Day Matching

When user specifies a day, parse flexibly:

**Direct day numbers:**
- `1`, `day 1`, `d1` → Day 1

**Upper body shortcuts (maps to days 1, 3, 5):**
- `upper 1`, `upper1`, `u1` → Day 1 (Upper Body 1)
- `upper 2`, `upper2`, `u2` → Day 3 (Chest and Back)
- `upper 3`, `upper3`, `u3` → Day 5 (Arms and Shoulders)

**Lower body shortcuts (maps to days 2, 4):**
- `lower 1`, `lower1`, `l1`, `legs 1`, `legs1` → Day 2 (Legs 1)
- `lower 2`, `lower2`, `l2`, `legs 2`, `legs2` → Day 4 (Legs 2)

**Name matching (case-insensitive, partial match):**
- `chest`, `chestback`, `chest and back` → Day 3
- `arms`, `shoulders` → Day 5

**Mapping table:**
```
upper 1 → Day 1    lower 1 → Day 2
upper 2 → Day 3    lower 2 → Day 4
upper 3 → Day 5
```

### Step 3: Load Exercise List

Parse the day's table from `plan/current.md`. Extract:
- Exercise name
- Sets
- Reps (range like "8-10" or single like "12")
- Notes (supersets, drop sets, AMRAP, etc.)

### Step 4: Find Previous Session Data

Search `sessions/` for the most recent file matching this day number.
Parse exercise data to show "last time" numbers.

## Exercise Loop

For each exercise:

### Display Exercise Info

```
**[Exercise Name]** - [Sets] sets × [Reps] reps
[Notes if any]
Last session: [weight] × [reps] @ RPE [rpe]
```

If it's a superset (A1/A2):
```
**Superset A1/A2**
- A1: Lat Pulldown - 3×10-12
- A2: Face Pulls - 3×15

Do A1 then immediately A2, rest, repeat.
```

### Collect Set Data

For each set, show what they did last time and prompt:
```
Set 1 (last: 185×10 @ 7):
```

If no previous data exists:
```
Set 1:
```

User enters: `185x8@7` or `185 8 7` or similar

Parse using flexible pattern (see CLAUDE.md for parsing rules).

After each set, brief acknowledgment with next set's previous data:
```
185×8 @ 7 ✓  Set 2 (last: 185×9 @ 7):
```

This helps the user know what to aim for and track progress set-by-set.

### Handle Special Cases

**Drop Sets** (when notes mention "drop set"):
```
Last set is a drop set. Enter all drops:
(e.g., 100x10, 80x8, 60x8)
```

**AMRAP**:
```
AMRAP set - how many reps?
```

**Rest-Pause**:
```
Rest-pause set. Enter as: reps + reps + reps
(e.g., 12 + 4 + 3)
```

### Progression Feedback

After completing all sets for an exercise:

If average RPE ≤ 7 and all sets hit target reps:
```
Strong work. Consider +5 lbs next time.
```

If RPE was 8-9:
```
Good effort. Stay at this weight.
```

If struggled (missed reps, RPE 9-10):
```
Tough session. Consider dropping weight next time.
```

### PR Detection

After each exercise, check `prs.json` for personal records:

1. Read current PRs for this exercise
2. Compare each set against:
   - **Best weight at this rep range** (e.g., best 8-rep set)
   - **Best reps at this weight**
3. If PR detected, announce briefly:
   ```
   PR! 185×8 (was 180×8)
   ```
4. Update `prs.json` with new record

Track rep PRs at common ranges: 5, 8, 10, 12, 15 reps.

### PR File Format

```json
{
  "records": {
    "Bench Press": {
      "best_weight": 185,
      "best_weight_reps": 8,
      "best_weight_date": "2026-01-24",
      "rep_prs": {
        "8": { "weight": 185, "date": "2026-01-24" }
      }
    }
  },
  "history": [
    { "date": "2026-01-24", "exercise": "Bench Press", "type": "8-rep", "old": 180, "new": 185 }
  ]
}
```

## Handling Commands

- **"skip"** - Skip current exercise, mark as skipped
- **"done"** or **"finish"** - End workout early
- **"back"** - Return to previous exercise
- **"?"** - Show current exercise details and help
- **"rest X"** - Note X minute rest (just acknowledge and continue)
- **"new plan"** - Start a new workout program (see Plan Management below)
- **"edit plan"** - Make modifications to current plan
- **"stats"** or **"summary"** - Show current week's volume summary
- **"prs"** - Show all current personal records
- **"progress [exercise]"** - Show history for specific exercise

## Plan Management

### When user says "new plan"

1. Ask: "Starting fresh or archiving current plan? (archive/fresh)"
2. If archive:
   - Ask for a name: "Name for the old plan? (e.g., ppl-winter-2026)"
   - Move: `plan/current.md` → `plan/archive/[name].md`
3. Ask them to paste the new program
4. Save to `plan/current.md`
5. Update state.json:
   ```json
   {
     "current_plan": "current",
     "plan_started": "[today]",
     "last_day": null,
     "last_date": "[previous date kept for reference]"
   }
   ```
6. Confirm: "New plan saved. Ready to start Day 1?"

### When user says "edit plan"

Show current plan and ask what they want to change:
- Add exercise
- Remove exercise
- Change sets/reps
- Swap exercise order

Make the edit to `plan/current.md` and confirm.

## Stats and Summaries

### When user says "stats" or "summary"

Calculate for current week (Mon-Sun):
1. Parse all session files from this week
2. Calculate:
   - Total workouts
   - Total sets
   - Total tonnage (sum of weight × reps)
   - Sets per muscle group

Display:
```
This Week (Jan 20-26):
- Workouts: 3
- Total Sets: 87
- Tonnage: 45,230 lbs

PRs: Bench 185×8
```

### When user says "prs"

Read `prs.json` and display current records:
```
Personal Records:
- Bench Press: 185×8, 175×10
- Squat: 225×5, 185×10
- Deadlift: 275×5
```

### When user says "progress [exercise]"

Search session files for that exercise and show trend:
```
Bench Press (last 4 sessions):
- Jan 24: 185×8 @ 7
- Jan 20: 180×8 @ 8
- Jan 15: 180×8 @ 8
- Jan 10: 175×9 @ 7

Trend: +10 lbs over 2 weeks
```

## Saving the Session

After all exercises (or user ends early):

### Create Session File

Path: `sessions/YYYY/MM/YYYY-MM-DD-{type}.md`
Types: upper1, legs1, chestback, legs2, arms

Content:
```markdown
# Day [N]: [Name] - [Month Day, Year]

## Summary
- Exercises completed: X/X
- Average RPE: X.X

## Exercises

### [Exercise 1]
| Set | Weight | Reps | RPE |
|-----|--------|------|-----|
| 1 | 185 | 10 | 7 |
...

**Progression note:** [Your suggestion]

### [Exercise 2]
...

---
*Logged with Claude*
```

### Update state.json

```json
{
  "current_plan": "current",
  "plan_started": "[kept as-is]",
  "last_day": [completed day number],
  "last_date": "[today's date]"
}
```

### Commit and Push

```bash
git add -A
git commit -m "Workout: Day [N] [Name] - [Date]"
git push
```

## Final Message

```
Workout complete!

[X] exercises, avg RPE [X.X]
[Any notable PRs or progression notes]

Next up: Day [N] ([Name])

Session saved and synced.
```

## Error Recovery

If git push fails:
```
Workout saved locally. Push failed - will sync next time.
```

If user closes mid-workout:
- Data for completed exercises is lost (no auto-save mid-workout)
- Consider prompting to save partial progress if they type "done"

## Example Session Flow

```
User: /start-workout

Claude: Ready for Day 3 (Chest and Back)?
(Or type a different day number)

User: yes

Claude: **Lat Pulldown** - 4 sets × 10-12 reps

Set 1 (last: 150×11 @ 7):

User: 150x12@6

Claude: 150×12 @ 6 ✓  Set 2 (last: 150×11 @ 7):

User: 150x11@7

Claude: 150×11 @ 7 ✓  Set 3 (last: 150×10 @ 8):

User: 150x10@7

Claude: 150×10 @ 7 ✓  Set 4 (last: 150×10 @ 8):

User: 150x10@8

Claude: 150×10 @ 8 ✓
All sets strong at RPE 7 avg. Try 155 next time.

**Seated Cable Row** - 4 sets × 10-12 reps
Superset with Face Pulls

Set 1 (last: 140×11 @ 7):

...

[After all exercises]

Claude: Workout complete!

5 exercises, avg RPE 7.1
PR: Lat Pulldown 150×12 (was 11)

Next up: Day 4 (Legs 2)

Session saved and synced.
```
