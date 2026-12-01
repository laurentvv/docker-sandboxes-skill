---
name: docker-sandboxes
description: Operate Docker Sandboxes, the `sbx` CLI that runs AI coding agents in isolated microVM sandboxes on the local machine or in Docker's cloud. Use this whenever someone mentions Docker Sandboxes, sbx, `sbx run`, or wants an agent (Claude Code, Codex, Copilot, Cursor, OpenCode...) to work on a repository inside a sandbox, isolate an agent from the host, set sandbox network rules or credentials, publish a port from a sandbox, build a sandbox kit, register MCP servers for a sandboxed agent, run sandboxes in CI or in Docker's cloud, or call the Sandboxes API — even if they only say "run this in a sandbox", "make sure the agent can't touch my machine" or "the agent can't reach the registry from its sandbox". Not for plain Docker containers (`docker run`, Compose) or for other sandboxing tools.
license: MIT (see LICENSE)
---

# Docker Sandboxes (`sbx`)

Docker Sandboxes run each AI coding agent in its own microVM: separate kernel, filesystem, Docker Engine and
network. The agent has root inside and nothing of the host except what you share. `sbx` is the only CLI; it
needs no Docker Desktop or Docker Engine on the host, and local use is free.

This skill documents `sbx` **v0.55.0** (official docs `docker/docs` @ `d24e3d8c`, 2026-11-30). Start with
`sbx version`; when it differs, trust `sbx <command> --help` over this skill and say so.

## The model to keep in mind

- A **sandbox** is created from an **agent** (`claude`, `codex`, `shell`...) or a kit, plus optional flags. It
  persists after the agent exits, until `sbx rm`. Stopping keeps everything; removing deletes everything
  inside it.
- `sbx run` both **creates and re-attaches**: the same workspace path or the same `--name` brings back the
  existing sandbox. `sbx create` creates without attaching.
- Only the **workspace** you mount crosses into the sandbox, and direct mounts are read-write. Credentials
  are injected by a proxy on the host and never enter the VM. Outbound traffic is deny-by-default, governed by
  rules from your preset, kits and possibly your organization.
- The agent's packages, images and files live in the sandbox. Your working tree is the only host state a
  direct-mount sandbox can change.

## Rules that prevent most mistakes

1. **Choose the workspace mode on purpose.** `sbx run claude` mounts the current directory read-write and the
   agent edits the user's tree live. Use `--clone` when the tree must stay untouched, or a mountless sandbox
   (`sbx create --name <name> <agent>`, no path) when nothing should be shared. Tell the user which one you
   picked and why. See [Decide the workspace mode](#decide-the-workspace-mode).
2. **Know whether you are creating or re-attaching.** Run `sbx ls` first. On a re-attach, `--clone`,
   `--publish`, `--skills`, `--static-mcp`, `--mount` and `--page-size` are ignored; publish ports with
   `sbx port publish` instead.
3. **Credentials go through `sbx secret`, never through `-e` or a `.env` file.** Environment variables are
   readable by everything in the sandbox. `sbx secret set <service>` is interactive: hand it to the user, or
   use a source such as `--command 'gh auth token'` that never exposes the value.
4. **When the agent cannot reach a host, read `sbx policy log` before changing anything.** Scripts and CI
   need a preset once: `sbx policy init balanced`.
5. **`sbx exec` starts no shell.** Pipes, redirects and variables need `sbx exec <name> bash -c "..."`.
   Sandbox paths in `sbx cp` must be absolute.
6. **Removal is destructive and silent about what was inside.** `sbx rm` drops a clone-mode clone with its
   unpushed commits, `sbx reset` drops every sandbox, template and secret. Copy out with `sbx cp` first and
   ask the user before `rm`, `prune`, `reset` or `policy reset`.
7. **`sbx` with no argument opens an interactive dashboard.** In scripts use `--format json`, `--no-progress`
   and `--force` (or `--yes`); confirmations cannot be piped.
8. **Local and cloud are separate worlds.** `--cloud` is a global flag placed before the verb; cloud has its
   own credentials, policy and lifecycle ([cloud.md](references/cloud.md)).

## Before you start

Five read-only commands show the state you are walking into, and `sbx diagnose` explains most broken setups:

```console
$ sbx version
$ sbx diagnose                # CLI, daemon, version mismatch, storage, sign-in; --json for scripts
$ sbx ls                      # existing sandboxes: names, status, ports, workspaces
$ sbx policy ls               # active preset and rules; a status line means organization governance
$ sbx secret ls               # which services have a credential (values are masked)
```

If `sbx` is not installed, see [Before the first run](references/cli.md#before-the-first-run) for the install
command per platform and the local virtualization prerequisites.

## Decide the workspace mode

| You want | Command | What the agent can change on the host |
| --- | --- | --- |
| Fast collaboration on one branch | `sbx run --name <name> claude` | The current directory, live, including Git hooks and CI config |
| The working tree untouched, work reviewed through Git | `sbx run --clone --name <name> claude .` | Nothing; commits come back with `git fetch sandbox-<name>` |
| Nothing shared at all | `sbx create --name <name> claude` then `sbx run --name <name>` | Nothing; the agent clones inside and pushes to a remote |
| A one-off command or test run in an isolated Linux box | `sbx create --name scratch shell` then `sbx exec scratch -- <command>` | Nothing |

Direct mode also lets the agent change files that run implicitly (`.git/hooks/`, `.github/workflows/`,
`package.json` scripts, `.vscode/tasks.json`, `.claude/`). After the session, review `git diff` **and**
`ls -la .git/hooks/` before committing, pushing or building. Clone mode protects against modification, not
inspection: untracked and ignored files such as `.env` stay readable. Details in
[security.md](references/security.md).

## Common tasks

| To | Run | Read |
| --- | --- | --- |
| Start an agent on this repository | `sbx run --name <name> <agent>` | [cli.md](references/cli.md), [agents.md](references/agents.md) |
| Pass a prompt or flags to the agent | `sbx run claude -- "fix the build"` | [cli.md](references/cli.md#pass-arguments-to-the-agent) |
| Run a command in a sandbox, open a shell | `sbx exec <name> -- <cmd>`, `sbx exec -it <name> bash` | [cli.md](references/cli.md#run-commands-and-open-a-shell-sbx-exec) |
| Copy files in or out | `sbx cp ./file <name>:/abs/path` | [cli.md](references/cli.md#copy-files-sbx-cp) |
| Open a dev server from the sandbox | `sbx port publish <name> 8080:3000` | [cli.md](references/cli.md#publish-ports) |
| Give the agent a GitHub token or API key | `sbx secret set github --command 'gh auth token'` | [credentials.md](references/credentials.md) |
| Allow or block a destination | `sbx policy allow network <host>` | [network-policy.md](references/network-policy.md) |
| Reuse an environment across the team | `sbxenv.yaml` with `sbx env run`, or a kit | [configuration.md](references/configuration.md), [kits.md](references/kits.md) |
| Save a configured sandbox as an image | `sbx template save <name> <image>:<tag>` | [cli.md](references/cli.md#save-load-and-prune-templates) |
| Register MCP servers for the agent | `sbx mcp add <name> --url <url>` | [mcp-gateway.md](references/mcp-gateway.md) |
| Tune settings, GPU, proxy, models | `sbx settings set <key> <value>` | [configuration.md](references/configuration.md) |
| Run sandboxes in CI or from a script | `sbx create`, `sbx exec`, `sbx rm --force` | [workflows.md](references/workflows.md#ci-and-headless-use) |
| Run on Docker's cloud | `sbx --cloud run claude` | [cloud.md](references/cloud.md) |
| Drive sandboxes from code | Sandboxes API and SDK | [api-sdk.md](references/api-sdk.md) |
| Anything fails | `sbx diagnose`, `sbx policy log` | [troubleshooting.md](references/troubleshooting.md) |

## Command cheat sheet

```console
$ sbx run --name my-sandbox claude          # create (or re-attach) with the current directory mounted
$ sbx run --rm claude                       # throwaway: removed when the agent exits
$ sbx run -d --name my-project claude .     # detached, keeps running after the command returns
$ sbx exec -it my-sandbox bash              # shell inside
$ sbx cp ./config.json my-sandbox:/home/agent/workspace/
$ sbx port publish my-sandbox 8080:3000
$ sbx stop my-sandbox                       # keeps everything; sbx run --name my-sandbox restarts it
$ sbx rm my-sandbox                         # asks for confirmation; must be stopped (or --force)
$ sbx policy allow network registry.npmjs.org
$ sbx secret set anthropic                  # prompts for the value
$ sbx template save my-sandbox my-template:v1
```

## Operating on the user's machine

- Prefer **read-only commands first** (`ls`, `inspect`, `policy ls`, `policy log`, `secret ls`, `diagnose`)
  and show the user what you found before changing state.
- **Scope what you can.** A rule or secret with `--sandbox <name>` touches one sandbox; without it, every
  sandbox on the machine. `--deny-network` at creation narrows access and stays valid under governance.
- **Never print a secret.** `sbx secret ls` masks values; keep it that way. Avoid `--value` and `--token`,
  which land in shell history and process listings.
- **Confirm before destroying**: `sbx rm`, `sbx rm --all`, `sbx prune`, `sbx reset`, `sbx policy reset`,
  `sbx template rm` and `template prune`. Restate what each will delete, in the user's terms.
- **Flag what runs on the host**: commands declared in an `sbxenv.yaml` (shown in a plan before approval) and
  local stdio MCP servers (host processes with host permissions, not sandboxed).
- **Report at the end**: the sandbox name, the workspace mode, what was allowed on the network, what the agent
  changed in the working tree, and what to review.

## When something fails

1. `sbx diagnose` for the installation, the daemon and sign-in; `sbx daemon logs --tail 200` for details.
2. "Approval required for <host>" or a package install that fails: network policy
   ([network-policy.md](references/network-policy.md#symptom-quick-reference)).
3. API key errors with a valid key: the request probably left through the `transparent` proxy path and got
   no credential injection ([credentials.md](references/credentials.md#how-injection-works)).
4. A flag that "did nothing": you re-attached to an existing sandbox (rule 2 above).
5. A command the docs mention that does not exist (`sbx start`, `sbx ports`): see the
   [errata](references/troubleshooting.md#documentation-errata-for-v0550).

## Reference files

Read only what the task needs; each file starts with a table of contents and ends with its official sources.

| File | Read when |
| --- | --- |
| [references/cli.md](references/cli.md) | Any local `sbx` command: run, create, exec, cp, ports, templates, stop and remove, scripted output, the v0.55.0 command map |
| [references/security.md](references/security.md) | Deciding how much of the host to expose; explaining guarantees; reviewing a direct-mount session |
| [references/network-policy.md](references/network-policy.md) | Presets, allow and deny rules, HTTP rules, approvals, UDP, organization governance |
| [references/credentials.md](references/credentials.md) | API keys, tokens, secret managers, custom secrets, registries, SSH agent |
| [references/configuration.md](references/configuration.md) | `sbx settings` keys, `sbxenv.yaml`, models, GPU passthrough, registry mirror, upstream proxy |
| [references/workflows.md](references/workflows.md) | Git strategies, local services, CI and headless use, shared agent skills |
| [references/mcp-gateway.md](references/mcp-gateway.md) | Registering MCP servers and connecting a sandboxed agent to them |
| [references/kits.md](references/kits.md) | Using kits, persistent volumes, authoring, building and debugging a kit |
| [references/agents.md](references/agents.md) | Supported agents (name, authentication, startup command) and editor integrations |
| [references/cloud.md](references/cloud.md) | Cloud sandboxes: `--cloud`, lifecycle, TTL, schedules, volumes, moving a sandbox |
| [references/api-sdk.md](references/api-sdk.md) | Sandboxes API and SDK from code |
| [references/troubleshooting.md](references/troubleshooting.md) | Symptom to fix, documentation errata, FAQ |

Provenance (upstream commit, CLI version, what was verified and how): [PROVENANCE.md](PROVENANCE.md).
