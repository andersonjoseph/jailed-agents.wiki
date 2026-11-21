# Getting Started

This page shows how to install `jailed-agents` and run your first jailed agent.

## Add the input

Add `jailed-agents` as an input to your `flake.nix`:

```nix
inputs.jailed-agents.url = "github:andersonjoseph/jailed-agents";
```

## Run a pre-built agent

Build and run a pre-configured agent with one command:

```bash
nix run github:andersonjoseph/jailed-agents#jailed-opencode
```

Or add `jailed-agents` as an input first, then run:

```bash
nix run .#jailed-opencode
```

See the [available agents table](https://github.com/andersonjoseph/jailed-agents#available-agents) in the README for all pre-configured agents.

## Add a jailed agent to your devShell

For more control, add a customized agent to your `devShell`:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    jailed-agents.url = "github:andersonjoseph/jailed-agents";
  };

  outputs = { nixpkgs, jailed-agents, ... }:
    let
      system = "x86_64-linux";
      pkgs = import nixpkgs { inherit system; };
    in {
      devShells.${system}.default = pkgs.mkShell {
        packages = [
          (jailed-agents.lib.${system}.makeJailedOpencode {
            extraPkgs = [ pkgs.nodejs pkgs.python3 ];
          })
        ];
      };
    };
}
```

Run `nix develop`. The `jailed-opencode` command is now available in your shell.

## Security note

The `jailed-` prefix (for example `jailed-crush`) makes clear that you run a sandboxed version of the agent. When the agent tries to access a file outside its approved directories, you see a "Permission denied" error. This is the sandbox at work. It is not a bug.

## Next steps

- [[Customization]] — change the package, the name, or the environment
- [[Integrations]] — open URLs on the host, run under herdr, give Nix access
- [[API-Reference|API Reference]] — see all options
