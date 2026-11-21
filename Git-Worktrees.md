# Git Worktrees

This page shows how to run a jailed agent inside a git worktree.

## The problem

A git [worktree](https://git-scm.com/docs/git-worktree) keeps its `.git` directory in the **main repository** — separate from the worktree's working directory. The jail mounts only the directory you launch the agent from (`$PWD`). When you launch an agent from inside a worktree, git breaks: every command fails with `fatal: not a git repository`.

## The fix

`enableGitWorktrees` solves this. When you launch the agent from inside a worktree, the option detects the shared `.git` directory and mounts it read-write. `status`, `log`, `commit`, and other commands then work as expected.

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  enableGitWorktrees = true;
})
```

## Options

The option is an attribute set:

| Field | Default | Purpose |
| --- | --- | --- |
| `enable` | `false` | Turn on the shared `.git` auto-mount. `enableGitWorktrees = true` is shorthand for `{ enable = true; }`. |
| `dir` | `null` | Directory (read-write) where the agent may **create** new worktrees, for example via `git worktree add`. This is sugar for `extraReadwriteDirs = [ dir ]`. The directory must already exist on the host. |
| `mountGitConfig` | `false` | Mount `~/.gitconfig` read-only, so the agent inherits your global `user.name` / `user.email`. Uses a tolerant bind: a missing `~/.gitconfig` is skipped; the launch does not fail (unlike `extraReadonlyDirs`, which would hard-fail). |

## Full example

Work inside worktrees, create new ones, and use your global git identity:

```nix
(jailed-agents.lib.${system}.makeJailedCrush {
  enableGitWorktrees = {
    enable = true;
    dir = "~/projects/myrepo-worktrees";
    mountGitConfig = true;
  };
})
```

## Identity

The jail's home is an ephemeral tmpfs. `~/.gitconfig` is not visible there by default. Without `mountGitConfig`, set your identity in the repo's own config:

```bash
git -C <repo> config user.email …
```

The repo config lives in `.git/config`. It travels with the shared `.git` mount automatically.

## Safety

The resolver binds the shared `.git` only when `$PWD` is a genuine git worktree. It verifies that `$PWD/.git` is a gitdir file, and that its target resolves *inside* the shared `.git` directory. A plain directory, or a crafted `.git` pointer at another repository, is never bound. This feature cannot reach the `.git` directory of an unrelated repo. The check is structural, not path-based. It works for repositories kept anywhere, including outside `$HOME`.
