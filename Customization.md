# Customization

This page shows how to customize a jailed agent. All examples override the default options of a builder function.

## Use a custom package or name

Override the agent package, or change the command name:

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  name = "secure-opencode";
  pkg = pkgs.opencode_2_0;
})
```

## Add extra packages

Include additional packages in the sandbox environment:

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  extraPkgs = [ pkgs.nodejs pkgs.python3 ];
})
```

## Mount additional directories

Give read-write or read-only access to directories:

```nix
(jailed-agents.lib.${system}.makeJailedOpencode {
  extraReadwriteDirs = ["~/projects"];
  extraReadonlyDirs = ["~/readonly-cache"];
})
```

Some agents read from directories beyond their defaults. Goose also uses `~/.agents` for global hints (`AGENTS.md`) and for its installed-agents and plugins features. Mount that directory when you rely on them:

```nix
(jailed-agents.lib.${system}.makeJailedGoose {
  extraReadwriteDirs = [ "~/.agents" ];
})
```

## Set environment variables

Set environment variables inside the jail:

```nix
(jailed-agents.lib.${system}.makeJailedPi {
  env = {
    EDITOR = "${pkgs.neovim}/bin/nvim";
    VISUAL = "${pkgs.neovim}/bin/nvim";
  };
})
```

## Forward environment variables

Copy environment variables from the host shell into the jail:

```nix
(jailed-agents.lib.${system}.makeJailedPi {
  fwdEnv = [ "PKG_CONFIG_PATH" ];
})
```

Do not forward secrets. Variables that are unset in the host shell are skipped.

## Create a custom agent

Is your agent not pre-configured? Build a jail for it with `makeJailedAgent`:

```nix
(jailed-agents.lib.${system}.makeJailedAgent {
  name = "my-custom-agent";
  pkg = pkgs.my-agent-package;
  configPaths = [
    "~/.config/my-agent"
    "~/.local/share/my-agent"
  ];
  extraPkgs = [
    pkgs.pandoc
    pkgs.ffmpeg
  ];
})
```

Use the pre-configured builders (`makeJailedCrush`, `makeJailedOpencode`, `makeJailedPi`) when possible. They provide simpler APIs and sensible defaults. Use `makeJailedAgent` only for unsupported agents, or for full control.

## Advanced: jail options

The `internals` API gives access to the underlying `jail.nix` combinators. Use it to modify base jail options — for example, to disable network access:

```nix
let
  jail = jailed-agents.lib.${system}.internals.jail;
  combinators = jail.combinators;
in
{
  packages.x86_64-linux.opencode-no-net = jailed-agents.lib.${system}.makeJailedOpencode {
    baseJailOptions = [
      combinators.time-zone
      combinators.no-new-session
      combinators.mount-cwd
    ];
  };
}
```

See the [jail.nix combinators documentation](https://alexdav.id/projects/jail-nix/combinators/) for a complete reference on available combinators.
