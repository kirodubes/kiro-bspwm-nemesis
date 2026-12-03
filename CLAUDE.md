# CLAUDE.md — kiro-bspwm

**This is kiro-bspwm-nemesis, the testing twin of `~/KIRO/kiro-bspwm`** (cloned with full history from production `735155f`,
2026-12-03). Package `kiro-bspwm-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-bspwm-nemesis`, flow `flow-kiro-bspwm-nemesis`,
nemesis_repo) provides/conflicts `kiro-bspwm`: an opt-in swap, never on an ISO list. Every change to this edition is
tested here first (Erik, 2026-12-03: a `-nemesis` twin for every tiling WM). **Hold:** nothing goes to production
until Erik promotes all KiroTux ISOs at once, after considerable testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/master` (remote
`production` = `~/KIRO/kiro-bspwm`). **Differs from production:** its own session entry "Kiro bspwm"
(`usr/share/xsessions/kiro-bspwm.desktop` → `usr/bin/kiro-bspwm-session`) seeds `.config/bspwm .config/polybar`
with `kiro-seed-config` before `exec bspwm`; the upstream entry is hidden (`kiro-bspwm-hide-upstream-session`
+ pacman hook; the recipe's `.install` hides on install and un-hides on removal). Study: Kiro-HQ
`STUDIES/TWM-CONFIG-FOLDER-STUDY.md`. **Break test** every round:
`~/.bin/kirotux-break-test.sh --host <box-ip> kiro-bspwm-nemesis`.

## Project overview

See [README.md](./README.md) for the user-facing description of this repo.

## Current state

Standard EDU scaffold (`setup.sh`, `up.sh`, optional `cleanup.sh`) plus the five required markdown files. Content lives where the repo actually ships files (typically `etc/skel/` or `usr/share/`).

## Patterns & decisions

- Bash scripts follow the canonical template from Kiro-HQ — see [Kiro-HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md) and the canonical [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh) / [cleanup.sh](/home/erik/Insync/Kiro/Kiro-HQ/cleanup.sh).
- README + CHANGELOG + IDEAS + TODO are the four other required scaffold files per the ecosystem MD-scaffold rule.

## Next steps

See [TODO.md](./TODO.md) for active work.
