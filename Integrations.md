# Integrations

This page shows how to connect jailed agents with the host: open URLs in a browser, run under herdr, and give Nix access.

## Open URLs in the browser

`opencode` and other CLIs with login flows open URLs by spawning `xdg-open`. That fails inside a sandbox: there is no browser there, and no desktop session to launch one.

The `openUrls` permission fixes this. It relays URL opens to the host through a pipe:

```
browserchannel (in jail, set as $BROWSER) → FIFO → host handler → $BROWSER or xdg-open
```

Only `http://` and `https://` URLs are relayed. Anything else is dropped. No agent enables this permission by default: it lets the jailed program ask your host to open URLs. To opt in:

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  enableOpenUrls = true;
})
```

The same permission is also available directly as `jailed-agents.lib.${system}.openUrls`. Compose it into `extraJailOptions` alongside other jail permissions. The permission bundles `xdg-utils` itself; nothing else is needed at the call site.

One caveat: the jailed caller blocks until the host handler returns. When your browser inherits and holds the relayed stdout open, the call can hang. Retry, or open the printed URL manually.

## Run under herdr

[herdr](https://herdr.dev) detects jailed agents and shows their working/idle/blocked state in its sidebar. **No jail changes are needed** — herdr reads the pane's screen from the host.

The sandbox hides the real foreground process. Give herdr a hint, so it applies the right screen manifest:

```bash
HERDR_AGENT=pi jailed-pi
```

`HERDR_AGENT` is a host-side environment variable on the wrapper command. Use one of herdr's known agents: `pi`, `claude`, `codex`, and others. It is not configured inside the jail.

When herdr still cannot see the agent process, start the herdr server with `HERDR_PROCESS_DETECTION=child-groups`. Some `bubblewrap` setups do not expose a terminal foreground process group.

> **Why not expose the herdr socket to the jail?** The herdr socket is a control API. It spawns panes, runs commands, and sends keystrokes. herdr serves with your full host privileges, and it does not distinguish sandboxed callers. An exposed socket would let the agent open panes in directories the jail forbids — that would defeat the sandbox. So jailed-agents does **not** wire the socket in. The `HERDR_AGENT` hint gives you herdr's state tracking without that hole.

## Give the agent Nix access

`enableNix = true` grants the agent access to the host Nix daemon:

- `/nix` and `/etc/nix/nix.conf` mount read-only,
- the daemon socket `/nix/var/nix/daemon-socket` mounts read-write,
- the `nix` package is added.

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  enableNix = true;
})
```

> **Warning:** `enableNix = true` lets the agent build and run arbitrary packages from nixpkgs via the Nix daemon. This bypasses the sandbox's curated toolset. Enable it only for agents you trust to run arbitrary code.

## Mount a Nix config directory

`nixConfigDir` mounts a NixOS or system config directory into the jail. The agent can then read (or edit) the declaration:

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  nixConfigDir = "/etc/nixos";
})
```

Pass a path string for a read-only mount. Pass `{ path = "/etc/nixos"; writable = true; }` for a read-write mount. The default is `null` — nothing is mounted. This option is independent of `enableNix`.
