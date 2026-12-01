# Local sandbox lifecycle with `sbx`

Read this for any `sbx` command on local sandboxes: installing, starting an agent, reconnecting, passing
arguments, choosing and mounting workspaces, running commands, copying files, publishing ports, templates,
stopping and removing, and scripted use. Cloud sandboxes add a global `--cloud` flag and behave differently:
see [cloud.md](cloud.md).

## Contents

- [Before the first run](#before-the-first-run) — install, prerequisites, sign-in, preset
- [Commands at a glance](#commands-at-a-glance)
- [Start an agent: `sbx run`](#start-an-agent-sbx-run) — naming, reconnecting, detaching, throwaway runs
- [Create-time flags versus session flags](#create-time-flags-versus-session-flags) — what a re-attach ignores
- [Pass arguments to the agent](#pass-arguments-to-the-agent) — the `--` separator
- [Choose a workspace](#choose-a-workspace) — direct, mountless, several, clone mode
- [Set environment variables](#set-environment-variables) — `-e`, `--env-file`, persistence
- [Run commands and open a shell: `sbx exec`](#run-commands-and-open-a-shell-sbx-exec)
- [Copy files: `sbx cp`](#copy-files-sbx-cp)
- [Publish ports](#publish-ports)
- [Save, load and prune templates](#save-load-and-prune-templates)
- [Stop, remove, prune, reset](#stop-remove-prune-reset)
- [Resources](#resources) — CPUs, memory, page size, disk
- [Interactive dashboard](#interactive-dashboard)
- [Scripted use](#scripted-use) — structured output, exit codes, confirmations
- [Changes in v0.48.0 that break older scripts](#changes-in-v0480-that-break-older-scripts)
- [Command map](#command-map) — every top-level command in v0.55.0

## Before the first run

`sbx` does not need Docker Desktop or Docker Engine on the host.

| Platform | Install | For local sandboxes |
| --- | --- | --- |
| macOS 14+ (Apple silicon) | `brew trust docker/tap` then `brew install docker/tap/sbx` | Nothing more |
| Windows 11 (Intel or AMD 64-bit) | `winget install -h Docker.sbx` (per user, no admin) or the machine-wide MSI from the releases page | Windows Hypervisor Platform, from an elevated PowerShell: `Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All` |
| Ubuntu 24.04+ | `curl -fsSL https://get.docker.com \| sudo SBX=1 sh` (Engine and `sbx`), or `REPO_ONLY=1` then `sudo apt install docker-sbx` | KVM (`lsmod \| grep kvm`) and the user in the `kvm` group |

Ubuntu derivatives are not supported by the convenience script. Local sandboxes inside a VM need nested
virtualization.

Then:

```console
$ sbx login                                   # browser OAuth; personal access token for scripts
$ sbx policy init balanced                    # or pick a preset at the first run
$ sbx run --name my-sandbox claude
```

Configure the agent's authentication first (see [credentials.md](credentials.md)). The first run pulls the
agent image and takes longer; later runs start in seconds.

Before touching anything, five read-only commands tell you where you stand: `sbx version`,
`sbx diagnose` (checks with suggested fixes), `sbx ls`, `sbx policy ls`, `sbx secret ls`.

## Commands at a glance

| Command | Purpose |
| --- | --- |
| `sbx run` | Create a sandbox and attach to the agent; re-attach to an existing one by name |
| `sbx create` | Create without attaching; the sandbox stops when no session keeps it running |
| `sbx exec` | Run a command inside a running sandbox |
| `sbx cp` | Copy files between host and sandbox |
| `sbx port ls/publish/unpublish` | Manage published ports |
| `sbx ls`, `sbx inspect` | List sandboxes, show details of one |
| `sbx stop`, `sbx rm`, `sbx prune` | Pause, delete, delete all stopped |
| `sbx template save/load/ls/rm/prune` | Reusable images of a sandbox filesystem |
| `sbx df`, `sbx diagnose`, `sbx daemon`, `sbx reset` | Disk usage, diagnostics, daemon, full reset |

`policy`, `secret`, `settings`, `mcp`, `kit`, `skills` and `env` have their own reference files; see the
[command map](#command-map) for the rest.

## Start an agent: `sbx run`

```console
$ sbx run [flags] [AGENT|SANDBOX_KIT] [PATH...] [-- AGENT_ARGS...]
$ cd ~/my-project
$ sbx run --name my-sandbox claude
$ sbx ls
SANDBOX      AGENT    STATUS      PORTS   WORKSPACE      CREATED
my-sandbox   claude   ● running           ~/my-project   2m
```

Without a path, the current directory is mounted read-write into the sandbox. The supported agents are
listed in [agents.md](agents.md).

Sandboxes persist after the agent exits. `sbx run` re-attaches to the existing sandbox when the primary
workspace path is the same, or when you pass its name:

```console
$ sbx run claude ~/my-project         # creates the sandbox, then re-attaches on later runs
$ sbx run --name my-project           # re-attaches from any directory
$ sbx run claude --name my-project    # same, and checks the agent matches
$ sbx run claude --name feature ~/my-project   # several sandboxes on one repository:
$ sbx run claude --name spike ~/my-project     # distinct names
```

Names default to `<agent>-<workdir>` and accept 2–63 ASCII letters, numbers, hyphens or periods, each
dot-separated part starting and ending with a letter or number. `default` is reserved, and so are Windows
device names such as `con`.

Create first, attach later:

```console
$ sbx create --name my-project claude .
$ sbx run --name my-project
```

Variations:

- `sbx run -d` (or `--detach`) starts the sandbox, prints its ID and returns without an agent session. The
  sandbox keeps running until `sbx stop` or `sbx rm`; use it to serve an application on a published port.
  Running `sbx run -d --name <name>` against an existing sandbox switches it to detached mode permanently.
- `sbx run --rm claude` is a throwaway session: the sandbox is removed when the agent exits, whatever the
  exit path, and `sbx run` returns the agent's exit status. It cannot be combined with `--detach` or
  `--detach-keys`.
- To restart a stopped sandbox, run `sbx run --name <name>`: it starts the sandbox and attaches. There is no
  `sbx start` command in v0.55.0 (the troubleshooting page still mentions it).

## Create-time flags versus session flags

One `sbx run` either creates a sandbox or re-attaches to an existing one. These flags behave differently in
each case, which explains most "my flag was ignored" reports:

| Flag | Creating | Re-attaching |
| --- | --- | --- |
| `--clone` | Selects clone mode | No-op; the mode is fixed |
| `--publish` | Publishes the ports | Ignored; use `sbx port publish` |
| `--skills`, `--static-mcp`, `--mount`, `--page-size` | Applied | No-op |
| `--template`, `--pull` | Selected | Pull policy ignored |
| `-e`, `--env-file` | Applied and stored with the sandbox | Applied to the new session only |
| `--workdir` | Applied | Applied to the new session only |

## Pass arguments to the agent

Options before `--` configure the sandbox; everything after it goes to the agent:

```console
$ sbx run claude -- "explain this project"
$ sbx run claude -- --model sonnet
$ sbx run codex -- --dangerously-bypass-approvals-and-sandbox "fix the build"
```

With nothing after `--`, the agent runs its default startup command. When the first forwarded argument is a
flag, the defaults are kept and your arguments are added; that is why the permission flag above comes before
the prompt. When the first forwarded argument is a prompt or a subcommand, it replaces the image's default
command arguments but keeps its entrypoint arguments, so do not repeat a subcommand that the entrypoint
already includes. To run another subcommand without the startup defaults, use
`sbx exec -it <sandbox-name> <agent> <subcommand>` in a running sandbox.

## Choose a workspace

The first path is the **primary workspace**: the agent starts there, `sbx exec` runs there by default, and
the directory appears at the same absolute path inside the sandbox, so error messages and build outputs
reference paths you can find on the host.

- **Direct mount** (default): `sbx run claude` or `sbx run claude ~/my-project`. Changes are live on both
  sides.
- **Mountless**: create without a path, then attach. Note the asymmetry: `sbx create claude` is mountless,
  whereas `sbx run claude` mounts the current directory. The agent starts in the template's working directory
  (`/home/agent/workspace` for Docker-provided templates); files persist until `sbx rm`; move files with
  `sbx cp`.
- **Several workspaces**: extra paths after the primary one, read-write by default at their host path.
  Append `:ro` for reference material, or `PATH:TARGET[:ro]` to choose the sandbox path. The primary
  workspace takes no target. A target is an absolute POSIX path other than `/`, distinct per workspace, and
  not a reserved skills path, the clone directory or `/run/sandbox/source`.

  ```console
  $ sbx run claude ~/project-a ~/shared-libs:ro ~/docs:ro
  $ sbx run claude ~/project-a ~/shared-libs:/workspace/libs:ro
  ```

- **Clone mode**: `sbx run --clone claude .`, or `sbx create --clone --name my-sandbox claude .` then
  `sbx run --name my-sandbox`. The agent works in a private clone; the host repository is read-only at
  `/run/sandbox/source`; commits come back through the `sandbox-<name>` remote (see
  [workflows.md](workflows.md)). It must be a Git repository, it follows the ref checked out at creation, it
  is rejected from a Git worktree other than the main one, and `sbx rm` drops the clone.

Avoid network drives, SMB or NFS shares and cloud-synced folders as workspaces: every file operation then
crosses the network.

## Set environment variables

Requires sbx 0.39.0 or later.

```console
$ sbx run -e LOG_LEVEL=debug claude
$ export API_URL=https://api.example.com
$ sbx run -e API_URL claude                            # bare KEY copies the host value
$ sbx create --name my-project --env-file .env.sandbox claude .
$ sbx exec -e REGION=eu my-sandbox -- ./deploy.sh      # one command only
```

Precedence follows `docker run`: `-e` beats environment files, and a later file beats an earlier one. On
creation the variables are stored with the sandbox and available to the agent session; on a re-attach they
apply to that session only.

To persist a variable for future sessions of an existing sandbox, append an export to
`/etc/sandbox-persistent.sh`. `sbx exec` runs no shell, so the redirection needs `bash -c` to run inside the
sandbox instead of on the host:

```console
$ sbx exec my-sandbox bash -c "echo 'export INTERNAL_API_URL=https://api.example.com' >> /etc/sandbox-persistent.sh"
```

The file is sourced when Bash starts in the sandbox, for interactive sessions and agents alike, so a command
passed directly to `sbx exec` does not see those variables unless wrapped in `bash -c`. New values apply to
sessions started afterwards. Variables are readable by everything inside the sandbox: credentials go through
`sbx secret` (see [credentials.md](credentials.md)).

## Run commands and open a shell: `sbx exec`

```console
$ sbx exec [flags] SANDBOX COMMAND [ARG...]
$ sbx exec -it my-sandbox bash
$ sbx exec -u root my-sandbox apt-get update
$ sbx exec -w /tmp my-sandbox -- make test
$ sbx exec policy-demo -- curl -sI https://example.com
```

- No shell unless you ask for one: pipes, redirects and variable expansion need `bash -c "..."`.
- `-u` runs as another user (`root`, `name`, `uid`), `-w` picks the working directory.
- Foreground only: `-d` and `--detach` are not supported, and `--detach-keys` is rejected.
- The exit status is the command's. 125 means the command could not run (a missing sandbox, for example);
  127 means the executable is missing inside the sandbox. Read stderr before retrying.

## Copy files: `sbx cp`

```console
$ sbx cp ./config.json my-sandbox:/home/agent/workspace/
$ sbx cp my-sandbox:/home/agent/workspace/output.log ./
$ sbx cp ./src/ my-sandbox:/home/agent/workspace/src
```

One side must be `SANDBOX:PATH` with an absolute path: `sbx cp` does not resolve `.` against the sandbox's
working directory. Copying between two sandboxes is not supported. `-L` follows symbolic links.

## Publish ports

Sandboxes are network-isolated, so a server inside one is unreachable from the host until its port is
published. `8080:3000` publishes sandbox port 3000 on host port 8080.

```console
$ sbx run --publish 8080:3000 --name my-sandbox claude     # at creation
$ sbx port publish my-sandbox 8080:3000                     # on an existing sandbox
$ sbx port publish my-sandbox 3000                          # let the OS pick the host port
$ sbx port ls my-sandbox                                    # then read the assigned port
$ sbx port unpublish my-sandbox 8080:3000                   # or unpublish by sandbox port: 3000
```

- The spec is `[[HOST_IP:]HOST_PORT:]SANDBOX_PORT[/PROTOCOL]`.
- The service must listen on all interfaces inside the sandbox (`0.0.0.0` or `[::]`), not on `127.0.0.1`;
  most dev servers need a `--host 0.0.0.0` flag.
- On the host a published port binds `127.0.0.1` (IPv4) unless you name another protocol.
  `--publish [::1]:8080:3000` selects `tcp6`; `/tcp` covers both families and `/tcp6` IPv6 only, and both
  need the service to listen on IPv6.
- Publishing on a stopped sandbox starts it; it stops again shortly after the command exits unless it is
  detached or a session is attached. Mappings persist across restarts (`inactive` while stopped) and are
  re-published at start: explicit host ports are reused, OS-assigned ones change (check `sbx port ls`).
- JSON rows contain `host_ip`, `host_port`, `sandbox_port` and `protocol`; publish results carry
  `action: published` or `action: unpublished`.
- `sbx ports` is a deprecated alias of `sbx port ls`, `sbx port publish` and `sbx port unpublish` in
  v0.55.0, although some documentation pages still show `sbx ports --publish`.

## Save, load and prune templates

A template is a reusable image of a sandbox's container filesystem, handy after setting up tools
interactively. The agent kit still supplies runtime settings such as credentials and network rules. A
template is not a backup: host workspaces and the Docker store at `/var/lib/docker` are excluded.

> [!WARNING]
> `sbx template save` captures every file in the sandbox filesystem, including secrets written by hand. Use
> `sbx secret` instead so that credentials are injected at run time and never land in a template.

```console
$ sbx template save my-sandbox my-template:v1         # stops the sandbox, or asks first
$ sbx run -t my-template:v1 claude
$ sbx template ls                                     # add --all --digests for untagged images
$ sbx template rm my-template:v1                      # or an image ID prefix, or repo@sha256:<digest>
$ sbx template save my-sandbox my-template:v1 --output my-template.tar
$ sbx template load my-template.tar
$ sbx template prune --dry-run                        # then --all, --filter until=168h, --force
```

- User-level agent configuration (`/home/agent/.claude/settings.json`, `/home/agent/.claude.json`) is recreated
  at every sandbox creation and does not persist in templates.
- Running a template saved for another agent prints a warning with the suggested command.
- Templates from a registry need the **full** image reference: `sbx run --template docker.io/my-org/my-template:v1 claude`.
  `sbx` does not add `docker.io` for you. Docker Hub private images reuse the `sbx login` session; other
  registries need a registry credential (see [credentials.md](credentials.md#registry-credentials)).
- The sandbox runtime has its own image store: a locally built image goes in through
  `docker image save my-org/my-template:v1 -o my-template.tar` and `sbx template load`.
- Updating the CLI does not update agents inside existing sandboxes. Run the agent's update command inside
  the sandbox; it persists until the sandbox is removed, so save a template to reuse it.

## Stop, remove, prune, reset

```console
$ sbx stop my-sandbox                # keeps packages, images and files; restart with sbx run --name
$ sbx rm my-sandbox                  # asks for confirmation; the sandbox must be stopped
$ sbx rm --force my-sandbox          # no prompt, works on a running sandbox
$ sbx rm one two                     # or every sandbox at once: sbx rm --all --force
$ sbx prune --dry-run                # stopped sandboxes only
$ sbx prune --filter until=168h      # stopped within the last week are kept
$ sbx prune --force
$ sbx reset --preserve-secrets       # stop all VMs and delete all sandbox state
```

`sbx rm` deletes everything inside the sandbox, including a clone-mode clone (fetch or push first); host
workspace files stay. It also removes the `sandbox-<name>` remote from the host repository and the rules
scoped to the sandbox. `until` accepts a duration such as `168h`, an RFC 3339 timestamp or a Unix timestamp,
measured from the stop time. In JSON, `sbx rm`, `sbx stop`, `sbx template rm` and `sbx volume rm` return an
array of results with `action` (`removed`, `stopped`, `removing`, `stopping` or `failed`), `resource`, `name`,
optional `id` and `error`. `sbx reset` deletes the shared skills store and every secret unless
`--preserve-secrets` is given.

## Resources

- `--cpus N`: 0 (default) takes all host CPUs, at most 16 on Linux arm64.
- `--memory` / `-m`: binary units (`512m`, `8g`); minimum 512 MiB; default 50% of host memory, clamped to
  512 MiB–32 GiB; warns above 75% of host memory.
- `--page-size 4k|16k|64k`: set `4k` when a build tool on an arm64 host requires 4 KB pages. Create-time only.
- Disk, set as environment variables **before creating** the sandbox (existing disks are not resized): the
  root filesystem defaults to 20 GB (`DOCKER_SANDBOXES_ROOT_SIZE=40g`), the Docker data disk at
  `/var/lib/docker` to 10 GB (`DOCKER_SANDBOXES_DOCKER_SIZE=20g`, minimum 512 MiB), and a clone-mode
  workspace volume via `DOCKER_SANDBOXES_CLONED_WORKSPACE_SIZE=100g`.
- Direct mounts are cached by virtiofs on all platforms. If Git reports index corruption or unexpected file
  content, recreate the sandbox with `DOCKER_SANDBOXES_ENABLE_VIRTIOFS_CACHE=0`.
- `sbx df` summarises disk usage of sandbox images, containers and volumes; `--verbose` lists them.

## Interactive dashboard

Running `sbx` with no subcommand (or `sbx tui`) opens a terminal dashboard of every sandbox with live status,
CPU and memory. Keys: `c` create, `s` start or stop, `Enter` attach to the agent, `x` open a shell, `r`
remove, `tab` switch to the network panel, `?` all shortcuts. Enter accepts a default, Ctrl-D cancels. Never
call it from a script.

## Scripted use

- `--format json` or `--format yaml` give stable output on commands that support them; `--json` is an alias.
  `--format`, `--json` and `--quiet` (`-q`) are mutually exclusive. Results go to stdout; errors, warnings and
  progress go to stderr. Field names are `snake_case`.
- `-q` prints bare identifiers: `sbx ls -q` (names), `sbx policy ls -q` (rule IDs), `sbx settings ls -q`
  (keys), `sbx policy approval ls -q` (approval IDs).
- `sbx run --no-progress` (also on `create` and `exec`) suppresses creation progress and automatic start
  messages; warnings, errors and results still appear.
- Confirmations need a terminal: piping `echo y` does not confirm anything. Use `--force` where the command
  has it, `--yes` (`-y`) for `sbx logout` and `sbx kit builder history rm`. A command that needs a
  confirmation exits with status 1 when stdin is not a terminal: treat it as incomplete.
- Create workspace directories before `sbx create` or `sbx run`: without a terminal they fail on a missing
  directory.
- Check before you remove: `sbx mcp rm` and `sbx secret rm` fail when nothing matches, even with `--force`.
- `sbx diagnose --format json` gives each check a stable `id`; match on `id`, not on `name`.

```console
$ sbx ls --json | jq -r '.[].name'
$ sbx prune --dry-run --format yaml
```

Exit statuses to branch on: `sbx exec` returns the command's (125 could not run, 127 missing executable);
`sbx run --rm` returns the agent's; `sbx policy check network` returns 1 when denied.

## Changes in v0.48.0 that break older scripts

| Command | Previous | Since v0.48.0 |
| --- | --- | --- |
| `sbx run`, `sbx env run` | `--detached` | `--detach` or `-d` |
| `sbx env create`, `sbx env run` | `--auto-approve`, `-y` | `--force` or `-f` |
| `sbx create` | `--quiet`, `-q` | `--no-progress` (still prints the creation summary) |
| `sbx template save` | `-d` for a description | `--description` |
| `sbx diagnose` | `--output`, `-o` | `--format table`, `json`, `yaml` or `github-issue` |
| `sbx policy log` | `--quiet`, `-q` | Removed |

JSON shapes changed at the same time: `sbx ls` is a plain sandbox array (drop the `.sandboxes` wrapper),
`sbx template ls` an image array, local `sbx mcp ls` a server array with a `gateway` field per row, and
cloud volume fields are `snake_case`. `sbx settings list` remains an alias of `sbx settings ls`; `sbx mcp add`
takes `--skip-auth` (the old `--skip_auth` is deprecated), and the `--global` flag of secret commands is
deprecated (it is the default).

## Command map

Top-level commands of `sbx` v0.55.0. `*` marks cloud-only verbs (use with the global `--cloud` flag placed
before the verb).

| Group | Commands |
| --- | --- |
| Sandboxes | `attach`*, `cp`, `create`, `exec`, `inspect`, `ls`, `move`, `port` (`ls`, `publish`, `unpublish`), `prune`, `rm`, `run`, `stop`, `ttl`* |
| Management | `daemon` (`logs`, `restart`, `start`, `status`, `stop`, `log-level set`), `df`, `diagnose`, `mcp`, `policy`, `reset`, `schedule`*, `secret`, `settings`, `template`, `tui`, `volume`* |
| Experimental | `env` (`create`, `exec`, `plan`, `rm`, `run`), `kit`, `setup` (`ssh`), `skills` |
| Other | `completion`, `help`, `login`, `logout`, `version` |

Hidden: `sbx events` (daemon event stream, `--json` for newline-delimited JSON), the deprecated `sbx ports`,
and the aliases `list`, `remove`, `delete`.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0), cross-checked against the help
text of the installed CLI. Fetch the live page when the installed version differs.

- Install — https://docs.docker.com/ai/sandboxes/install/
- Get started locally — https://docs.docker.com/ai/sandboxes/get-started/
- Usage — https://docs.docker.com/ai/sandboxes/usage/
- CI and headless use — https://docs.docker.com/ai/sandboxes/workflows/automation/
- Local services — https://docs.docker.com/ai/sandboxes/workflows/development/
- Architecture — https://docs.docker.com/ai/sandboxes/architecture/
- CLI reference — https://docs.docker.com/reference/cli/sbx/
