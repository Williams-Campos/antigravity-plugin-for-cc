# Troubleshooting and limitations

## Common problems

| Symptom | Cause and fix |
|---|---|
| `BASELINE VERIFICATION FAILS` | Verification does not pass even without agy's changes: something is missing from `link` or `setup`, or the project was already broken. See `.agy/runs/_baseline.log` |
| `failed (executor)` | The executor failed after agy delivered (`detail` names the command). agy's work is kept: fix the cause, then `agy-task recheck <id>`. Do not use `run --restart`, which discards it |
| A warning names files with uncommitted changes | Those files changed both in the task and in your working copy. Commit or discard your copy before `accept` |
| Build artifacts appear in a diff | Add their pattern to `artifacts` in `config.toml` |
| `failed (git)` | agy switched branches in its worktree. Inspect it with `git -C <worktree> status`, then `run --restart` |
| Repeated `failed (gates)` on formatting or lint | Add the formatter to `autofix` |
| `could not integrate` on accept | The task's files changed in the project since the task started. Commit or discard those changes, or `run --restart` |
| `containment check failed for agy X` | Strict mode only: that agy version does not enforce the expected permissions. Run `agy-task doctor --probe` again |
| `requires Python 3.11` | Set `AGY_BRIDGE_PYTHON` to the path of a recent Python |
| `agy-task: command not found` | `~/.local/bin` is not on your `PATH` |

`agy-task doctor` checks the whole installation and is the first thing to run when something
looks wrong.

## Known limitations

- **No verification command, no delegated implementation.** Without one Claude has nothing
  objective to accept on.
- **In collaborative mode agy can run anything** in its worktree, with your user's permissions,
  exactly like agy used directly. The worktree keeps it off your working copy and your branch,
  not off your machine. Use `mode = "strict"` where that is not acceptable.
- **Linked paths are shared.** Whatever is in `link` (such as `node_modules`) is the project's
  real folder; agy is told not to modify it.
- **The worktree starts from the last commit.** Uncommitted changes do not reach agy, except for
  the files listed in `seed`.
- **Your code is sent to Google** when you delegate. Do not delegate files that contain secrets.
- **Quota depends on your Google plan.** When the model's quota runs out the turn moves to
  `model_fallback` (Argon); only when both are exhausted does the task end with exit code `10`.
- **Implementing takes minutes.** Neon is thorough, not instant. `--max` (Carbon) reasons more
  deeply and spends more quota; keep it for the hardest work.
