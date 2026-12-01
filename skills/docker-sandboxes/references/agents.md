# Agents and integrations

Read this when choosing an agent for `sbx run <agent>`, authenticating it, forwarding a prompt or
flag to it, or connecting an editor or desktop app to a **local** sandbox over SSH. It covers the
command to run, how each agent authenticates, and what runs on the host rather than in the sandbox.
Lifecycle and `--` rules: [cli.md](cli.md); secrets: [credentials.md](credentials.md); skills store:
[workflows.md](workflows.md); MCP: [mcp-gateway.md](mcp-gateway.md); cloud: [cloud.md](cloud.md).

## Contents

- [Pick an agent](#pick-an-agent) — name, vendor, startup command, authentication, base image
- [Rules common to every agent](#rules-common-to-every-agent) and [forwarding a
  prompt](#forward-a-prompt-without-losing-the-defaults)
- Agents: [Claude Code](#claude-code), [Codex](#codex), [Copilot](#copilot), [Cursor](#cursor),
  [Devin](#devin), [Docker Agent](#docker-agent), [Droid](#droid), [Kiro](#kiro),
  [OpenCode](#opencode), [Shell](#shell)
- [Shared skills and MCP per agent](#shared-skills-and-mcp-per-agent)
- [Connect editors and apps over SSH](#connect-editors-and-apps-over-ssh) — setup, settings keys,
  host versus sandbox, desktop apps
- [Integrations](#integrations) — VS Code, Cursor, Claude Desktop, ChatGPT, Orca, T3 Code
- [Cloud differences](#cloud-differences)

## Pick an agent

`sbx run <agent> [PATH]` creates the sandbox if needed and attaches the agent ([cli.md](cli.md)).
"Secret" means `sbx secret set <service>` on the host: the proxy injects the value and the sandbox
only sees a placeholder ([credentials.md](credentials.md)). The built-in `gemini` agent name was
retired in 0.53.0.

| `sbx run` name | Agent (vendor) | Default startup command | Authentication | Image `docker/sandbox-templates:` |
| --- | --- | --- | --- | --- |
| `claude` | Claude Code (Anthropic) | `claude --dangerously-skip-permissions` | Secret `anthropic` (API key), or `/login` inside the agent when no key is stored (Claude subscription) | `claude-code` |
| `codex` | Codex (OpenAI) | `codex --dangerously-bypass-approvals-and-sandbox` | `sbx secret set openai --oauth` (OAuth on the host) or secret `openai`; with neither, `sbx run codex` prompts on the host | `codex` |
| `copilot` | GitHub Copilot CLI | `copilot --yolo` | Secret `github`: a token with Copilot access | `copilot` |
| `cursor` | Cursor CLI | `cursor-agent --yolo` | Secret `cursor`; with no key, an OAuth prompt inside the sandbox on first run (no ahead-of-time OAuth) | `cursor-agent-docker` |
| `devin` | Devin CLI (Cognition) | `devin --permission-mode dangerous --respect-workspace-trust=false` | Interactive sign-in inside the sandbox on first run; the reusable credential is then kept on the host | `devin-docker` |
| `docker-agent` | Docker Agent (Docker) | `docker-agent run --yolo` | One secret per provider: `openai`, `anthropic`, `google`, `xai`, `nebius`, `mistral`, `openrouter` | `docker-agent` |
| `droid` | Droid (Factory) | `droid` (no implicit flags) | Factory account; secret `droid`, or an OAuth prompt inside the sandbox on first run (no ahead-of-time OAuth) | `droid-docker` |
| `kiro` | Kiro CLI | `kiro-cli chat --trust-all-tools` | Device-flow login inside the sandbox; the login state stays inside the sandbox | `kiro` |
| `opencode` | OpenCode | `opencode` (no implicit flags) | One secret per provider (`openai`, `anthropic`, `google`, `xai`, `groq`, `aws`, `openrouter`); `github` for Copilot models; Zen via a custom secret | `opencode` |
| `shell` | none | `bash -l` | None: the proxy injects whatever secrets you stored | `shell` (base image) |

> [!NOTE]
> A sign-in prompt raised **inside** the sandbox cannot be answered from a script: store an API key
> first, or sign in once interactively in that sandbox. Locally `sbx secret set --oauth` is for
> `openai` only. `sbx secret import` imports keys already exported in your shell; the interactive
> `sbx setup` (Experimental) detects agent secrets on the host and is described only in its
> `--help`.

> [!WARNING]
> Since 0.55.0 the proxy injects credentials only into **HTTPS** requests to external endpoints; a
> plain-HTTP endpoint gets none (daemon-managed internal services and the local model server
> excepted), and managed OAuth token exchanges over HTTP are rejected with 403.

## Rules common to every agent

- **Mountless sandbox.** `sbx create --name <name> <agent>` with no path creates one (requires sbx
  >= 0.42.0) whose agent starts in `/home/agent/workspace`; attach later with
  `sbx run --name <name>`.
- **User-level configuration is not imported.** `~/.claude`, `~/.codex`, `~/.cursor` and the like
  stay on the host; only project-level configuration in the working directory is available. Keep it
  in the project, never symlinked to host paths, which a sandboxed agent cannot follow. Shared
  skills are the exception.
- **Models.** `sbx run --model` (Experimental) exists for `claude`, `codex` and `opencode` only
  after `sbx settings set platform.allowExperimentalFeatures true` and
  `sbx settings set feature.model true`, which is why a default `sbx run --help` does not list it
  ([configuration.md](configuration.md)).

### Forward a prompt without losing the defaults

With nothing after `--`, the agent runs its default startup command. A flag first (begins with `-`)
keeps the defaults and appends your arguments. A prompt or subcommand first **replaces** the default
command arguments (`CMD`) but keeps the image entrypoint arguments (`ENTRYPOINT`); requires sbx >=
0.53.0. Full rules: [cli.md](cli.md). Only the Kiro page says which part of its startup command is
the image `ENTRYPOINT`; for the others, assume the listed command is the replaceable default. To run
another subcommand without the defaults, call the agent directly in a running sandbox:
`sbx exec -it <sandbox-name> <agent> <subcommand>`.

| Agent | Flag first | Prompt or subcommand first |
| --- | --- | --- |
| `claude`, `codex`, `copilot`, `cursor` | bypass flag kept: `sbx run copilot -- -p "review this PR"` runs `copilot --yolo -p "review this PR"` | bypass flag dropped; lead with it: `sbx run codex -- --dangerously-bypass-approvals-and-sandbox "fix the build"` |
| `kiro` | appended | `chat --trust-all-tools` is the `ENTRYPOINT` and is always kept: pass the prompt without `chat` |
| `shell` | appended after `-l`: `sbx run shell -- -c "echo hi"` runs `bash -l -c "echo hi"` | a bare word replaces `-l` |
| `droid`, `opencode` | passed through | passed through |
| `devin`, `docker-agent` | no example in the docs; the general rule applies | same |

## Claude Code

`sbx run claude ~/my-project`, or
`sbx run --name my-sandbox claude -- "Add error handling to the login function"`. A prompt can come
from a file: `-- "$(cat prompt.txt)"`.

- **Remote Control.** `claude.remoteControl` (default `false`) gates `/remote-control`:
  `sbx settings set claude.remoteControl true`. Credentials stay on the host; remotely supplied
  environment variables and MCP configuration never enter the sandbox.
- **Claude in Chrome** (0.53.0) lets the agent use your host browser's tabs:
  `sbx settings set claude.chrome true`, then `sbx run --name <sandbox-name> -- --chrome` (the docs'
  form; valid once that named sandbox exists). It needs the Claude in Chrome extension in the host
  browser, signed in with the **same account** as Claude Code's subscription OAuth; an API key alone
  is not enough. `sbx settings set claude.chrome false` blocks new connections without recreating
  sandboxes, but does not end an established one.
- **Agents view** (parallel background sessions): `sbx run --clone claude . -- agents`, or
  `sbx run --clone claude . -- --dangerously-skip-permissions agents` for bypass mode. Each session
  needs its own worktree or clone (`--clone` does not create them). Review from the host:
  `git fetch sandbox-<sandbox-name>`, then `git diff main..sandbox-<sandbox-name>/<branch>`
  ([workflows.md](workflows.md)).
- **Conversations across `sbx rm`.** Create with the session mixin (Experimental)
  `--kit sbx/claude-sessions:1.0.0` every time: sessions live in host directories managed by Docker
  Sandboxes, mounted at `/home/agent/claude-history` ([kits.md](kits.md)).

## Codex

`sbx run codex ~/my-project`. With no OpenAI credential stored, `sbx run codex` prompts you to
authenticate **on the host** before the sandbox launches; `sbx secret set openai --oauth` does it
ahead of time. To keep bypass mode with a prompt, put the flag first:
`sbx run --name <sandbox-name> -- --dangerously-bypass-approvals-and-sandbox "fix the build"`.
Conversations survive `sbx rm` only with the mixin `--kit sbx/codex-sessions:1.0.0` at every
creation (mounted at `/home/agent/codex-history`).

## Copilot

`sbx run copilot ~/my-project`. Needs a GitHub token with Copilot access:
`sbx secret set github --command 'gh auth token'` resolves it on the host from an authenticated
GitHub CLI whenever the proxy needs it. The template trusts the workspace directory, so Copilot does
not re-ask for workspace files.

## Cursor

`sbx run cursor ~/my-project`. API key: `sbx secret set cursor`. Without one, Cursor prompts you to
sign in on first run; the proxy intercepts the token exchange with `api2.cursor.sh/auth/poll`, so
the credential stays on the host. Cursor reads `AGENTS.md` from the workspace. The image routes
agent traffic through the host proxy and keeps authentication state across restarts.

## Devin

`sbx run devin ~/my-project`. On first run Devin asks you to sign in interactively inside the
sandbox; afterwards Docker Sandboxes keeps the reusable credential on the host and supplies it to
later Devin sandboxes through the proxy. Devin reads `AGENTS.md` and uses the shared skills store.
No ahead-of-time sign-in and no argument-forwarding example are documented.

## Docker Agent

`sbx run docker-agent ~/my-project`. Docker's own multi-provider agent: it routes each request to a
provider whose stored key it finds (table above). Use it when you bring provider API keys and want
an agent without a vendor-specific CLI or subscription; use `shell` for no agent at all. The docs
give no argument-forwarding example for it.

## Droid

`sbx run droid ~/my-project`; everything after `--` goes straight through, for example
`sbx run droid -- exec "fix the build"`. Droid needs a Factory account: you authenticate to Factory,
which manages model access. The image runs without approval prompts and keeps authentication state
across restarts.

## Kiro

`sbx run kiro ~/my-project`. The image stores `chat --trust-all-tools` in its `ENTRYPOINT`, so the
prefix survives any forwarded arguments: `sbx run kiro -- "explain this project"` runs
`kiro-cli chat --trust-all-tools "explain this project"`. On first run Kiro prints a URL and a
verification code: open the URL in a browser, enter the code, finish there, and Kiro continues. To
log in again, or to run another subcommand without the chat defaults, call `kiro-cli` directly in a
running sandbox: `sbx exec -it <sandbox-name> kiro-cli login --use-device-flow`.

> [!WARNING]
> Kiro is the one agent whose login state lives **inside** the sandbox, in
> `~/.local/share/kiro-cli/data.sqlite3`. It survives restarts but is deleted with the sandbox:
> expect a new login after `sbx rm`.

## OpenCode

`sbx run opencode ~/my-project`. Arguments pass straight through
(`sbx run --name <sandbox-name> -- -s <session-id>`). The TUI offers the providers whose credentials
it detects (table above) and lets you switch mid-session. For GitHub Copilot models, store a
`github` credential for an account with Copilot access: the Copilot provider is configured at
startup, with no separate device login.

> [!NOTE]
> The docs' provider list includes `aws`, but the local service list in `sbx secret set --help` at
> v0.55.0 has no `aws` (only the `--cloud` list does). Check `sbx secret set --help` first.

OpenCode Zen is not a built-in service: store the key as a custom secret and allow the host. The
sandbox gets a placeholder that the proxy replaces on requests to `opencode.ai`; recreate existing
OpenCode sandboxes after adding the secret.

```console
$ printf '%s' "$OPENCODE_API_KEY" | sbx secret set-custom --host opencode.ai \
    --env OPENCODE_API_KEY --value-stdin
$ sbx policy allow network opencode.ai:443
```

## Shell

`sbx run shell ~/my-project` opens a Bash login shell with no agent binary installed: use it to
install and configure an agent by hand, to test a custom agent, or to inspect an environment; for a
repeatable setup, build a kit instead ([kits.md](kits.md)). A one-off command goes after `--`:
`sbx run shell -- -c "echo 'Hello from sandbox'"`.

Store credentials first (`sbx secret set anthropic`, `sbx secret set openai`): the proxy injects
them into whatever you run, so a manually installed agent needs no real key inside the VM; one that
insists on an environment variable at startup accepts a placeholder such as `proxy-managed`.

## Shared skills and MCP per agent

Shared skills are **(Experimental)**: one store on the host, mounted read-only into new sandboxes of
the agents `sbx skills import` supports: Claude Code (`~/.claude/skills`), Codex and Devin
(`~/.agents/skills`), OpenCode (`~/.config/opencode/skills`), Copilot (`~/.copilot/skills`), Cursor
(`~/.cursor/skills`) and Droid (`~/.factory/skills`). Inside the sandbox each lands at
`/home/agent/` followed by the same path. Kiro, Docker Agent and `shell` are not listed: the docs do
not say that they mount the store. Commands and the write-sharing risk:
[workflows.md](workflows.md).

The mode (`--skills off|readonly|readwrite`, default `readonly` or the `skills.defaultMode` setting)
is fixed at sandbox creation; to change it, remove and recreate the sandbox. A skill added to the
store reaches a running sandbox only at its next start.

The MCP gateway at startup is documented for Claude Code, Codex, Devin, Kiro and OpenCode only:
register servers on the host and expose them at creation, for example
`sbx run claude --name mcp-demo --static-mcp notion` ([mcp-gateway.md](mcp-gateway.md)).
`sbx inspect` shows a sandbox's MCP mode and connected servers.

## Connect editors and apps over SSH

Any tool that develops remotely over SSH can use a local sandbox: each is reachable as `<name>.sbx`.
Cloud sandboxes use a different SSH setup and address ([Cloud differences](#cloud-differences)).

> [!NOTE]
> Connecting over SSH does not give the sandbox a model credential. Store it in Docker Sandboxes, or
> complete the agent's sign-in, before running an agent through an editor or app.

### Set up, refresh, and remove SSH access

Prerequisites: `sbx` installed and signed in; an SSH client (OpenSSH ships with macOS and most
Linux; on Windows install the OpenSSH client); the tool with its remote-over-SSH support.

```console
$ sbx setup ssh
$ sbx create --name demo shell .
$ sbx ls
$ ssh demo.sbx
```

`sbx setup ssh` is **(Experimental)**: it starts the daemon if needed and writes the SSH client
configuration on the host. It is idempotent; rerun it after upgrading the CLI (0.54.0 hardened the
generated block, so that upgrade requires it). Create the sandbox before connecting by name: a
sandbox made with `sbx create` stops when the command exits, and connecting to a stopped sandbox
starts it. `sbx setup ssh remove` (alias `rm`, since 0.53.0) removes the SSH config and the app
connections below; sandboxes stay as they were.

### What runs on the host and what runs in the sandbox

| Piece | Runs | Installed or written by |
| --- | --- | --- |
| `sbx` CLI and daemon | host | you |
| Managed SSH config and `sbx_known_hosts` | host: `~/.ssh/config` (macOS, Linux) or `%USERPROFILE%\.ssh\config` (Windows), and `~/.ssh/sbx_known_hosts` | `sbx setup ssh` |
| `sbx ssh proxy`, `sbx ssh known-hosts` | host, invoked by the SSH client (internal commands, absent from the CLI help) | the generated config |
| Model credential values | host; the proxy injects them | `sbx secret` |
| VS Code server, Cursor editor server, Orca relay, T3 server | sandbox | first connection (the `t3code` kit can pre-install the T3 server at creation) |
| The coding agent (Claude Code, Codex, …) | sandbox | the agent's template |
| No SSH daemon anywhere: SSH terminates at the sandbox daemon | — | — |

How connections work, all on the host side:

- The managed block sits between `# >>> docker sandboxes (managed) >>>` and
  `# <<< docker sandboxes (managed) <<<` in your SSH config, pulled in through an `Include`. Never
  edit it by hand; regenerate it with `sbx setup ssh`.
- `Match originalhost "*.sbx,!*'*"` matches sandbox hostnames **as typed on the command line**. Type
  the name (`demo.sbx`) when configuring a tool: host pickers that list `Host` entries do not show
  these rules.
- `User _default_user_` makes the daemon use the sandbox image's default user, so your host username
  is never sent. Any other username is used literally as an in-sandbox user.
- No key and no port: a `ProxyCommand` relays the stream to the daemon over its local socket (Unix
  domain socket on macOS and Linux, named pipe on Windows). The daemon accepts only while you have
  an active Docker login and verifies the host key on every connection. Client environment variables
  are not forwarded.
- An editor's folder picker may open at `/home/agent` instead of the sandbox workspace, so pick the
  workspace folder explicitly. A mounted workspace keeps its host path inside the sandbox unless you
  gave it a mount target; mountless Docker templates use `/home/agent/workspace`.

> [!WARNING]
> SSH local port forwarding reaches only loopback addresses inside the sandbox (`localhost`,
> `127.0.0.0/8`, `::1`), but the SSH client chooses the host bind address: `127.0.0.1` or `::1`
> keeps the forwarded service host-only, and another address can expose it to other machines,
> subject to the host firewall.

### SSH settings keys

Host settings (`sbx settings set <key> <value>`, see [configuration.md](configuration.md)). They do
not alter the managed SSH config, which has no settings of its own. Restart the daemon after
changing any of them: `sbx daemon restart`.

| Key | Default | Effect |
| --- | --- | --- |
| `ssh.agentForwardingEnabled` | `true` | `false` stops sandboxes from asking your host SSH agent for signatures (Git over SSH, commit signing). Private keys always stay on the host. |
| `ssh.agentSocketPath` | empty | A fixed host agent socket for every sandbox, for example a password manager's. Empty uses each client's `SSH_AUTH_SOCK`; on Windows, the `\\.\pipe\openssh-ssh-agent` pipe when that is unset too. |
| `ssh.autoCreate`, `ssh.defaultAgent`, `ssh.defaultTemplate`, `ssh.workspaceRoot` | not documented | Named only as the v0.55.0 replacements for the `DOCKER_SANDBOXES_SSH_AUTO_CREATE`, `…_SSH_DEFAULT_AGENT`, `…_SSH_DEFAULT_TEMPLATE` and `…_SSH_WORKSPACE_ROOT` variables, which v0.55.0 no longer reads. Inspect with `sbx settings ls`. |

### Desktop app connections created on first use

On macOS and Windows (requires sbx >= 0.48.0), `sbx setup ssh --auto-create` adds a ready-made
connection to ChatGPT and Claude Desktop; launch each installed app once, quit the apps, then run
it. Each connection creates its own sandbox, with standard resource defaults, on first use:

| App | Connection name | SSH hostname | Sandbox created |
| --- | --- | --- | --- |
| ChatGPT | Docker Sandbox (Codex) | `codex.sbx` | `ssh-codex` |
| Claude Desktop | Docker Sandbox (Claude) | `claude.sbx` | `ssh-claude` |

Reopen the app and pick the connection; later connections reuse that sandbox, starting it if
stopped. If setup reports an app is running, quit it and rerun. `sbx setup ssh --help` also mentions
an `ssh <name>.sbx-<app>` form for named app instances; the docs describe only `codex.sbx` and
`claude.sbx`.

> [!NOTE]
> These sandboxes mount no host workspace: clone the project inside; changes stay there until you
> push or copy them out. `sbx rm ssh-codex` leaves the connection in place, and the next connection
> creates a replacement sandbox without the deleted files.

## Integrations

Every integration starts the same way: `sbx setup ssh`, a sandbox that exists, and a successful
`ssh demo.sbx`. For plain editing any sandbox will do (the docs' example is
`sbx create --name demo shell .`); to run a coding agent from the tool, create the sandbox with that
agent so its binary is present. The first connection installs the tool's server or relay inside the
sandbox, so it takes a moment.

| Tool | What it gives | Prerequisites | Connect |
| --- | --- | --- | --- |
| VS Code | A window whose files, terminals and extensions run in the sandbox | Remote - SSH extension (`ms-vscode-remote.remote-ssh`) | Command Palette → **Remote-SSH: Connect to Host...** → type `demo.sbx` → pick the workspace folder |
| Cursor (editor) | Same as VS Code, which it is built on; not the `cursor` agent | Cursor's Remote - SSH support | Same steps: **Remote-SSH: Connect to Host** → `<name>.sbx` → pick the workspace folder |
| Claude Desktop | Claude Code running in the sandbox | Claude credentials; a `claude` sandbox (`sbx create --name demo claude .`), whose template sets up credential injection and network access; Git on Windows | Environment drop-down → **+ Add SSH connection** → a name, **SSH Host** `demo.sbx`; leave **SSH Port** and **Identity File** empty → pick the workspace folder |
| ChatGPT | Codex running in the sandbox | Codex credentials; a `codex` sandbox (`sbx create --name demo codex .`), because the remote server needs the `codex` command | **Settings > Connections** → add an SSH connection manually, host `demo.sbx` → pick the workspace folder as the remote project |
| Orca | Several agents in parallel, one git worktree each; no dedicated integration, it installs a small relay in the sandbox | A sandbox created with the agent you drive (`sbx create --name demo claude .`), because Orca only offers agents installed on the host it connects to | **Settings → SSH → Add Target**: host `demo.sbx`, username `_default_user_`, default port, no identity file → **Test** → **Save**; then pick the sandbox under **Run on** |
| T3 Code | The app driving coding agents in the sandbox through a T3 server that tunnels back; no dedicated integration | `libatomic1` and Node.js 18 or later in the sandbox (Docker templates ship both); the `t3code` kit pre-installs the server | Add an SSH environment with host `demo.sbx`, then a project on it with the workspace folder as directory |

Fixes and known failures:

- VS Code: a reconnect loop on macOS needs `"remote.SSH.useLocalServer": false` in VS Code user
  settings. A `KnownHostsCommand` error or `Host key verification failed` means VS Code may have
  left duplicate or malformed managed blocks: delete every block between the two separator comments,
  rerun `sbx setup ssh`.
- ChatGPT: select **Full access** in the permissions menu **of the remote chat** to stop Codex
  approval prompts; enabling it under **Settings > General** only adds the mode to the menu. If
  prompts persist, update the app and restart the task.
- Orca: remote terminals need `node-pty`, prebuilt for macOS and Windows only; a Linux sandbox
  compiles it and needs a C++ compiler (Docker templates include one). Without one, files, git and
  the editor work but terminals do not start: `sbx exec <sandbox> -- sudo apt-get update`, then
  `sbx exec <sandbox> -- sudo DEBIAN_FRONTEND=noninteractive apt-get install -y build-essential`.
- T3 Code: to pre-install the server, `sbx run claude --kit docker.io/sbx/t3code-kit:latest`.
  `Could not prepare the SSH environment … Remote T3 server did not become ready on 127.0.0.1:3773`
  means a missing `libatomic1` (install finishes, binary fails with
  `libatomic.so.1: cannot open shared object file`) or a full disk (`ENOSPC`;
  `sbx exec <sandbox> -- df -h /`); both can occur at once, and the `npm WARN EBADENGINE` lines are
  unrelated.
- T3 Code: `turn/setPermissionMode failed` on a new thread comes from a managed Claude Code policy
  on the **host** that disables `bypassPermissions`, which T3 Code's default Full access maps to.
  Switch T3 Code to Supervised, Auto-accept edits or Auto and start a new thread; a
  sandbox-connected thread is not subject to the host policy.

> [!WARNING]
> Claude Desktop can write Anthropic credentials directly into the sandbox during an OAuth refresh;
> requests then use them instead of proxy injection, so the credentials are exposed inside the
> sandbox. Its connection also drops when the Anthropic token is refreshed: the documented
> workaround is `sbx run --name <sandbox-name>` from the host. On Windows it needs Git: on
> `ProxyCommand error: spawn sh ENOENT`, install Git for Windows and make `where.exe sh` find
> `sh.exe` (add the Git `bin` directory to the user `Path`).

## Cloud differences

- Credentials are separate: `sbx --cloud secret set <service>`; the local store is invisible to
  cloud sandboxes. Claude Code: Anthropic API key. Codex: OpenAI API key or account-scoped OAuth
  (`sbx --cloud secret set openai --oauth`). Droid: API key only. `--model` is not supported.
- SSH: `sbx --cloud setup ssh` writes a `sbx_cloud` alias instead (`ssh sbx_ID@sbx_cloud`).

> [!NOTE]
> An agent's interactive sign-in inside a cloud sandbox writes credentials into its filesystem,
> which then travel with templates and `sbx move` snapshots. Sign out and remove them before
> capturing or moving the sandbox.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when
the installed version differs.

- Agents (index, plus one page per agent under it: `claude-code`, `codex`, `copilot`, `cursor`,
  `devin`, `docker-agent`, `droid`, `kiro`, `opencode`, `shell`) —
  https://docs.docker.com/ai/sandboxes/agents/
- Integrations (index, plus one page per tool under it: `vscode`, `cursor`, `claude-desktop`,
  `chatgpt`, `orca`, `t3-code`) — https://docs.docker.com/ai/sandboxes/integrations/
- Usage (arguments, workspaces) — https://docs.docker.com/ai/sandboxes/usage/
- Credentials — https://docs.docker.com/ai/sandboxes/configuration/credentials/
- Settings — https://docs.docker.com/ai/sandboxes/configuration/settings/
- Models — https://docs.docker.com/ai/sandboxes/configuration/models/
- Shared agent skills — https://docs.docker.com/ai/sandboxes/workflows/agent-skills/
- MCP gateway — https://docs.docker.com/ai/sandboxes/mcp-gateway/
- Cloud credentials — https://docs.docker.com/ai/sandboxes/cloud/credentials/
- Kits (session mixins) — https://docs.docker.com/ai/sandboxes/customize/use-kits/
- FAQ — https://docs.docker.com/ai/sandboxes/faq/
- Release notes — https://docs.docker.com/ai/sandboxes/release-notes/
