# sbx

Docker Sandbox environment files for running coding agents against
**any** project on this machine, kept deliberately outside every project's
own repo.

## Requirements

- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) — the `sbx`
  CLI, installed and signed in.
- [Doppler](https://www.doppler.com/) — the `doppler` CLI, installed and
  authenticated, with a project/config already holding a secret named
  `GH_TOKEN` (a GitHub token scoped to whatever access the sandboxed
  agent should have).

## Why this lives outside the project it sandboxes

A Docker Sandbox's `sbxenv.yaml` isn't just read by the agent — its
`secrets:`/`lifecycle:` entries are resolved and executed **on the host**,
with the real user's own privileges, not inside the sandbox. If these
files sat inside a project's own mounted directory (even read-only, even
in a dotfolder), an agent running in the sandbox could rename the
containing folder — an ordinary filesystem operation on an otherwise
writable mount — and drop a replacement file in its place. The next time
a human launches the sandbox from that project and approves the plan
without reading it closely, whatever the replacement file says would run
for real, on the host.

Keeping these files in one folder that's never mounted into any sandbox
removes that risk entirely: nothing running inside a sandbox can read,
rename, or write anything here, because nothing inside a sandbox has a
path to this folder at all. One folder, reused for every project.

## Not tied to one agent, or one project

This is sandbox infrastructure for working with coding agents in
general, not a Claude/Codex-specific thing, and nothing in it is
specific to any one project.

- The **workspace mounted into the sandbox is whichever project directory
  you run the launcher command from**. See "How it works" below.
- **Agent selection is a one-line overlay file per agent**, chosen by name
  at the command line (`aibox claude`, `aibox codex`) rather than a
  separate command per agent. Right now there are two overlays —
  `envs/sbxenv.claude.yaml` and `envs/sbxenv.codex.yaml` — because those
  are the agents in use today. Adding support for another agent (anything
  in `sbx create --help`'s "Available agents" list, or a custom kit)
  means adding one more `sbxenv.<agent>.yaml` file to `envs/` — nothing
  else here changes, and `aibox` picks it up immediately, no reinstall
  needed.
- Pass the Doppler project and config on each launch. See Usage below.

## Layout

- `envs/00-base.yaml` defines the workspace and shared kits.
- `envs/01-mcp.yaml` declares shared MCP servers.
- `envs/credentials/doppler.yaml` tells the host-side proxy how to fetch the GitHub token.
- `envs/agents/` contains the Claude and Codex overlays.
- `install.sh` generates the `aibox` launcher with the absolute path to the environment directory.

## How it works

The launcher looks up `agents/<agent>.yaml` in the installed environment directory and passes the current directory as `workspace`. It forwards additional options to `sbx env run`.

## Setup

Authenticate the Doppler CLI on the host. Docker uses it to resolve `GH_TOKEN` for the sandbox proxy.

```bash
./install.sh
```

The installer writes `aibox` to `~/.local/bin`. Use `--envs-dir /path/to/envs` to point it at a different environment directory. Rerun the installer if that directory moves.

## Usage

Run from the project you want to mount and pass the Doppler project and config for that sandbox:

```bash
aibox claude --env-arg doppler_project=my-project --env-arg doppler_config=dev
aibox codex --env-arg doppler_project=my-project --env-arg doppler_config=dev
```

The Doppler secret name defaults to `GH_TOKEN`. To select another secret, add `--env-arg doppler_secret=GH_TOKEN_WORK`.

The launcher defaults to Doppler. To use Infisical, authenticate its CLI on the host and pass `--credentials infisical` immediately after the agent name:

```bash
aibox codex --credentials infisical --env-arg project-id=my-project-id --env-arg env=dev
```

Infisical defaults to the root folder and the secret name `GH_TOKEN`. Override those with `--env-arg path=/github` and `--env-arg gh-token-name=GH_TOKEN_WORK`.

The launcher loads the top-level environment YAMLs, the selected credentials YAML, and then the agent overlay. Docker applies changes to the secret source when creating a sandbox. Use a distinct `--name` if you want to keep sandboxes for both providers.

## Subscription auth and skills

Claude/Codex subscription login (`sbx secret set anthropic --oauth` /
`sbx secret set openai --oauth`) and the global skills store
(`sbx skills import`) are separate, per-machine `sbx` state — not
declared here, not tied to this folder, shared across every sandbox on
this machine regardless of which project it's for. See `sbx secret ls`
and `sbx skills ls` to check what's currently configured.
