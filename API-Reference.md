# API Reference

This page lists all builders, their options, and the defaults. See the [available agents table](https://github.com/andersonjoseph/jailed-agents#available-agents) in the README for the full list of pre-configured builders.

## Pre-configured builders (`makeJailed<AgentName>`)

```nix
makeJailed<AgentName> {
  name ? "jailed-<agent-name>",
  pkg ? /* default package from llm-agents.nix */,
  extraPkgs ? [],
  extraJailOptions ? [],
  enableOpenUrls ? false,
  extraReadwriteDirs ? [],
  extraReadonlyDirs ? [],
  env ? {},
  fwdEnv ? [],
  enableNix ? false,
  enableGitWorktrees ? {},
  nixConfigDir ? null,
  baseJailOptions ? commonJailOptions,
  basePackages ? commonPkgs
}
```

## Custom agent builder (`makeJailedAgent`)

```nix
makeJailedAgent {
  name,
  pkg,
  configPaths,
  extraPkgs ? [],
  extraJailOptions ? [],
  enableOpenUrls ? false,
  extraReadwriteDirs ? [],
  extraReadonlyDirs ? [],
  env ? {},
  fwdEnv ? [],
  enableNix ? false,
  enableGitWorktrees ? {},
  nixConfigDir ? null,
  baseJailOptions ? commonJailOptions,
  basePackages ? commonPkgs
}
```

## Options

- **`name`**: (Required) The command name for the jailed agent.
- **`pkg`**: (Required) The agent package to sandbox.
- **`configPaths`**: (Required for `makeJailedAgent`) A list of essential configuration paths the agent needs read-write access to (for example `["~/.config/my-agent"]`).
- **`extraPkgs`**: A list of additional packages to include in the sandbox.
- **`extraJailOptions`**: A list of extra jail permissions appended to `baseJailOptions` (for example `[ openUrls ]`). Pre-configured builders merge this on top of their own defaults.
- **`extraReadwriteDirs`**: A list of directories to mount with read-write access.
- **`extraReadonlyDirs`**: A list of directories to mount with read-only access.
- **`env`**: An attribute set of environment variables to set inside the jail (for example `{ EDITOR = "nvim"; }`).
- **`fwdEnv`**: A list of environment variables to forward from the host shell into the jail (for example `[ "PKG_CONFIG_PATH" ]`). Set variables are forwarded; unset ones are skipped.
- **`enableNix`**: When `true`, grants the agent access to the host Nix daemon: mounts `/nix` and `/etc/nix/nix.conf` read-only, the daemon socket `/nix/var/nix/daemon-socket` read-write, and adds the `nix` package.

  > **Warning:** `enableNix = true` lets the agent build and execute arbitrary packages from nixpkgs via the Nix daemon, bypassing the sandbox's curated toolset. Only enable it for agents you trust to run arbitrary code.

- **`nixConfigDir`**: Mounts a NixOS/system config directory into the jail so the agent can read (or edit) the declaration. Pass a path string to mount it read-only (for example `"/etc/nixos"`), or `{ path = "/etc/nixos"; writable = true; }` to mount it read-write. Defaults to `null` (nothing mounted). Independent of `enableNix`. See [[Integrations]].
- **`enableGitWorktrees`**: Mounts the shared `.git` directory when the agent is launched from inside a git worktree, so git commands work. `{ enable = true; }` is enough to work inside an existing worktree; `dir` lets the agent create new worktrees there (sugar for `extraReadwriteDirs`), and `mountGitConfig = true` mounts `~/.gitconfig` read-only, tolerating its absence. Defaults to `{ }`. See [[Git-Worktrees|Git Worktrees]].
- **`enableOpenUrls`**: When `true`, adds the `openUrls` permission: `xdg-utils` in the jail plus a relay that opens `http(s)://` URLs on the host. Defaults to `false`. See [[Integrations]].
- **`baseJailOptions`**: Overrides the default set of jail options.
- **`basePackages`**: Overrides the default set of base packages.

## What is included by default

- **Common packages**: All agents include `bash`, `curl`, `wget`, `jq`, `git`, `ripgrep`, `gnugrep`, `gawk`, `ps`, `findutils`, `gzip`, `unzip`, `gnutar`, and `diffutils`.
- **Common jail options**: All jails include network access, system timezone propagation, prevention of new session creation, and mounting of the current working directory.

## Agent-specific extras

- **opencode extras**: `jailed-opencode` additionally includes `xdg-utils`. `opencode web` serves its web interface either way, but it also tries to open the URL in a browser. Without `xdg-open` present, that attempt dumps a not-found stack trace. Auto-opening is opt-in via `enableOpenUrls = true`.
- **opencode2 extras**: `jailed-opencode2` also includes `xdg-utils`. `makeJailedOpencode2` accepts `enableClaudeCode ? false`; when `true`, it adds the `claude-code` package and mounts `~/.claude` and `~/.claude.json` read-write, so opencode2 can run Claude agents through the Claude Code harness.

  > **Warning:** `~/.claude` and `~/.claude.json` hold your Claude login credentials. With `enableClaudeCode = true`, the agent can read and change them.

- **omp extras**: `jailed-omp` additionally includes `chromium`, plus `dejavu_fonts` and a generated fontconfig config (`FONTCONFIG_FILE`) so browser renders have usable fonts inside the tmpfs jail. omp prefers a system Chromium over its managed download (which cannot execute on NixOS), and its browser tool launches it with `--no-sandbox` inside the jail — bubblewrap remains the security boundary.
