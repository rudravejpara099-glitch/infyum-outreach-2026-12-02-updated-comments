# 0008: This repository holds only the kit

Date: 2026-12-03 · Status: decided by the owner ("make this repo work properly")

## Context
The repository mixed the Phase 1 kit with the paused Phase 2 web app and its docs. Every user's Claude had to be told to ignore most of it, and the README still described the old warm-up and first message, so what users read did not match what the guide does. A run also told the user the wrong local time window, because nothing said that US daylight saving moves it.

## Decision
- This repository holds only the kit: `phase1/`, its checks, the decisions and the changelog. The Phase 2 app stays, unchanged, in the original `infyum-outreach` repository (frozen).
- The README is short and matches the guide: start prompt, what you can say, when it works (with the India times for US winter and summer), and the rules.
- The guide tells Claude to convert the working window to the user's time for today's date.
- `npm run check` and CI run only the kit checks.
