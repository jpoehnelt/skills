---
name: jj
description: Work safely with Jujutsu (jj) in colocated Git repos, parallel multi-agent workspaces, megamerges, and GitHub PRs. Use when a repository contains .jj/, when creating or resetting jj workspaces, when pushing bookmarks or opening PRs from detached HEAD, or when recovering edits with jj op log and jj undo.
---

# Jujutsu (jj)

Use `jj` for every repository mutation when `.jj/` is present. Read-only `git` commands (`status`, `rev-parse`, `log`, `diff`, `show`, `ls-files`) are safe, while mutating `git` commands (`commit`, `checkout`, `switch`, `rebase`, `reset`, `push`, `pull`, `merge`, `stash`, `add`, `cherry-pick`) fight `jj`'s working-copy snapshot and detached `HEAD`.

Repo facts (from AGENTS.md): the default remote trunk bookmark (such as `main@origin`), the workspace pool naming and build-daemon shutdown command (such as `bazelisk shutdown`), the repo's test or remote-execution command, and any repo-local hook paths.

## Core loop

1. Fetch remote bookmarks and start from the remote trunk rather than a potentially stale local bookmark:
   ```bash
   jj git fetch
   jj new main@origin
   ```
   After `jj git init --colocate`, run `jj bookmark track main --remote=origin` once so local `main` advances on fetch.
2. Edit files freely (`jj` snapshots unignored changes automatically; never run `git add`).
3. Inspect and record intent:
   ```bash
   jj status
   jj diff
   jj describe -m "type(scope): summary"
   ```
4. Start the next change with `jj new`, or fold working-copy edits into the parent with `jj squash`.

## Push and open a GitHub PR

Colocated repos leave Git on detached `HEAD`, so bare `gh pr create` fails without an explicit head branch.

- Push with an auto-named change bookmark:
  ```bash
  jj git push -c @
  ```
- Or attach an explicit bookmark and push it:
  ```bash
  jj bookmark create feat/my-change -r @
  jj git push --bookmark feat/my-change
  ```
- Open the PR with `--head <bookmark>` (or use the `jj pr` alias when configured):
  ```bash
  gh pr create --head feat/my-change --title "..." --body "..."
  ```
- Never push directly to `main`.

## Parallel workspaces

Reuse a fixed pool of workspaces instead of creating fresh clones, especially when each workspace runs a persistent build daemon or shares a repository cache.

- Create a workspace once: `jj workspace add ../<repo>-agent-1 --name agent-1`
- Reset it for the next task: `jj git fetch && jj new main@origin`
- Read and edit files strictly under the acquired workspace path (or via `jj file show -r main@origin 'file:<path>'`), never the primary checkout, which can lag behind `main@origin`.
- Shut down any per-workspace build daemon before removing a workspace:
  ```bash
  <shutdown-build-daemon>
  jj workspace forget agent-1
  rm -rf ../<repo>-agent-1
  ```

## Megamerge integration testing

Combine multiple in-flight changes in a disposable merge commit to test them together without mutating their individual PR histories:

```bash
jj new <rev1> <rev2> -m "test: megamerge <rev1> + <rev2>"
<repo-test-command>
jj abandon
```

After verification, push each original revision (`<rev1>`, `<rev2>`) as its own focused PR.

## Undo and recovery

Every `jj` command records an operation. Inspect history and roll back mistakes cleanly:

```bash
jj op log -n 10
jj undo
jj op restore <op-id>
```

## Repo guardrails

- Ignore `/.jj/`, build symlinks, and agent scratch folders in `.gitignore`, and cap `snapshot.max-new-file-size` in user config so large artifacts are never snapshotted.
- When enforcing `jj` for one repo, prefer repo-local `PreToolUse` hooks (`.agents/hooks.json`, `.codex/hooks.json`) and `.githooks/pre-push` (allowing pushes whose ancestor process is `jj`) over mutating global dotfiles.
- If a `git` PATH shim is enabled, pin `git.executable-path` in `jj` config to the real `git` binary so `jj`'s own subprocesses never recurse into the shim.

## Review checklist

- New work started from `main@origin` (not a stale local `main` or merged PR bookmark).
- All file reads and edits targeted the active workspace path (not a stale primary checkout).
- No mutating `git` commands were run inside a `.jj/` checkout.
- `gh pr create` passed `--head <bookmark>` explicitly.
- Any temporary workspace had its build daemon shut down and was removed with `jj workspace forget`.
- Any temporary megamerge commit was abandoned before pushing individual PRs.
