# Configuration: settings, environment files, models, GPU, mirror, proxy

Read this when a task goes beyond the bare `sbx run`: changing a host-wide default with
`sbx settings`, declaring a project in `sbxenv.yaml`, pointing an agent at a local or custom model,
passing a GPU through, routing image pulls through a registry mirror, or placing sandboxes behind a
corporate proxy. It covers **local** sandboxes; cloud differences are flagged. Secrets are in
[credentials.md](credentials.md); `sbx run` and `sbx create` flags are in [cli.md](cli.md).

## Contents

- [Settings: read, change, precedence](#settings-read-change-precedence) — `sbx settings` verbs,
  where a value comes from
- [Settings keys by group](#settings-keys-by-group) — every documented key, default and consequence
- [Migrate retired environment variables](#migrate-retired-environment-variables-to-settings) — the
  v0.55.0 change
- [The environment file](#the-environment-file) — `sbxenv.yaml` schema, discovery, `sbx env` verbs,
  plan approval
- [Model providers](#model-providers) — `--model`, `--provider`, `model.providers`, API keys
- [GPU passthrough](#gpu-passthrough) — an NVIDIA GPU on x86_64 Linux only
- [Registry mirror](#registry-mirror) — route Docker Hub pulls through your own registry
- [Upstream proxy](#upstream-proxy) — system proxy default, URL/PAC/SOCKS5, scopes, exclusions

## Settings: read, change, precedence

Settings apply to every local sandbox on the host; an [environment file](#the-environment-file)
configures one project. The verbs talk to the local daemon, starting it if necessary. Overrides
persist across CLI invocations and daemon restarts.

```console
$ sbx settings ls                    # value, type, SOURCE, RESTART, description (truncated)
$ sbx settings ls --no-trunc         # full text, one setting per block
$ sbx settings ls --json             # records with default and environment variable name
$ sbx settings ls -q                 # keys only
$ sbx settings get clipboard.imagePaste          # effective value only
$ sbx settings get clipboard.imagePaste --json   # full record: source, type, default
$ sbx settings get proxy.daemon --format yaml
$ sbx settings set clipboard.imagePaste true
$ sbx settings set kit.allowedSources '["docker.io/","github.com/myorg/"]'
$ sbx settings unset clipboard.imagePaste
```

- `ls` (alias `list`): `--json` and `--no-trunc` are mutually exclusive. `set` parses VALUE as
  `bool`, `int`, `float`, `string` or `json` per the key's type; quote JSON for the shell. A JSON
  array or object **replaces the whole value**, so keep the entries you still want. Setting the
  built-in default removes the override.

> [!NOTE]
> A `settings` command may start the daemon. With `model.server.enabled false` the model service can
> start, and begin its runtime download, before the restart that disables it.

### Where a value comes from

First available wins: (1) the key's environment variable, if it has one, read from the daemon's
environment at daemon start; (2) a user override written with `sbx settings set`; (3) the built-in
default. The `SOURCE` column of `sbx settings ls` shows the winner as `envvar`, `override` or
`default`. When a variable wins, `set` still stores the override and reports why the effective value
did not change; `unset` removes only the override, never the variable.

Administrator policy is a constraint beside this list: `set` rejects a conflicting value and `unset`
leaves the policy in force. The CLI help also mentions a "remote default"; the settings page does
not rank it, so trust `SOURCE`. Where overrides are stored on disk is not documented: use the verbs,
there is no settings file to edit.

### When a change takes effect

Most changes apply within about five seconds. Keys marked `yes` in the `RESTART` column need
`sbx daemon restart` for existing daemon-side consumers; `set` and `unset` print a reminder.
Create-time keys (image variant, disk size, FUSE, skills mode) never update existing sandboxes.
Proxy keys follow [their own schedule](#when-proxy-changes-take-effect).

### Environment variables that still configure the host

They configure `sbx` on the host, never variables inside a sandbox.

| Variable | Relationship | Scope |
| --- | --- | --- |
| `DOCKER_SANDBOXES_PROXY` | env form of `proxy.sandbox` | sandbox traffic only |
| `DOCKER_SANDBOXES_NO_PROXY` | env form of `no_proxy.sandbox` | sandbox traffic only |
| `DOCKER_SANDBOXES_TLS_ALLOW_NEGATIVE_SERIAL` | env form of `tls.allowNegativeSerial` | TLS |
| `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` (+ lowercase) | fallback when no `proxy`/`no_proxy` is set | both kinds |
| `SBX_NO_TELEMETRY=1` | separate opt-out; wins over any `telemetry.disabled` | CLI and daemon |
| `DOCKER_SANDBOXES_DOCKER_SIZE` | Docker data disk for one creation; setting unchanged | one creation |

The daemon inherits variables when it starts: export before the first `sbx` command, or run
`sbx daemon restart` from that shell. CLI operations that read settings locally use their own
environment on each invocation, so keep both consistent; a stored override avoids the problem.
`sbx settings ls --json` names the variable of every key that has one. Sizing variables without a
key (`DOCKER_SANDBOXES_ROOT_SIZE` for the 20 GB root filesystem,
`DOCKER_SANDBOXES_CLONED_WORKSPACE_SIZE`, `DOCKER_SANDBOXES_ENABLE_VIRTIOFS_CACHE`) are in
[troubleshooting.md](troubleshooting.md).

## Settings keys by group

Defaults are built-in values. `Applies` says when a change reaches sandboxes that already exist;
"not documented" means the settings page is silent, so read `RESTART` in `sbx settings ls`.

### Host access and Git remote

| Key | Default | Controls | Applies |
| --- | --- | --- | --- |
| `browser.enabled` | `true` | Opening URLs in your host browser | not documented |
| `clipboard.imagePaste` | `false` | Pasting host clipboard images into agents | live, running sandboxes |
| `claude.chrome` | `false` | Claude Code reaching host browser tabs | new connections |
| `claude.remoteControl` | `false` | Proxy supplying Remote Control credentials | live, running sandboxes |
| `env.rememberHostCommands` | `false` | Remember approval of env-file host commands | see plan approval |
| `mounts.allowSensitiveState` | `false` | Mounts overlapping sbx config, state, credential dirs | before create or mount |
| `sandbox.fuse` | `true` | `/dev/fuse` plus `SYS_ADMIN`, local sandboxes | create-time only |
| `ssh.agentForwardingEnabled` | `true` | Sandboxes may ask the host SSH agent to sign | daemon restart |
| `ssh.agentSocketPath` | empty | One fixed host agent socket for all sandboxes | daemon restart |
| `clone.originFromSource` | `false` | `origin` points at the read-only host repository | next sandbox start |
| `clone.legacyTcpRemote` | `false` | Git remote over a TCP port, not the daemon socket | next sandbox start |

- `browser.enabled false` also breaks in-sandbox OAuth logins that redirect to localhost.
- `clipboard.imagePaste` hands sandboxed processes your host clipboard images; text paste never
  needed it.
- `ssh.agentSocketPath "$SSH_AUTH_SOCK"` stores the path, not the variable. Empty uses each client's
  `SSH_AUTH_SOCK`; on Windows without it, the `\\.\pipe\openssh-ssh-agent` pipe.
- `clone.originFromSource`: inside the sandbox, `git fetch origin` retrieves committed host changes
  to merge or rebase; only `origin` changes and the sandbox cannot push to it.
- `clone.legacyTcpRemote` suits Git clients that ignore `uploadpack`. It is hidden from
  `sbx settings ls`; read it with `sbx settings get clone.legacyTcpRemote`.

> [!WARNING]
> `mounts.allowSensitiveState true` exposes sbx configuration, state and credential directories to
> sandboxed processes, read-only mounts and broad workspaces such as a home directory included.
> Prefer a narrower host source. Organisation filesystem policy can still block the mount, and
> `false` again does not revoke access through mounts already admitted: remove the mount or the
> sandbox.

> [!WARNING]
> `clone.legacyTcpRemote` exposes the repository and its history through an unauthenticated
> localhost Git port that other local accounts can reach.

> [!NOTE]
> With `sandbox.fuse` off, an environment file cannot turn FUSE on; cloud sandboxes have no FUSE.
> SSH forwarding keeps private keys on the host, but sandboxed processes can ask the agent to use
> them ([credentials.md](credentials.md#ssh-agent)).

### Images, storage and kits

| Key | Default | Controls | Applies |
| --- | --- | --- | --- |
| `platform.images.registryMirror` | empty | Mirror for Docker Hub template and kit pulls | pulls, immediately |
| `platform.images.useDHI` | `false` | Hardened Image variants of default agent templates | create-time only |
| `sandbox.disk.dockerVolume` | `10g` | Size of the `/var/lib/docker` disk, minimum 512 MiB | create-time only |
| `kit.allowedSources` | `["docker.io/"]` | Remote sources kits may come from | not documented |
| `kit.allowLocalKits` | `true` | Kits from local directories and ZIP files | not documented |
| `kit.requireSignature` | `false` | Reject unsigned kits and untrusted signers | at install time |
| `kit.trustedSigners` | Docker employee identities | Signers whose kit signatures you trust | at install time |
| `kit.ignoreTransparencyLog` | `false` | Keyless signatures without a public Rekor entry | at install time |

- `useDHI` only swaps default templates: `docker/sandbox-templates:claude-code-docker` becomes
  `dhi/sbx-templates:claude-code-docker`. An explicit `--template` or a custom kit image wins.
- `kit.allowedSources` prefixes match on a path-segment boundary: `github.com/myorg/` admits that
  organisation, not `github.com/myorg-other/`; `["*"]` allows any remote source. "Source not in
  allowlist" on a kit install means the publisher is missing, and `set` replaces the list.
- `kit.trustedSigners` entries are `{"identity":"…","issuer":"…"}` or
  `{"key":"/path/to/cosign.pub"}`; the default trusts `@docker.com` identities attested by Google's
  issuer. Set it first, then `kit.requireSignature true`.

> [!NOTE]
> A kit signature covers `spec.yaml` and `files/` only: it does not pin image tags or verify
> downloads made by the kit's commands. Local kits are not exempt, and ZIP kits cannot carry a
> verifiable signature, so they are rejected when signatures are required.

### Secrets, models, MCP gateway

| Key | Default | Controls | Applies |
| --- | --- | --- | --- |
| `secret.custom.defaultHeaders` | 7 auth headers | Headers that receive local custom secrets | live, no restart |
| `model.server.enabled` | `true` | Bundled `llmman` service and its runtime download | daemon restart |
| `model.providers` | not documented | Custom inference endpoints, JSON object by ID | when you use `--model` |
| `mcp.forceLocalGateway` | `false` | Local MCP gateway instead of the SaaS gateway | daemon restart |

- `secret.custom.defaultHeaders` defaults to `Authorization`, `X-Api-Key`, `Api-Key`,
  `X-Auth-Token`, `Private-Token`, `X-Goog-Api-Key`, `DD-API-KEY`. `[]` requires explicit
  `sbx secret set-custom --header` bindings; if the setting is unreadable or invalid, dependent
  secrets are not substituted ([credentials.md](credentials.md#custom-secrets-experimental)).
- `mcp.forceLocalGateway` does not override a gateway chosen by organisation governance
  ([mcp-gateway.md](mcp-gateway.md)).

### Logging, telemetry, diagnostics, connections

| Key | Default | Controls | Applies |
| --- | --- | --- | --- |
| `daemon.log.maxSizeMB` | `50` | Size at which `daemon.log` rotates, minimum `1` | daemon restart |
| `daemon.log.maxBackups` | `3` | Rotated logs kept; `0` removes the count limit | daemon restart |
| `daemon.log.maxAgeDays` | `0` | Days rotated logs are kept, `0`-`3650`; `0` = no limit | daemon restart |
| `telemetry.disabled` | `false` | Persistent telemetry opt-out for CLI and daemon | next CLI run; restart |
| `diagnostics.autoUpload` | empty | `yes` consent, `no` decline, empty = may prompt | not documented |
| `diagnostics.autoUploadErrorCooldownInDays` | `1` | Minimum days between automatic uploads | not documented |
| `egress.stalledConnectionTimeoutSeconds` | `30` | Seconds a sandbox TCP connection may stall unacknowledged | new; restart |

- A rotated daemon log is removed when it exceeds either limit. The diagnostics cooldown grants no
  consent: `autoUpload` must be `yes`. Bundles hold client, daemon, crash and MCP logs; identities
  are redacted, user content may remain.

> [!NOTE]
> `egress.stalledConnectionTimeoutSeconds` (`0`-`3600`, `0` disables it) bounds how long a
> connection stranded by a host network change hangs. An outage longer than the timeout closes
> long-lived connections, streams and uploads included; on Linux a remote that stops reading also
> trips it.

### Upstream proxy and TLS (Experimental)

| Key | Default | Controls | Applies |
| --- | --- | --- | --- |
| `proxy` | empty | Shared upstream proxy for both traffic kinds | restart; CLI next run |
| `proxy.sandbox` | empty | Upstream proxy for sandbox traffic only | new sandboxes; restart |
| `proxy.daemon` | empty | Upstream proxy for daemon and host CLI | CLI next run; restart |
| `proxy.sshDirect` | `false` | Skip the proxy for cloud SSH | next SSH connection |
| `proxy.integratedAuth` | `false` | NTLM or Kerberos proxy auth with the Windows sign-in | as the proxy keys |
| `no_proxy` | empty | Shared exclusion list | restart; CLI next run |
| `no_proxy.sandbox` | empty | Exclusions for sandbox traffic only | daemon restart |
| `no_proxy.daemon` | empty | Exclusions for daemon and host CLI | CLI next run; restart |
| `tls.allowNegativeSerial` | `false` | Accept certificates with negative serial numbers | daemon restart |
| `tls.postQuantumKeyExchange` | `true` | Post-quantum key exchange in host CLI and daemon TLS | CLI next run; restart |

Values, precedence and timing: [Upstream proxy](#upstream-proxy). A non-empty `no_proxy.<scope>`
replaces the shared list for that scope. `tls.allowNegativeSerial` accepts that one defect; it does
not trust an internal CA.

### Shared skills, feature flags, keys without a reference entry

| Key | Default | Controls | Applies |
| --- | --- | --- | --- |
| `skills.defaultMode` | `readonly` | Shared skills store when `--skills` is omitted | new sandboxes |
| `platform.allowExperimentalFeatures` | not documented | Master switch that reveals the `feature.*` flags | not documented |
| `feature.model` | not documented | Reveals `--model`, `--provider`, `--variant` | not documented |
| `feature.sandbox-gpu` | not documented | Reveals `--gpu` | not documented |
| `kit.shortcuts.<agent>` | not documented | Agent name resolves to a kit reference, local only | not documented |
| `ssh.autoCreate`, `ssh.defaultAgent`, `ssh.defaultTemplate`, `ssh.workspaceRoot` | not documented | SSH defaults, formerly env vars | daemon restart |

- `skills.defaultMode` (**Experimental**): `readonly`, `readwrite` (modify skills other sandboxes
  use) or `off`. An explicit `--skills` or environment-file `skills` value wins.
- `kit.shortcuts.<agent>` is documented only in `sbx create --help`:
  `sbx settings set kit.shortcuts.claude myorg/claude:latest`. The four `ssh.*` keys appear only in
  the migration table below.

## Migrate retired environment variables to settings

v0.55.0 (2026-11-30) stops reading these environment overrides. From v0.55 on the variable is
ignored: the key falls back to a saved override, otherwise to its built-in default. Administrator
constraints remain in effect.

| Retired variable | Setting key | Built-in default now |
| --- | --- | --- |
| `DOCKER_SANDBOXES_CLIPBOARD_IMAGE_PASTE` | `clipboard.imagePaste` | `false` |
| `DOCKER_SANDBOXES_KIT_ALLOWED_SOURCES` | `kit.allowedSources` | `["docker.io/"]` |
| `DOCKER_SANDBOXES_KIT_ALLOW_LOCAL` | `kit.allowLocalKits` | `true` |
| `DOCKER_SANDBOXES_KIT_IGNORE_TLOG` | `kit.ignoreTransparencyLog` | `false` |
| `DOCKER_SANDBOXES_KIT_REQUIRE_SIGNATURE` | `kit.requireSignature` | `false` |
| `DOCKER_SANDBOXES_KIT_TRUSTED_SIGNERS` | `kit.trustedSigners` | Docker employee identities |
| `DOCKER_SANDBOXES_MODEL_PROVIDERS` | `model.providers` | not documented |
| `DOCKER_SANDBOXES_SSH_AUTO_CREATE` | `ssh.autoCreate` | not documented |
| `DOCKER_SANDBOXES_SSH_DEFAULT_AGENT` | `ssh.defaultAgent` | not documented |
| `DOCKER_SANDBOXES_SSH_DEFAULT_TEMPLATE` | `ssh.defaultTemplate` | not documented |
| `DOCKER_SANDBOXES_SSH_WORKSPACE_ROOT` | `ssh.workspaceRoot` | not documented |

Before upgrading, save each value you rely on, from a shell where the variable is still set. Quote
it so JSON arrays and objects arrive as one argument:

```console
$ sbx settings set clipboard.imagePaste "$DOCKER_SANDBOXES_CLIPBOARD_IMAGE_PASTE"
$ sbx settings set kit.allowedSources "$DOCKER_SANDBOXES_KIT_ALLOWED_SOURCES"
$ sbx daemon restart
```

Then remove the retired exports from shell startup files and service configuration.
`sbx daemon restart` is required after changing SSH settings. The variables
[that still work](#environment-variables-that-still-configure-the-host) keep working, and
`model.providers` can still name an API key variable with `apiKeyEnv`.

> [!WARNING]
> After the upgrade, without a saved setting or administrator policy, local kits are allowed and
> signatures are optional. Save kit source restrictions, trusted signers and signature requirements
> first, or the machine silently drops to those defaults.

## The environment file

**Experimental**: the command interface and file format may change. A `sbxenv.yaml` declares a
sandbox: agent, kits, workspace, resources, credentials and lifecycle commands. Share it so
contributors get the same setup without reproducing flags. Kits package the software; the file
selects kits and configures the sandbox that runs them.

### Place and discover the file

- Keep it **outside every directory mounted into the sandbox** (the primary workspace and each
  `additionalWorkspaces`), so the agent cannot change what a later invocation runs. Layout: the
  `sbxenv.yaml` sits in `web-app-env/`, beside the `web-app/` directory it describes.
- If it must sit in a directly mounted workspace, use the workspace root: `sbx` mounts it read-only,
  whereas a file in a subdirectory can be swapped by renaming its parent directory.
- A `PATH` is the file, or a directory (then `sbx` reads `<PATH>/sbxenv.yaml`). Several `PATH`s
  deep-merge in order, like `docker compose -f`.
- With no `PATH`, `sbx` reads `sbxenv.yaml` in the current directory and combines it with
  `~/.sbxenv.yaml`, if present; an explicit `PATH` skips the user defaults. That file cannot set
  `name`, and its `workspace` must be `${{ env.projectDir }}` or a subdirectory of it.

> [!WARNING]
> `sandboxOptions.writableEnvFiles: true` (local only; the plan reports it) lets the agent rewrite
> the file, hence the host commands that future invocations run. Use it only with an agent you
> trust.

### Schema

Top-level fields. Relative paths resolve from the directory of the file that declares them.

| Field | Required | Default | Purpose |
| --- | --- | --- | --- |
| `schemaVersion` | yes | none | The supported value is `"1"` |
| `agent` | yes | none | Built-in agent, or the name of an agent kit |
| `name` | no | `<agent>-<workspace-basename>` | Sandbox name; `--name` overrides |
| `workspace` | no | no host mount | Path string, or `path` + `clone` (`false`) |
| `additionalWorkspaces` | no | none | `path`, optional `target`, `readOnly` (`false`) |
| `kits` | no | none | Kit references, or `source` + `args` objects |
| `args` | no | none | Declared inputs, read as `${{ env.args.NAME }}` |
| `env` | no | none | Variables inside the sandbox |
| `sandboxOptions` | no | none | Creation options, table below |
| `secrets` | no | none | Per service one of `value`, `ref`, `command` |
| `bindings` | no | none | `apiKey.domains`, `oauth.domains` per service |
| `registries` | no | none | Per host a `secret`, optional `username` |
| `mcp` | no | none | `servers`: `name` + `url` or `command`, `args` |
| `ports` | no | none | `sandbox`, `host`, `protocol`, `hostIP` |
| `lifecycle` | no | none | Host commands, see the phases below |
| `entrypoint` | no | agent default | Launch executable and fixed arguments for `run` |
| `cmd` | no | agent default | Appended to `entrypoint`; `--` arguments replace it |
| `mounts` | no | none | Kit `host-mount@1` path to an existing host directory |

`sandboxOptions`:

| Field | Default | Meaning |
| --- | --- | --- |
| `template` | none | Custom sandbox template image |
| `memory` | none | Limit such as `8g` or `512m` |
| `cpus` | `0` | `0` selects the host default (capped at 16 on Linux arm64) |
| `pullPolicy` | `always` | `always`, `missing` or `never` |
| `profile` | none | Governance profile name |
| `skills` | daemon default | `off`, `readonly` or `readwrite` for the shared skills store |
| `display` | `false` | Display socket for graphical applications |
| `fuse` | `sandbox.fuse` | Mount FUSE filesystems; local only |
| `gpu` | `false` | Pass the host GPU through; see [GPU passthrough](#gpu-passthrough) |
| `usb` | none | USB device selectors to pass through |
| `writableEnvFiles` | `false` | Sandbox may write to shared environment files; local only |

- `args`: each name has exactly one of `default` or `required: true`, plus optional `description`,
  `enum`, `pattern` (Go RE2 against the whole value). `enum` and `pattern` exclude each other.
- `kits`: explicit relative paths (`.`, `..`, `./x`, `../x.zip`) resolve from the file; a bare
  `organization/kit` is a registry reference; prefixes `git+https://` and `git+ssh://` are Git.
  Remote sources must satisfy `kit.allowedSources`; pin Git kits with `ref` and OCI kits with an
  immutable tag or digest.
- `additionalWorkspaces`: `target` is an absolute POSIX path, by default the host path, under the
  same restrictions as `sbx create`. Mounted directly even when the primary workspace is cloned.
  Workspace paths must satisfy `mounts.allowSensitiveState` and organisation filesystem policy.
- `secrets`: options `snapshot`, `refresh` (such as `on-demand` or `55m`), `backend` (`sdk` or
  `cli`), `noVerify`. Cloud requires `snapshot: true` for `ref` and `command`, and a snapshot cannot
  set `refresh` or `noVerify`.
- `ports`: `protocol` defaults to `tcp4` (`tcp6` for an IPv6 `hostIP`, `tcp` binds both families);
  `hostIP` defaults to loopback; `host` to an ephemeral port.
- `lifecycle` commands: `command` (required), `name`, `workdir` (default: project directory),
  `timeout` (such as `90s` or `5m`).

| Phase | Runs |
| --- | --- |
| `initialize` | Before other create or run actions, on **every** `create` and `run`; make it idempotent |
| `postCreate` | After a new sandbox is created, before `run` attaches; not when re-attaching |
| `preRemove` | After removal is approved, before resources are deleted; a failure only warns |

Commands in a phase run in order and stop at the first failure. They inherit the `sbx` process
environment plus `SBX_LIFECYCLE_PHASE`, `SBX_ENV_FILE`, `SBX_ENV_FILES`, `SBX_ENV_DIR`,
`SBX_SANDBOX_NAME`, `SBX_AGENT` and `SBX_WORKSPACE`; the file's `env` values and resolved secrets
are **not** passed to them.

### Example

```yaml
schemaVersion: "1"            # required; the only supported value
name: web-app                 # default <agent>-<workspace-basename>; --name overrides
agent: claude                 # required: built-in agent or agent kit name

args:                         # inputs that vary per use; read with ${{ env.args.NAME }}
  channel:
    default: stable
    enum: [stable, beta]
  endpoint:
    required: true            # each argument: exactly one of default or required

workspace:                    # omit for no host mount; "." is the directory of this file
  path: ./web-app
  clone: false                # true: private in-container clone, like sbx create --clone

additionalWorkspaces:         # mounted directly, even when the primary workspace is cloned
  - path: ../architecture-docs
    readOnly: true

kits:                         # installed at creation; remote sources must pass kit.allowedSources
  - docker.io/sbx/playwright:1.61.1
  - source: ./kits/tool       # object form passes arguments to a kit
    args:
      version: ${{ env.args.channel }}

env:                          # inside the sandbox only; never passed to host commands
  NODE_ENV: test
  RELEASE_CHANNEL: ${{ env.args.channel }}

sandboxOptions:
  cpus: 4
  memory: 8g

secrets:                      # exactly one of value, ref or command per service
  anthropic:
    ref: op://Private/Anthropic/api-key
    refresh: 55m
  github:
    command: gh auth token

ports:
  - sandbox: 3000             # host omitted: ephemeral host port
    host: 3000

lifecycle:                    # runs on the HOST with your privileges; shown in the plan
  initialize:                 # every create and run: make it idempotent
    - name: Prepare workspace
      command: test -d web-app || git clone https://github.com/example/web-app
      timeout: 5m
  postCreate:                 # only after a new sandbox is created, before run attaches
    - command: ./scripts/seed-fixtures.sh
      workdir: web-app
  preRemove:                  # after removal is approved; a failure only warns
    - command: ./scripts/archive-state.sh
```

### Arguments and references

```console
$ sbx env run --env-arg endpoint=https://api.example.com --env-arg channel=beta
$ sbx env run --env-args-file production.args
```

- `--env-arg NAME=VALUE` (repeatable) overrides the `default`; `--env-args-file` reads `NAME=VALUE`
  lines. With several files later ones win; `--env-arg` beats every file. File values are literal,
  not shell-expanded, and may contain `=`.
- Only three expressions are expanded, in YAML values only, never in field names or inside `args`:
  `${{ env.args.NAME }}`, `${{ env.projectDir }}`, `${{ env.fileDir }}`. Everything else is literal:
  `$PATH:/opt/bin` passes unchanged and `${VAR}` is not read from the host. Write
  `$${{ env.args.NAME }}` for the literal text. An unquoted reference becomes a typed YAML value
  after substitution; quote it to keep a string.
- `env.projectDir` is the directory you ran from, the directory `PATH` you passed, or the directory
  containing the file `PATH` you passed; with several paths the first one decides, for every file.
  `env.fileDir` is the directory of the file in which the reference is written.

### Merge several files

Pass files in order, for example `sbx env run base.sbxenv.yaml local.sbxenv.yaml`. Later scalars
win, nested mappings combine by key, and most lists append. Exceptions:

- `ports`, `mcp.servers`, `additionalWorkspaces`: a matching entry (same sandbox port and protocol,
  same server name, same container target) replaces the whole earlier entry and keeps its first
  position. Include every field you want to keep: an omitted `host` becomes an ephemeral port, an
  omitted `readOnly` becomes writable.
- `kits`: entries with the same source merge their arguments by key.
- `entrypoint` and `cmd`: the later list replaces the earlier one. `null` or omission inherits from
  the previous file or the agent default; `[]` clears.

Each file must be valid on its own; a later file cannot repair an invalid value in an earlier one,
`~/.sbxenv.yaml` included. Keep machine-specific settings in a file excluded from version control
and merge it last.

### Commands and flags

| Command | Effect |
| --- | --- |
| `sbx env plan [PATH...]` | Print everything applying would set up; changes, approves and records nothing |
| `sbx env create [PATH...]` | Apply the approved plan and create the sandbox, without attaching |
| `sbx env run [PATH...] [-- ARG...]` | Create if needed, then attach to the agent |
| `sbx env exec [PATH...] -- COMMAND [ARG...]` | Run a command inside the environment's sandbox |
| `sbx env rm [PATH...]` | Show a destroy plan, then remove the sandbox and what the plan names |

- All five take `--name NAME` (overrides `name`; then use it for every command on that sandbox),
  repeatable `--env-arg`, `--env-args-file`, and `--skip-host-commands`.
- `plan`, `create`, `run`: `--clone` or `--clone=false` for one invocation, local only.
  **Experimental**, from the CLI help only: `--kit-arg NAME=VALUE` or `kit.name=value`, and
  `--kit-args-file`.
- `create`, `run`: `--force`; cloud-only `--ttl` and `--on-timeout` ([cloud.md](cloud.md)). `run`
  also takes `--detach`, which cannot be combined with `--` arguments.
- `--` arguments replace `cmd` when the file sets `entrypoint`/`cmd`; otherwise they go to the
  agent's saved launcher. `entrypoint` and `cmd` are string lists appended without shell
  interpretation (use `entrypoint: [/bin/sh, -c]` for shell syntax); they affect `sbx env run` only,
  not `sbx env exec` or the sandbox's PID 1.
- `exec`: the `sbx exec` flags (`-e/--env`, `--env-file`, `-i/--interactive`, `-t/--tty`,
  `-u/--user`, `-w/--workdir`, `--no-progress`); no `--force`, no `--skip-host-commands`. Without
  `--` every positional argument is the command and the file comes from the current directory. Exit
  status is the command's, 125 when it could not run, 127 for a missing command.
- `exec` on a missing sandbox offers to create it only with an interactive terminal and without
  `--no-input`; otherwise run `sbx env create` first. On an existing sandbox `exec` skips lifecycle
  commands.
- `rm`: `--force` (skip confirmation, delete a running or in-use sandbox) and `--prune-bindings`.

### Approve the plan: host commands run with your privileges

`create`, `run` and `rm` show what the environment changes **outside** the sandbox and ask before
applying; `sbx env plan` shows it without changing, approving or recording anything. The plan lists
host commands, credentials, bindings, MCP registrations, directories, kits, ports, sandbox options
and variables, omits what is unchanged and already approved, and shows literal secrets only as
SHA-256 digests while secret references, commands, variables, ports, paths and binding domains stay
visible. Symbols: `+` add, `~` change, `-` destroy, `>` run a host command again, `!` stop tracking
an undeclared resource without deleting it.

Review it because lifecycle commands, secret `command` sources and local MCP `command` servers
execute on your host with your permissions, outside the sandbox, and an MCP `command` server runs
again whenever the sandbox's MCP gateway starts, restarts included. Approval pins the resolved
executable path, not the scripts or packages it loads: keep them outside writable sandbox mounts.

- Plans with lifecycle commands, credential `command` sources or local MCP commands need approval on
  **every** invocation, even unchanged. Others apply silently on later invocations until the
  environment changes or a resource is missing.
- Interactive approval is recorded under the `sbx` state directory. `--force` approves one
  invocation only.
- `env.rememberHostCommands true` remembers approval until the commands change; the first approval
  is still required. `--skip-host-commands` runs without lifecycle and local MCP commands instead.

> [!WARNING]
> `--skip-host-commands` disables previously approved MCP commands before the plan prompt, and they
> stay disabled even if you cancel the plan or restart the daemon. Run `sbx env run` without the
> flag and approve to re-enable them. Credential `command` sources still run when their secrets are
> needed.

> [!WARNING]
> A literal `secrets.<service>.value` is readable by everyone who can read the file; prefer `ref` or
> `command`. Secret commands run from a fresh temporary directory on the host: helper paths must be
> absolute and outside writable sandbox mounts.

### Update, remove, recover

- `run` on an existing sandbox applies new `env` values to the new agent session and reconciles MCP
  servers. Changes to workspaces, kit host mounts, kits, ports, secrets, bindings and
  `sandboxOptions` need `sbx env rm` and a new create; `entrypoint` and `cmd` apply on every `run`.
- Stop a local sandbox first (`sbx stop <SANDBOX_NAME>`): `sbx env rm` refuses a running sandbox
  before plan approval, and `--force` removes it running. The destroy plan lists every credential
  stored at the sandbox scope, including ones the file no longer declares, and removes only what it
  names. Global bindings stay unless `--prune-bindings`; remote MCP registrations stay; the
  environment's MCP commands are revoked.
- After a failed create, scoped secrets remain and bindings and MCP registrations may: run
  `sbx env rm` with the same paths.
- If `run` reports that the sandbox "agrees with everything this environment declares" but "nothing
  was done", state was lost. Interactive `sbx env run` with the same paths and name offers to adopt
  it; `--force` never confirms adoption, so fix it interactively before retrying automation.
- An environment cannot take over an MCP command registered by hand or by another environment, even
  with the same executable: use another server name. `sbx env exec` requires the sandbox to belong
  to the environment.
- **Cloud** (`sbx --cloud env`): no host mounts, no local credentials. `workspace`,
  `additionalWorkspaces`, clone options, `ports`, `registries`, `mcp.servers` and `sandboxOptions`
  `template`, `profile`, `pullPolicy`, `skills`, `display`, `gpu`, `usb`, `writableEnvFiles` are
  rejected before anything runs; dynamic secrets need `snapshot: true`; pass the cloud file
  explicitly so `~/.sbxenv.yaml` is not loaded ([cloud.md](cloud.md)).

> [!WARNING]
> `--prune-bindings` deletes the complete global binding entry of every service the file declares,
> which other sandboxes may share.

## Model providers

**Experimental**, local only: `--model` is not supported with cloud sandboxes. Until both flags
below are set, `--model`, `--provider`, `--variant` and `--overflow-*` are hidden, so they are
absent from the v0.55.0 help dump.

```console
$ sbx settings set platform.allowExperimentalFeatures true
$ sbx settings set feature.model true
$ sbx run --model gemma4 claude
$ sbx run --model gemma4 --provider ollama claude
$ sbx secret set openai
$ sbx run --provider openai --model gpt-5-nano codex
```

| `--provider` | Model runs |
| --- | --- |
| Omitted, or `llmman` | A local model managed by the bundled `llmman` service on the host |
| `ollama` | Your Ollama at `localhost:11434`; `sbx` neither installs nor manages it |
| Hosted provider ID | A provider `llmman` supports, such as `openai` or `anthropic` |
| ID from `model.providers` | An endpoint you configure |

- The model runs on the **host**, outside the sandbox's resource limits; sandboxes share `llmman`'s
  model store and loaded models. The daemon starts `llmman` even without `--model`, downloading its
  runtime on first start. `model.server.enabled false` plus `sbx daemon restart` turns it off;
  Ollama still works then.
- `--variant` with `--model` picks a reasoning level: `minimal`, `low`, `medium`, `high`, `xhigh`,
  `max`, and `none` or `thinking` on some models. Claude Code lacks `none` and `minimal`; for Claude
  Code and Codex `--variant` needs an attached session, so no `--detach`.
- Changing an existing sandbox's model,
> `sbx run --name <SANDBOX_NAME> --model <MODEL_NAME> --provider <PROVIDER_ID>`, recreates the
> sandbox container; the workspace and kit-owned volumes persist.

### Custom endpoint

`model.providers` is a JSON object keyed by provider ID. `set` replaces it whole, so run
`sbx settings get model.providers` first. The endpoint must be reachable from the host; the same
provider serves `codex` and `opencode`.

```console
$ sbx settings set model.providers '{"company":{"url":"https://inference.example.com/v1","wire":"openai"}}'
$ sbx secret set company
$ sbx run --provider company --model <MODEL_NAME> claude
```

| Field | Meaning |
| --- | --- |
| `url` | Required HTTP or HTTPS base URL, usually ending in `/v1`; never `/chat/completions` or `/messages` |
| `wire` | API format of the endpoint: `openai` (default) or `anthropic`, whatever the agent |
| `apiKeyEnv` | Name of a host environment variable holding the key; fallback when no secret is stored |
| `name` | Display name; defaults to the provider ID |

### API keys

Store the key with `sbx secret set <PROVIDER_ID>`, the same ID as `--provider` or
`--overflow-provider`; a custom ID from `model.providers` works, and a sandbox-scoped secret beats a
global one. The sandbox sends a placeholder; the host proxy swaps the real key into authentication
headers of requests to the host's `llmman`, which authenticates to the provider. `sbx` wires this
when you select the provider: no `sbx secret set-custom`, no domain rules. Without a stored secret,
`llmman` reads the key from the daemon's environment (`apiKeyEnv` names the variable for a custom
endpoint): run `sbx daemon restart` from the shell that has it, which interrupts model requests.
Stored secrets avoid that restart ([credentials.md](credentials.md#stored-secrets)).

> [!WARNING]
> A model-provider key is handed to the host's `llmman`, which can forward it to any other endpoint
> it supports. Selecting `--provider` does not confine the key to that provider, unlike domain-bound
> sandbox credentials.

### Larger requests through another provider

`--overflow-provider` and `--overflow-model` together send requests too large for the local model
elsewhere, for example
`sbx run --model gemma4 --overflow-provider openai --overflow-model gpt-5-nano claude`. Both flags
are required, the local model must use `llmman`, and `--provider ollama` or a hosted provider cannot
be combined. Requests that fit stay local; overflowed request contents go to that provider and can
incur charges.

## GPU passthrough

**Experimental**, **local** only: the `--gpu` flag, the driver bundle and these steps may change.
Requirements, all of them:

- An `x86_64` Linux host (not Arm, not macOS or Windows) with an NVIDIA GPU that nothing else uses:
  a headless host or a second GPU. IOMMU enabled in the BIOS; `sudo modprobe -a iommufd vfio_pci`.
- The NVIDIA bundle at `/usr/libexec/nerdbox-nvidia-bundle.erofs`, not shipped. Build it from the
  `nerdbox-nvidia-modules-x86_64.zip` archive of each release; the script runs a `linux/amd64`
  container (needs Docker), downloads from `download.nvidia.com`, and needs root to write there.

```console
$ curl -fSLO \
    https://github.com/docker/sbx-releases/releases/latest/download/nerdbox-nvidia-modules-x86_64.zip
$ unzip nerdbox-nvidia-modules-x86_64.zip -d nvidia-modules
$ cd nvidia-modules
$ sudo ./prepare-nvidia-bundle.sh
$ sbx settings set platform.allowExperimentalFeatures true
$ sbx settings set feature.sandbox-gpu true
$ sbx create --gpu claude .
$ sbx run --gpu claude
```

- `OUTPUT` defaults to `/usr/libexec/nerdbox-nvidia-bundle.erofs`; point it at another path to
  write the bundle elsewhere (then copy it to the host's `/usr/libexec`). `ACCEPT_NVIDIA_LICENSE`
  accepts the license non-interactively. If the script cannot write to the output path, it leaves
  the bundle in the current directory and prints the `install` command.
- `--gpu` (also absent from the help dump until both flags are set) or `sandboxOptions.gpu: true`
  acts at creation only; passing it when re-attaching does nothing. On such hosts the sandbox also
  carries the NVIDIA hook needed by `docker run --gpus all`.

> [!WARNING]
> Each release pins a guest kernel and the bundle's NVIDIA modules must match it. After every Docker
> Sandboxes upgrade, download the new release's archive and run the script again, or GPU workloads
> fail.

Startup errors name missing VFIO modules or a GPU already in use.
`... not found in the driver download`: confirm the download completed, or adjust
`DRIVER_LIB_FAMILIES` in the script.

## Registry mirror

**Local** only. A registry mirror routes Docker Hub pulls of templates and OCI kits through your
organisation's registry and, when the mirror allows it, Docker pulls made inside the sandbox.

```console
$ sbx settings set platform.images.registryMirror registry.example.com/docker-remote
```

- A host, optionally a port and a path prefix, **without a URL scheme**. Docker Hub references keep
  their repository path, tag and digest; references naming another registry are untouched.
  Authenticate with registry credentials for the mirror host
  ([credentials.md](credentials.md#registry-credentials)). Disable with
  `sbx settings unset platform.images.registryMirror`.

| Setting | Templates and kits | Docker inside the sandbox |
| --- | --- | --- |
| `registry.example.com` | Mirrored | Mirrored |
| `registry.example.com:5000` | Mirrored | Mirrored |
| `registry.example.com/docker-remote` | Mirrored | Not mirrored |
| `localhost:5000`, `127.0.0.1` | Mirrored | Not mirrored |

A loopback address would denote the sandbox itself, and Docker Engine reads mirror URL paths
differently from image prefixes, so neither reaches the sandbox's Docker Engine. That engine
connects over HTTPS: the sandbox must trust the mirror's certificate, so add an internal CA to its
system trust store
([troubleshooting.md](troubleshooting.md#certificate-errors-behind-a-tls-inspecting-proxy)).
Template and kit pulls use a change immediately; existing sandboxes keep the mirror they were
created with, so recreate them to apply or remove one.

## Upstream proxy

**Experimental**: proxy URLs, PAC files, SOCKS5, the OS system proxy, proxy authentication and these
settings may change. They cover **local** sandboxes, the local daemon and host CLI connections to
cloud sandboxes; traffic originating inside a cloud sandbox is out of scope ([cloud.md](cloud.md)).
Network policy decides *which* destinations are allowed; the upstream proxy decides *how* allowed
traffic reaches them ([network-policy.md](network-policy.md)).

- **Sandbox traffic**: network access from inside local sandboxes.
- **Daemon and host CLI traffic**: image pulls, telemetry, feature flags, `sbx login`,
  `sbx diagnose --upload`, cloud commands, `sbx move`, the TUI and cloud SSH.

### Default behaviour

Both kinds follow the operating system's proxy settings, including a PAC URL configured there. On
macOS and Windows `sbx` tracks OS proxy changes while it runs (network switch, VPN, updated PAC), so
there is nothing to configure. No OS proxy means a direct connection.

### Set a proxy manually

```console
$ sbx settings set proxy http://proxy.corp:3128            # both kinds of traffic
$ sbx settings set proxy.sandbox socks5://proxy.corp:1080  # sandbox traffic only
$ sbx settings set proxy.daemon direct                     # daemon traffic only
$ sbx settings set no_proxy "*.internal.corp,10.0.0.0/8"   # both kinds of traffic
$ sbx settings set no_proxy.sandbox "*.svc.cluster.local"  # sandbox traffic only
$ sbx settings set no_proxy.daemon "registry.internal"     # daemon traffic only
$ sbx daemon restart
```

| Proxy value | Meaning |
| --- | --- |
| unset | Wider scope, then environment variables, then the OS system proxy (the default) |
| `http://host:port`, `https://host:port` | An HTTP or HTTPS proxy |
| `socks5://host:port`, `socks5h://host:port` | SOCKS5; `socks5h` lets the proxy resolve names, `socks5` resolves locally |
| `pac+http://host/proxy.pac`, `pac+https://host/proxy.pac` | A PAC file fetched over HTTP(S) |
| `file:///path/proxy.pac` | A PAC file on the local filesystem |
| `system` | Force the OS system proxy |
| `direct` | Force a direct connection, no proxy |

Exclusion lists take a comma-separated list of hosts, domain suffixes, IP addresses or CIDR ranges;
`*` bypasses the proxy for every destination.

### Precedence

For each kind of traffic, the first match wins:

1. The scoped setting: `proxy.sandbox` (or `DOCKER_SANDBOXES_PROXY`) for sandbox traffic,
   `proxy.daemon` for daemon traffic.
2. The `proxy` setting.
3. `HTTP_PROXY` or `HTTPS_PROXY` from the shell.
4. The OS system proxy.
5. Direct.

The matching exclusion list (`no_proxy.<scope>`, then `no_proxy`) applies to the chosen proxy, and
`NO_PROXY` still applies on the environment path. So with `proxy http://proxy.corp:3128` and
`proxy.sandbox direct`, sandbox traffic goes direct while daemon traffic uses the proxy; with no
setting at all, `HTTP_PROXY` beats the OS proxy.

### When proxy changes take effect

- Sandbox scope (`proxy.sandbox`, `no_proxy.sandbox`, the sandbox half of `proxy` and `no_proxy`):
  resolved when a sandbox's network proxy is created. New sandboxes use the new value; existing ones
  keep the old one until `sbx daemon restart` rebuilds their proxies. Restarting the sandbox alone
  is not enough.
- Daemon scope (`proxy.daemon`, `no_proxy.daemon`, the daemon half of `proxy` and `no_proxy`):
  resolved once at daemon start; needs `sbx daemon restart`.
- Host CLI clients read daemon-scoped settings on every invocation: the next command uses them.
- `DOCKER_SANDBOXES_PROXY` and `DOCKER_SANDBOXES_NO_PROXY` come from the daemon's environment at
  start, so restart after changing them. If one hides a stored setting, unset it and restart for the
  setting to apply.

### Authentication

- Credentials in the proxy URL: `http://user:pass@host:port`, `https://user:pass@host:port` or
  `socks5://user:pass@host:port`. Works on all platforms, for proxies that challenge with Basic
  authentication.
- Integrated Windows authentication: `sbx settings set proxy.integratedAuth true`, then restart the
  daemon, for a proxy whose `CONNECT` challenge returns `407` and accepts only NTLM or
  Kerberos/Negotiate. Off by default, not scoped, Windows SSPI only (no effect on macOS or Linux);
  the strongest scheme is chosen, Negotiate over NTLM. Authentication happens on the host after
  network policy, so no credential enters the sandbox.

### Cloud SSH

Some proxies refuse the SSH gateway's port. If the network allows direct SSH,
`sbx settings set proxy.sshDirect true` skips the proxy without trying it first. It affects cloud
SSH only, applies on the next SSH connection, and needs no restart.

### Limits

- Only HTTP and HTTPS traffic can be forwarded to an upstream proxy; other TCP traffic cannot be
  redirected to it.
- Exclusions never grant network access: sandbox requests must still pass network policy.
- A TLS-inspecting proxy breaks HTTPS two ways. `x509: negative serial number`:
  `tls.allowNegativeSerial true`. Dropped or stalled connections because the proxy cannot handle
  post-quantum key exchange: `tls.postQuantumKeyExchange false`. Neither trusts an internal CA:
  install it in the sandbox's system trust store
  ([troubleshooting.md](troubleshooting.md#certificate-errors-behind-a-tls-inspecting-proxy)).
- After a host network change, established sandbox connections can stall; tune
  `egress.stalledConnectionTimeoutSeconds`.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when
the installed version differs.

- Configuration index — https://docs.docker.com/ai/sandboxes/configuration/
- Settings — https://docs.docker.com/ai/sandboxes/configuration/settings/
- Environment files — https://docs.docker.com/ai/sandboxes/configuration/environment-files/
- Models — https://docs.docker.com/ai/sandboxes/configuration/models/
- GPU passthrough — https://docs.docker.com/ai/sandboxes/configuration/gpu-passthrough/
- Registry mirror — https://docs.docker.com/ai/sandboxes/configuration/registry-mirror/
- Upstream proxy — https://docs.docker.com/ai/sandboxes/configuration/upstream-proxy/
- Release notes 0.55.0 — https://docs.docker.com/ai/sandboxes/release-notes/
- Architecture, "Upstream proxy" (HTTP/HTTPS-only limit) —
  https://docs.docker.com/ai/sandboxes/architecture/
- Use environment files in the cloud — https://docs.docker.com/ai/sandboxes/cloud/environment-files/
- Troubleshooting (disk sizing variables, internal CA, diagnostics) —
  https://docs.docker.com/ai/sandboxes/troubleshooting/
- Restrict kit sources — https://docs.docker.com/ai/sandboxes/customize/use-kits/
- Installed v0.55.0 CLI help: `sbx settings`, `sbx env`, `sbx create`, `sbx run` (flags absent from
  the docs pages)
