# Implementation details

Read before the first task group. The gates (one group per commit, a stop
only before a step that acts outside the branch and cannot be undone) are
in `CLAUDE.md`.

## Right after `#spec-ok`

Go on in the same session, without stopping and without asking for
`/clear`; fresh subagents keep the long interview out of the code work:

- **L:** run `plan.md` with the `execute-plan` skill (one fresh implementer
  subagent and one reviewer per task group, a ledger outside the repo). If
  that skill is not installed, do the same by hand: one fresh subagent per
  group, its diff checked by you, its commit before the next group.
- **S and M:** give `spec.md` to one fresh implementer subagent: the spec
  path, the project rules that matter (tests first for a bug fix, commit
  with `.claude/bin/sdd commit`, name the files), and what done means. Check
  its diff yourself, then run the spec's "Ellenőrzés" checks.
- The subagent puts out-of-scope ideas in its report, never in a file; you
  move them to `specs/backlog/`.

- Parallel subagents in one worktree each commit only their own files, by
  name; say so in each subagent's prompt.
- The "fails before the fix" check of a regression test: use `prove_red`
  from `.claude/lib/sdd_check.sh`.
- When the feature has visible or audible output (style, layout), the owner
  looks at a live sample in the task group that introduces it (for S/M,
  during the implementation), not only at the final manual check. The
  handover of the sample lists the agent's own decisions that affect
  visible behaviour (for example "the button stays active instead of
  disabled"), so the owner can overrule them on the sample. The
  fresh-subagent probe runs only after this, so it tests the final guide.
- Work on another branch during a feature (for example a backlog proposal
  on a `replanning/` branch) goes into its own worktree: `git worktree add
  ../<repo>-<topic> <branch>`.
