# Replano

**A study planner that adapts to you.** Replano builds your weekly study plan, finds your best way to study with a quick quiz, and replans itself when you fall behind.

Built for Cosmo Hacks.

## Features

- **Automatic weekly plan** from subjects, exams, assignments, difficulty and free hours per day
- **Automatic replanning**: skip a session and the hours move to the next days
- **Study style quiz**: six questions suggest techniques (visual, practice, reading and writing, conversation and audio) and your ideal focus time; you can change it or retake it anytime
- **Class schedule**: add weekly classes with no exam or assignment attached
- **Today view** with only what to do now
- **Focus timer** (Pomodoro style) that logs real study time
- **Spaced review** after 1, 3 and 7 days
- **Progress panel**: streak, hours per day and subject, deadlines at risk

## How it works

The plan is derived from the current state. Each day is split into 30-minute blocks, and each block goes to the task with the highest urgency score:

```
score = remaining_hours / max(days_left, 1) * (1 + 0.15 * difficulty)
```

Skipping a session leaves the remaining hours unchanged, so the next plan includes them again.

## Run it

Open `index.html` in any browser. There is no build step, no server and no account. Data is saved in the browser with `localStorage`.

## Built with

HTML5, CSS3, vanilla JavaScript, localStorage, Google Fonts.
