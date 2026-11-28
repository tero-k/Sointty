# Agent conventions for Sointty

- **No em dash (`—`, U+2014) in `README.md` or `docs/`.** Use a comma, colon,
  semicolon, or parentheses instead. This is a standing user rule; apply it in
  every session, including when editing existing text.
- Fidelity contract: never convert, resample, or remix audio without an
  explicit, labeled user opt-in (see `docs/PLAN.md`).
- The RT output path (render threads) must not allocate, lock, or do I/O other
  than device writes.
- Run `cargo test --workspace` before committing; verify playback changes on
  real hardware when a device is available.
- For GitHub work, preserve unrelated changes; stage only the files or hunks
  belonging to the completed task, review the staged diff and run the required
  checks before making a focused, imperative local commit. Use the effective
  Git-configured user name and email as both author and committer, with no AI
  co-author or identity override. Never push, merge, rewrite history, or
  bypass signing and review requirements unless explicitly instructed.

## Git workflow (standing strategy)

- `main` is always releasable. Do not commit directly to `main`; develop every
  change on a short-lived branch.
- Branch naming: `feat/<slug>` for features, `fix/<slug>` for bugs,
  `docs/<slug>` for documentation, `chore/<slug>` for maintenance (refactors,
  dependency bumps, tooling). One concern per branch.
- Keep commits small and focused with imperative subjects; each commit should
  build and pass tests on its own where practical.
- Open a pull request for every branch, even when working solo: describe why
  and what changed, list checks run and limitations, self-review the full
  diff, and link relevant issues.
- Merge with a squash merge so `main` stays linear and each change is one
  commit; never force-push `main`, never rewrite published history.
- Before merging: `cargo test --workspace` passes, playback-affecting changes
  verified on real hardware when a device is available, and the PR checks are
  green.
- Version bumps and `CHANGELOG.md` updates happen in a dedicated release
  commit/branch, separate from feature work.
