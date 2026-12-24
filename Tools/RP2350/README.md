# RP2350 branch and release maintenance

Notes for whoever keeps `ArduPilot-4.8-rp2350` and its releases. What the
branch contains, for users, is the top-level README's "What Is Included"
list; how the port works is in
`libraries/AP_HAL_ChibiOS/rp2350/DEVELOPMENT.md`. HISTORY.md is the dated
record of the setup and each release, with the work still open.

## How the branch is built

The branch is linear, on top of ArduPilot master:

1. the commits of ArduPilot/ardupilot#32995, the RP2350 port, exactly as
   that PR's head has them;
2. the follow-up PRs in the README's order, each as its PR head has it,
   except where the README notes the branch carries an earlier version;
3. local commits with no PR yet, each of which says in the README where
   it is headed;
4. this repository's own commits: the top-level README and this
   directory, which never go upstream.

`modules/ChibiOS` points at ArduPilot/ChibiOS master, which has the RP2350
port since #113 merged on 2026-12-23, with ArduPilot/ChibiOS#115 (the
microSD write #34477 needs) on top. Once #115 merges the pin can be
master's own.
That commit is on no ArduPilot/ChibiOS branch. A fresh clone still fetches
it by SHA from ArduPilot/ChibiOS, because GitHub serves objects across a
fork network, but only while some branch or tag in that network keeps it;
if none does, every clone of a release breaks at the submodule step.

The `rp2350-releases` branch of fossuav/ChibiOS keeps it. Before a release,
push the pinned commit there; `build_release.sh` refuses to build until the
pin is that branch's head or a tag. Only ever move the branch forward. If a
new pin does not descend from the old one (rebuilt on a newer master, say), first tag
the old pin on fossuav/ChibiOS with the release tag that used it, so that
release still clones.

When a PR merges upstream, its commits arrive with the next rebase onto
master; drop them from the stack and mark the README entry as merged.
When a PR is updated, the branch keeps the version it has until the new
head is taken, and the README says which version it carries.

## Where the PRs live, and pushing to them

#32995's head is on `davidbuzz/ardupilot`, branch
`rp2350-v5-squashed-and-cleaned-and-rebased` (remote `davidbuzz`), not on
andyp1per or origin; origin holds the alpha branches, and the follow-up
PRs' heads are on andyp1per, one branch each.

- A Claude session's push is refused by `.claude/githooks/pre-push`
  without a grant, which matches the remote branch name and the remote:
  ask for `/prepare-for-push rp2350-v5-squashed-and-cleaned-and-rebased
  --remote davidbuzz`. `grant_push.py` needs a local branch of that name.
- `grant_push.py` refuses a branch that does not exist locally. On
  2026-12-18 the old stale branch was gone, and one of that name was made
  at the pushed head, now `1c1201a44e`; it goes stale whenever the PR
  moves.
  To add to the PR, commit on a scratch branch at the PR head and push it
  by refspec (`<scratch>:rp2350-v5-squashed-and-cleaned-and-rebased`)
  from the main checkout, as worktrees lack the untracked `.claude/`
  hooks; the hook checks the pushed commit.
- A `--force-with-lease=<branch>:<sha>` needs the full SHA from
  `git rev-parse`; a short one is refused as stale.
- Other sessions work on the PR branch in the sibling clone
  `../ardupilot-rpi` and may have unpushed commits there: fetch from it
  before building on the PR, and do not move its branch. A reset there is
  gated by this repository's grant, as the hook reads the token from
  `$CLAUDE_PROJECT_DIR`: ask here with `--allow reset`.
- ChibiOS pushes (#113 was `andyp1per/ChibiOS` `rp2350-clean-v7`; the
  alpha pin is `fossuav/ChibiOS` `rp2350-releases`) go from the
  submodule's own repository (`.git/modules/modules/ChibiOS`, or a
  worktree of it) by URL, as it has no remotes for them and no pre-push
  hook. The session's command hook still refuses any push without a live
  grant, and `grant_push.py` takes only ArduPilot branch names, so each
  ChibiOS push needs Andy's go-ahead and is made while a grant he typed is
  live. That hook also matches push commands quoted inside heredoc text,
  so write notes like this one with an editor.
- #32995 has no ChibiOS commit of its own since 2026-12-24: master pins
  the merged port. A later ChibiOS change reaches it as a pull request to
  ArduPilot/ChibiOS and a pin update on ArduPilot master.
- A fold that moves fixups back across many versions of a file (mcuconf,
  the board hwdefs, `DEVELOPMENT.md`) conflicts at every step as a rebase.
  The 2026-12-11 fold was built with `git commit-tree` from per-file
  transforms instead (`../ardupilot-pr-analysis/32995/tools/fold-20261211/`).
- Build the PR's bootloaders against the PR's ChibiOS pin, not the alpha
  pin, which adds #115: detach at the PR commit, `git submodule update
  modules/ChibiOS`, then switch back and update again.
- After a ChibiOS bump waf rebuilds `libch.a` but may not relink the
  vehicle: check the log for "Linking build/<board>/unpatched/arducopter",
  and delete `unpatched/arducopter*` if it is missing.
- The autotest runner finds its repository from its own path: copy
  `.claude/skills/autotest` into a worktree to test that worktree's code.

## How the RP2350 port in ArduPilot/ChibiOS is kept

ArduPilot/ChibiOS#113 merged on 2026-12-23. Its first, large commit
(`2ad1bd2b4f`) is a backport of RP2350 support from chibios-upstream
trunk; the commits after it are the changes only ArduPilot's fork needs.
A change now goes in as a new pull request to ArduPilot/ChibiOS. Andy,
2026-12-09: the fork should track upstream, with the ArduPilot-only delta
small and visible.

- A fix that trunk has, or should have, goes in as trunk's form of it. A
  bug that is also in trunk gets a chibios-upstream PR; check whether one
  exists before fixing it only in the fork.
- Trunk may fix a bug differently from the fork's own commit: check each
  one against trunk's master, and move to trunk's version when it has one.
- Before taking a trunk commit, check which files it touches. The
  ARMv8-M-ML-ALT port stays on its March base, as trunk's later port needs
  RT 8 (no `PORT_SETUP_CONTEXT` in RT 7.0.6), so trunk commits that touch
  only that port do not apply (#786 is one).
- ChibiOS stays a no-binary change on STM32: compare MatekH743, MatekF405,
  MatekF765-Wing, MatekG474-Periph, MatekL431-Periph and the CubeOrange
  bootloader with `--consistent-builds` (AP_Periph embeds the commit hash,
  so compare within one run). ArduPilot's SPI behaviour does not change
  unless only RP2350 is affected.

What the port holds now, and what trunk has that it does not take yet, is in
HISTORY.md's open work.

## Writing about the port

Raspberry Pi verified the RP2350 at 200 MHz and 1.15 V, flash at 100 MHz,
and told Andy privately (2026-12-08). It is not published: the RP2350's
published rating is still 150 MHz, and the published 200 MHz verification
is the RP2040's. Wherever the 200 MHz operating point is justified (board
READMEs, `DEVELOPMENT.md`, PR descriptions, upstream PRs), say it was
communicated privately and is not published, and that the published rating
remains 150 MHz.

## Releases

Releases are GitHub releases on fossuav/ardupilot-rp2350, with prebuilt
firmware for each board and the vehicles that have run on it (`BOARDS`
and `vehicles()` in `build_release.sh`): Copter for RPI_UAVFC and Pico2,
and Plane for RPI_UAVFC. Laurel is left to build from source until it has
flown on the current code.

```sh
# from a clean checkout of the commit to release
Tools/RP2350/build_release.sh rp2350-YYYYMMDD
```

The script refuses a tree with tracked changes, since the firmware reports
the commit it was built from. It builds each board, then stages the
`.apj`, `.uf2`, `.bin`, `_with_bl.hex` and ELF, the committed bootloader
`.uf2` and `.bin` from `Tools/bootloaders/`, `uploader.py`, and
`SHA256SUMS` in `build/rp2350-release/<tag>/`. Asset names carry the board but no version,
so the README's `releases/latest/download/<file>` links keep working. It
then prints the `gh release create` command; write the notes first:

- the commit, and what changed since the previous release;
- which flights the release, or the commits it adds, has had;
- anything a user upgrading needs to change.

Publishing is a separate, deliberate step: a release is public the moment
it is created, and `gh` creates the tag on GitHub without a local push.

## Recording a flight

A flight of an alpha build is recorded in up to three places, kept current
together:

1. HISTORY.md here, on the release branch (`ArduPilot-4.8-rp2350-alphaN`,
   not `alphaN-auto-acro`): a dated entry, and the open work brought up to
   date. Edit it in a scratch `git worktree` of that branch so the working
   checkout is left alone, commit as `Tools: record ...`, and remove the
   worktree.
2. For AutoAcro flights, `../ap_lua/autoacro/JOURNAL.md` (a dated entry,
   appended) and `plan.md` (the status block and open items), commit prefix
   `autoacro:`. Analyse those logs by `../ap_lua/autoacro/CLAUDE.md`,
   "Reading the logs", with its `analysis/` tools, `ekf_gps_check.py` first.
3. `../ardupilot-pr-analysis/<PR>/README.md` for every PR the build carries
   whose code the flight ran, with that PR's row in the index there. Check
   that the alpha carries the PR's head by `git patch-id` before saying its
   code flew, and look in that repository first for what is already known.

Logs are named by number and `STAT_BOOTCNT`, never by path. Nothing is pushed
without Andy.

## CI

Upstream's workflows stay in `.github/workflows` unchanged, but are turned
off on this repository by `disable_upstream_ci.sh`: left on, every push
runs the whole upstream suite. Turning them off is a repository setting
and lasts, but a workflow new in a later master arrives enabled, so run
the script after each refresh. It keeps any workflow named `rp2350_*`.

`.github/workflows/rp2350_build.yml` is this repository's own CI. It builds
Copter and the bootloader for RPI_UAVFC, Pico2 and Laurel on branch pushes
and pull requests, skipping changes to `.md` and `.jpg` files only. A
Renode test joins it when Renode support for the RP2350 does.
