# Agent guide for this f3d fork (Spark Robotic)

This repo is an unmodified fork of the open-source F3D viewer (upstream: `f3d-app/f3d`). Spark Robotic uses
an `f3d.exe` build only as a tool, for example BOM thumbnails in sr-drawing-pack (`F3D_EXE`). Nothing here is
Spark Robotic code yet. Template profile: **Light** (workstation-core state-init).

## Read first, before starting work or asking
Read in order: (1) this file, (2) upstream's own guides (`README.md`, `CONTRIBUTING.md`, `AI_POLICY.md`),
(3) live state in this repo once work starts (`STATE.md` on the trunk, this branch's `STATE-<slug>.md`),
(4) notes in the shared store: `<Projects>\_claude\Claude Projects\Working Memory\memory\f3d\INDEX.md`
(preferences, machine facts, gotchas; no status). If a rule or note already answers a question, act on it.

## Rules
- Spark Robotic changes go on a branch + PR in this fork, never force-push.
- Never open issues, pull requests or discussions on upstream `f3d-app/f3d` with AI-written content:
  upstream's `AI_POLICY.md` bans it. Upstream contributions are Daniel's own, written by him.
- Light profile: no `STATE.md`, `BACKLOG.md` or `archives/` until Spark Robotic work starts here. When it does,
  create them with workstation-core `state-init` (`state_manager.py init`), at the repo root.
- No HANDOFF or handoffs/ files; STATE-<slug>.md is the handoff. Progress lives only in the STATE files.

## Role table
| Role | Location | Read when |
|---|---|---|
| Router | `AGENTS.md` | every session, first |
| Decisions (why) | none yet (add `DECISIONS.md` when the first fork decision is made) | before changing behavior |
| Rules (how) | this file, plus upstream `CONTRIBUTING.md` and `AI_POLICY.md` | before any edit or commit |
| SPEC (done criteria) | none | - |
| Data (values) | none | - |
| Live state | `STATE.md` (trunk), `STATE-<slug>.md` (committed on its branch), `archives/`: created when work starts | every session once they exist |
| Backlog | `BACKLOG.md` at the repo root: created when work starts | picking the next task |
| Notes | store `f3d/INDEX.md` (preferences, machine facts, gotchas; no status) | before asking the maintainer anything |
| Branch checklist | `TASK.md` at the worktree root, git-ignored | while working the branch |
| Repo profile | `repo-profile.json` (committed; a rerun uses it) | when rerunning state-init |
