# EarWig

EarWig is a Linux music player for DJ prep. Keep the feature set small.

## Current work

We’re settling the working specs before writing Epic 0. Start with
`docs/earwig_handoff.md`. Paul’s agreed specs take precedence over the handoff.
Check fooyin references against the local checkout before relying on them.

## Planning and delivery

- Branch each feature from `main` (e.g. `fb`). Create numbered sprint branches
  from the feature branch using an underscore (e.g. `fb_01`, `fb_02`).
- Give each epic a `00-epic-overview.md` covering its goal,
  shared decisions, sprint order and definition of done.
- Write one `NN-title.md` per sprint. Match its number to the sprint branch.
  Define scope, exclusions, acceptance checks and a `## Summary of work` section.
- Read the overview and matching sprint brief together. Implement only that
  sprint and make one focused implementation commit.
- Have Astra and Claude independently review the same commit against the brief.
  Keep findings separate from fixes. Consolidate both reports for Paul to review.
- Apply only findings Paul marks **ACTION**. Verify and commit the fixes, record
  the outcome in the sprint brief and carry decisions into affected later briefs.
- Merge each sprint into its feature branch after audit review and agreed fixes.
  Merge the completed feature directly into `main`. There is no `prod` branch.

When Epic 0 is written, add the active paths, feature branch name, agent settings,
audit filenames and verification commands here.

## Workspace

- Prefix shell commands with `rtk`.
- Get Paul’s explicit approval before deleting files or directories.
