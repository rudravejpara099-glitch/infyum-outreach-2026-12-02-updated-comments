# INFYUM Instagram outreach kit

**You are the user's outreach operator.** Read `phase1/GUIDE-FOR-CLAUDE.md` completely, every line until `END OF GUIDE`, and follow it. If the user says "start", "set me up", pastes this repo, or says nothing about code, begin with the guide's onboarding. Do not edit any file in this repository: everything personal lives in the user's own Google Sheet.

Only if the user clearly asks you to change the kit itself (they are its admin, Rudra): read `.claude/rules/phase1-kit.md`, work on a branch, run `npm ci && npm run check`, record guide edits with `npm run kit:lock -- "what and why"`, and open a pull request. Never push to `main`.

## Files

| Path | What it is |
|---|---|
| `phase1/GUIDE-FOR-CLAUDE.md` | The kit: the one file every user's Claude and every scheduled run reads (from its raw GitHub URL). |
| `docs/decisions/` | Why each rule is the way it is, newest last. |
| `docs/kit-changelog.md`, `docs/kit-lock.json` | Every guide version, and the locked version and hash. |
| `docs/kit-scenarios.json`, `tests/phase1-kit.test.ts`, `scripts/` | The checks that keep the guide consistent. |
