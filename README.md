# FitAura — Fitness & Wellness Dashboard

A responsive React + Vite fitness dashboard based on the supplied FitAura brief.

## Run locally

1. Install Node.js 20 or newer.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL printed by Vite (usually http://localhost:5173).

## Included features

- Responsive dashboard with yoga hero artwork and daily metrics
- Editable profile and dynamically recalculated stride length, distance, estimated walking calories, step progress, hydration, and BMI
- Manual step and water logging
- Countdown and stopwatch workout timers, presets, pause/resume/reset, and workout saving
- Weekly workout planner with add, edit, delete, and completion controls
- Progress charts using saved step and workout records
- Workout streaks, milestone display, and custom goals
- Workout history
- Browser LocalStorage persistence

## Notes

- This is a frontend demo; it has no account authentication, cloud sync, or device integrations.
- Step counts and water intake are entered manually. The app does not read phone/watch sensors.
- Walking calories and workout calories are estimates, not measured values.
- Data is stored in the current browser's LocalStorage. Clearing browser data removes the saved demo data.
- The initial profile is a starter profile and can be edited in Profile.
