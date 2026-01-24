# Workout Tracker

A workout tracking system powered by Claude Code. Log workouts from your phone at the gym, track PRs, and sync to Bear Notes for easy viewing.

## How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    AT THE GYM                           │
│  Claude iOS App → /start-workout → GitHub               │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                  ON YOUR MAC                            │
│  Launchd (every 12h) → Pull GitHub → Sync to Bear       │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                   VIEW ANYWHERE                         │
│  Bear Notes (Mac/iPhone/iPad) ← iCloud Sync             │
└─────────────────────────────────────────────────────────┘
```

## Quick Start

1. Open Claude app (iOS or web)
2. Type `/start-workout`
3. Claude guides you through each exercise
4. Enter sets as: `185x8@7` (weight × reps @ RPE)
5. Session auto-saves to GitHub when done

## Commands During Workout

| Command | Action |
|---------|--------|
| `185x8@7` | Log a set (weight × reps @ RPE) |
| `skip` | Skip current exercise |
| `done` | End workout early |
| `back` | Return to previous exercise |
| `?` | Show help |

## Stats Commands

| Command | Action |
|---------|--------|
| `stats` | Current week's volume summary |
| `prs` | View all personal records |
| `progress [exercise]` | History for specific exercise |

## Repository Structure

```
workout-tracker/
├── plan/
│   ├── current.md          # Active workout program
│   └── archive/            # Previous programs
├── sessions/
│   └── YYYY/MM/            # Logged workouts by date
├── state.json              # Tracks current day in program
├── prs.json                # Personal records
├── CLAUDE.md               # Instructions for Claude
└── .claude/skills/         # The /start-workout skill
```

## Current Program

**5-Day Split:**
1. Upper Body 1
2. Legs 1
3. Chest and Back
4. Legs 2
5. Arms and Shoulders

## Features

- **Guided workouts** - Claude prompts each exercise and set
- **Flexible input** - `185x8@7`, `185 8 7`, `185, 8, 7` all work
- **PR tracking** - Automatic detection and logging of personal records
- **Progression suggestions** - Based on RPE and rep performance
- **Supersets** - Handles A1/A2 notation
- **Special sets** - Drop sets, AMRAP, rest-pause
- **Bear sync** - Auto-syncs to Bear Notes for easy viewing

## Bear Notes Organization

Sessions sync to Bear with tags:
- `workout/sessions/2026-01` - Monthly session tags
- `workout/program` - Current program

## Setup (Mac)

The sync script runs automatically via launchd:
- **Script:** `~/scripts/workout-sync.sh`
- **Schedule:** Every 12 hours + on laptop wake
- **Config:** `~/Library/LaunchAgents/com.workout.sync.plist`

To manually sync:
```bash
~/scripts/workout-sync.sh
```

## Managing Your Program

**Edit current plan:**
- Say "edit plan" during a workout, or
- Edit `plan/current.md` directly

**Start a new program:**
- Say "new plan" during a workout
- Old plan archives to `plan/archive/`

## Data Format

Session files use markdown tables:
```markdown
### Bench Press
| Set | Weight | Reps | RPE |
|-----|--------|------|-----|
| 1   | 185    | 10   | 7   |
| 2   | 185    | 9    | 7   |
| 3   | 185    | 8    | 8   |
```

## Requirements

- Claude Code access (via Claude iOS app or claude.ai/code)
- GitHub account (repo is private)
- Bear Notes (optional, for syncing)
- Mac (for Bear sync script)
