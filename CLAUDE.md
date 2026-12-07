# silkcorp

_Last verified: 2026-12-06._

Documentation-only repo for SILK Corp: a SPACE/TRACK/ASSIST/REACH strategy summary (`README.md`) and a website-build checklist (`notes`). It holds no application code. Owned by the reserve unit (Commander cmd-reserve); the repo does not say otherwise.

**Build, test, run, ship**
- Build, test, run: none. There is no code, no package file, no Dockerfile.
- CI: none. There is no `.gitlab-ci.yml`, so an MR has no pipeline. Say so on the MR and merge on review.
- Deploy: none. No Argo CD application, no namespace, no k8s dir. The repo does not ship anywhere.
- Ship: a Draft MR against `main`, then `hyperharness ship --no-wait` on your own MR.

**Layout**
- `README.md`: the strategy summary. Its ASSIST section holds the checkbox plan.
- `notes`: the website checklist (theme, Pages, nav, copy, photos).
- `LICENSE`: MIT. Do not copy the holder line into other files.
- Traps: `origin` has many old feature branches (`origin/NNN-*`) that are not on `main`. Work from `origin/main` only.

**Decisions:** no ADRs. The repo has no `docs/adr`.

**Fleet rules:** the fleet standards are in `~/.claude/CLAUDE.md`. The ownership statement is in hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Do not copy either here.

**Secrets:** none in this repo. Record secret names only.
