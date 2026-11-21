# jailed-agents

`jailed-agents` is a secure Nix sandbox for LLM agents. It runs AI coding agents in isolated environments with controlled access.

It is built on [jail.nix](https://alexdav.id/projects/jail-nix/) and `bubblewrap`. Your agents get the autonomy to be useful. They do not get full access to your system.

> **Linux only.** The sandbox is built on [`bubblewrap`](https://github.com/containers/bubblewrap). Bubblewrap needs Linux namespaces (user, pid, net, …) and bind mounts. macOS has no equivalent. `jailed-agents` is **not compatible with Nix on macOS** and supports Linux only.

## Features

- **Zero-trust sandbox**: by default, agents have no access to your home directory, SSH keys, or other sensitive files.
- **Sensible defaults**: 14 common packages and secure jail options come enabled out of the box.
- **Composable**: reuse common configurations to build custom sandboxed environments.
- **Pre-configured agents**: ready-to-use jails for popular agents like `crush`, `opencode`, and `pi`.
- **Custom agent builder**: build a secure jail for any agent with `makeJailedAgent`.
- **Declarative tooling**: you define which commands, packages, and directories the agent can access.
- **Seamless Nix integration**: works with your existing Nix flakes setup.

## Documentation

**Start**

- [[Getting-Started|Getting Started]] — install and run your first jailed agent

**Guides**

- [[Customization]] — change packages, names, mounts, and environment
- [[Git-Worktrees|Git Worktrees]] — run the agent inside git worktrees
- [[Integrations]] — open URLs on the host, run under herdr, give Nix access
- [[Examples]] — a Go development environment

**Reference**

- [[API-Reference|API Reference]] — all builders, options, and defaults

## Why not Docker?

Docker is a heavy solution for this use case. It would need a duplicate of your Nix environment inside a Dockerfile. `jailed-agents` is built on technologies that integrate with a Nix workflow directly:

- **`bubblewrap`** — the lightweight sandbox technology used by Flatpak.
- **`jail.nix`** — a declarative, Nix-native library for building `bubblewrap` sandboxes.
- **Nix flakes** — integrates into your existing development environment with no extra overhead.
