# Cloud sandboxes (`sbx --cloud`)

Read this when running sandboxes on Docker-managed cloud infrastructure instead of the local machine: the
`--cloud` flag, first cloud session, resources and platforms, TTL and expiration, ports as public URLs, the
separate cloud secrets and policy, schedules, volumes, and moving a sandbox between local and cloud.
Local behaviour is in [cli.md](cli.md); programmatic access in [api-sdk.md](api-sdk.md).

## Contents

- [Local versus cloud](#local-versus-cloud) — comparison, what does not carry over, prerequisites
- [Create, reuse, detach](#create-reuse-detach)
- [Resources and platform](#resources-and-platform)
- [Files, commands and SSH](#files-commands-and-ssh)
- [Ports](#ports) — public HTTPS URLs
- [Expiration: TTL and `--on-timeout`](#expiration-ttl-and---on-timeout)
- [Stop, resume, remove](#stop-resume-remove)
- [Cloud credentials](#cloud-credentials) — a separate store
- [Cloud network policy](#cloud-network-policy)
- [Templates and kits in the cloud](#templates-and-kits-in-the-cloud)
- [MCP in the cloud](#mcp-in-the-cloud)
- [Environment files in the cloud](#environment-files-in-the-cloud)
- [Persistent volumes (experimental)](#persistent-volumes-experimental)
- [Schedules](#schedules) — recurring unattended tasks
- [Move a sandbox](#move-a-sandbox) — `sbx move`
- [Known limitations](#known-limitations)
- [Porting a local workflow to the cloud](#porting-a-local-workflow-to-the-cloud)

## Local versus cloud

| Capability | Local | Cloud |
| --- | --- | --- |
| Compute | The host's resources and virtualization | Docker-managed; no local virtualization needed |
| Workspace | Host paths, clone mode, worktrees | No host paths: transfer files or clone inside |
| Ports | Bound to host addresses | Public HTTPS URLs per exposed TCP port |
| Secrets | Local `sbx secret` store | Separate `sbx --cloud secret` store |
| Network policy | Local + organization + kits | Account policy + per-sandbox rules; no L7, no `--protocol` |
| MCP | Local registrations (`sbx mcp`) | Servers connected in Docker Agentic Platform |
| Templates, volumes | Local image store | Separate cloud store; cloud volumes |
| Lifetime | Until `sbx rm` | Expires by TTL (default 1 h) and timeout action |
| Billing | Free | Pay-as-you-go compute; model charges separate |

Adding `--cloud` changes the backend of that one command: a sandbox in `sbx ls` never appears in
`sbx --cloud ls`, and sandboxes, templates, secrets, volumes and policy are entirely separate. The CLI
**rejects** local-only flags under `--cloud` (workspace paths, `--clone`, `--model`, `--provider`, host port
bindings, GPU) rather than ignoring them. `sbx move` copies a filesystem snapshot between the two worlds but
does not unify the stores.

Prerequisites: `sbx` 0.45.0+, an active Docker Agentic Platform subscription for cloud access, and
`sbx login` with the subscribed account (PAT via `--password-stdin` in CI). `sbx --cloud diagnose` checks
CLI, sign-in, API connectivity and account access without needing the local daemon.

## Create, reuse, detach

```console
$ sbx --cloud create --name cloud-project --allow-network github.com:443 claude   # prints the ID
$ sbx --cloud run --new claude --name cloud-project        # create and attach
$ sbx --cloud attach cloud-project                          # attach by name or sbx_ ID
$ sbx --cloud run claude --name cloud-project               # reuse by name, create if missing
```

- Cloud creation takes **no workspace path** (`sbx --cloud run claude .` is an error); the agent works in
  `/home/agent/workspace`, and code comes in by clone or `sbx --cloud cp`.
- Names: 2–63 characters, ASCII letters, numbers and hyphens, starting and ending with a letter or number;
  `default` is reserved and **periods are not accepted** (unlike local names).
- Resuming with `--name` keeps creation settings: `--cpus`, `--memory`, `--platform`, `--ttl`, `--env` and
  `--allow-network` are **rejected** on a resume. Use `--new` for different settings (with an unused name).
- Detach from an interactive session with `Ctrl+\` (or `--detach-keys ctrl-x,ctrl-d`) leaving the agent
  running; reconnect with `attach`. `sbx --cloud run --detach claude --name cloud-task` starts or resumes
  without attaching — the pattern for scripts, with `exec` for work and `rm --force` for cleanup.
- `sbx --cloud run --rm claude` removes the sandbox when the agent session ends; the detach gesture is off
  for that session and `--rm` cannot combine with `--detach`. If the session ends abnormally (connection
  drop), the sandbox is kept and the CLI prints the removal command.

## Resources and platform

Default shape: 2 CPUs, 4 GiB. Sizes: micro 1/2 GiB, small 2/4 GiB, medium 4/8 GiB, large 8/16 GiB,
xl 16/32 GiB. Specify one of `--cpus`/`--memory` and the other is matched; unsupported combinations are
rejected.

```console
$ sbx --cloud create --name cloud-project --cpus 4 --memory 8g claude
```

`--platform linux/amd64` or `linux/arm64`, subject to account availability — choose it to match your local
runtime if you plan to `sbx move` the sandbox later; moves never convert architectures.

## Files, commands and SSH

```console
$ sbx --cloud exec cloud-project pwd
$ sbx --cloud exec cloud-project git clone https://github.com/owner/repo.git /home/agent/workspace/project
$ sbx --cloud cp ./src cloud-project:/home/agent/workspace/src
$ sbx --cloud cp cloud-project:/home/agent/workspace/result.json ./result.json
$ sbx --cloud setup ssh
$ ssh sbx_01abc123@sbx_cloud
```

`sbx cp` cloud semantics differ from local: permissions and timestamps are not preserved (chmod after
downloading a program), empty directories are not preserved, and symlinks behave per direction — an uploaded
link as the **source** copies its target; links **inside** an uploaded directory are skipped unless `-L`;
downloading a file link needs `-L`; downloading a directory skips links even with `-L`. A copy is
point-in-time, not a mount. Configure cloud credentials before cloning private repositories. Rerun
`sbx --cloud setup ssh` after CLI upgrades; cloud SSH honours the host upstream proxy.

## Ports

```console
$ sbx --cloud port publish cloud-project 8080        # returns a public HTTPS URL
$ sbx --cloud port ls cloud-project
$ sbx --cloud port unpublish cloud-project 8080
```

Only a sandbox port number with optional `/tcp` is accepted: no host IPs, no host port bindings, no other
protocols. The URL is assigned by the cloud control plane and is **public** — authenticate at the service
and unpublish when done. Read the URLs programmatically:
`sbx --cloud inspect cloud-project --format json | jq -r '.ports[]? | .url // empty'`.

## Expiration: TTL and `--on-timeout`

Default TTL is one hour; on expiration the service stops sandboxes that can be resumed and deletes the rest.

```console
$ sbx --cloud create --name cloud-project --ttl 2h --on-timeout delete claude
$ sbx --cloud ttl cloud-project            # remaining time
$ sbx --cloud ttl +30m cloud-project       # extend (never beyond 24 h from creation)
```

Actions: `stop` preserves for later restart (needs account support), `restart` stops and immediately starts
(a supplied `--ttl` must be at least 1 h), `delete` removes. Volume-backed sandboxes require `delete` and
cannot be stopped. `--ttl 0` is an error; omitting `--ttl` uses the server default. A stopped sandbox has no
running TTL — `sbx --cloud ttl` reports it stopped, and the TTL restarts on resume (`stopped` and
`ttl_paused` true in JSON while stopped; only `ttl_paused` while resuming).

## Stop, resume, remove

```console
$ sbx --cloud stop cloud-project      # keeps memory and filesystem; not billed while stopped
$ sbx --cloud attach cloud-project    # resume: same ID, new TTL period
$ sbx --cloud rm cloud-project        # confirms; --force in scripts; cannot be undone
```

If stop or resume reports the sandbox was not found, the operation may be disabled for the account.
`sbx ls` / `sbx --cloud ls` confirm states on both sides.

## Cloud credentials

Three separate stores: `sbx secret` (local), `sbx --cloud secret` (cloud CLI), and Docker Agentic Platform's
own web-managed secrets. Configure cloud credentials **before** launching the agent.

```console
$ sbx --cloud secret set anthropic                # prompts; account scope
$ sbx --cloud secret set openai --oauth           # Codex via OpenAI OAuth, account scope only
$ sbx --cloud secret set openai --sandbox cloud-project   # sandbox scope, set before creation
$ sbx --cloud secret ls
$ sbx --cloud secret rm github
```

Service support differs from local: `openai` takes an API key or OAuth; `openrouter` needs a custom secret;
`droid` is API-key only (no cloud OAuth); the rest take API keys or tokens. Cloud secrets do **not** support
registry credentials or dynamic `--ref`/`--command` sources — an environment file can resolve a host command
or vault reference once with `snapshot: true` and upload the literal value (snapshots never refresh).

Custom secrets (`sbx --cloud secret set-custom --name <name> --host <host> --env <VAR>`) prompt for the
value, or take `--value-stdin`. Cloud injection sets `Authorization: Bearer <secret>` on requests to the
host **without** needing a placeholder in the request — unlike local custom secrets. `--header` selects
another header (default value is the raw secret; `--format 'Bearer %s'` adds a prefix). Hosts are exact DNS
names — no scheme, port, path, IP or wildcards. Names cannot match built-in services. Remove by service or,
for custom secrets, by host (`sbx --cloud secret rm --host api.example.com`); there is no remove-all.

Credentials from an agent's interactive sign-in land in the sandbox **filesystem** and travel in templates
and `sbx move` snapshots — sign out and clean up before capturing or moving.

## Cloud network policy

Rules live in the signed-in user's Docker governance policy (also editable at app.docker.com; organization
policy cannot be edited with `sbx`). Cloud commands migrate legacy cloud policy automatically.

```console
$ sbx --cloud policy init deny-all          # allow-all | balanced | deny-all; rerunnable
$ sbx --cloud policy allow network api.github.com:443
$ sbx --cloud policy ls
$ sbx --cloud policy ls cloud-project       # requires a running sandbox
$ sbx --cloud policy log cloud-project      # connection decisions, after a real attempt
$ sbx --cloud policy rm network --resource api.github.com:443
$ sbx --cloud policy reset                  # allow-all replacement; sandbox rules remain; --force in scripts
```

Cloud rules match network destinations only: no HTTP method/path (L7) rules, no `--protocol`, no governance
profiles. Deny beats allow across policies. Per-sandbox rules are creation-time only
(`--allow-network` / `--deny-network`, repeatable); later edits with `--sandbox` are rejected. Verify by
attempting the connection from the sandbox (`sbx --cloud exec ... curl -I ...`) then reading
`sbx --cloud policy log`. These logs are not governance audit logs.

## Templates and kits in the cloud

```console
$ sbx --cloud template save cloud-project cloud-template
$ sbx --cloud create --name cloud-copy --template cloud-template
$ sbx --cloud template save cloud-project cloud-template --capture-mode all   # memory + checkpoint
$ sbx --cloud template load my-template.tar cloud-template --cpus 2 --memory-mib 4096
```

Default capture is disk (cold boot); `--capture-mode all` adds memory and the microVM checkpoint for fast
resume at slower load. `--template` excludes an agent name and resource flags — the template supplies them;
`--image-ref` launches a raw OCI image and **requires** explicit `--cpus` and `--memory`. Uploads need both
resource flags matching a cloud size. Remove credentials from the filesystem before saving. Kits and mixins
work (`--kit`, `--kit-arg name=value`, `--kit-args-file`); configure cloud credentials first.

## MCP in the cloud

Connect the server in Docker Agentic Platform first (same Docker account); local `sbx mcp add`
registrations are not visible to cloud sandboxes.

```console
$ sbx --cloud mcp load <server-name> --sandbox cloud-project
$ sbx --cloud mcp ls
$ sbx --cloud mcp ls cloud-project      # includes servers the gateway skipped
```

## Environment files in the cloud

`sbx --cloud env` runs environment files with a subset of the local fields: agents, environment variables,
resource limits, credentials. Remove `workspace`, `additionalWorkspaces` and port mappings first —
unsupported settings are rejected before any host command runs. Secrets: `snapshot: true` resolves a host
command or vault reference once and uploads the literal value (no refresh; dynamic sources and custom
providers unsupported); credential bindings need cloud kit-credential support and explicit approval of the
injection domains. Changes to secrets, bindings, kits or resources require recreating the sandbox; updated
`env` values apply to later sessions. If creation is interrupted, retry the same command with the unchanged
declaration.

## Persistent volumes (experimental)

One volume per sandbox, one sandbox per volume at a time. Data is snapshotted when the sandbox exits, not
continuously; remove the sandbox to end it and save the snapshot. Volume-backed sandboxes cannot be stopped.

```console
$ sbx --cloud volume create dependency-cache
$ sbx --cloud create --name cloud-project --volume dependency-cache:/workspace/cache claude
$ sbx --cloud exec cloud-project sudo chown agent:agent /workspace/cache   # fresh volumes are root-owned
```

Mount path: absolute, no `..` components, no trailing slash.

## Schedules

Schedules run an unattended task on a cron cadence, each run in a **fresh** cloud sandbox from a saved kit;
the sandbox is deleted when the task finishes or its TTL lapses — so the task must persist its output
externally (push to a repository, post a comment). Requires cloud access, scheduling access, and an
interactive `sbx login` (a PAT login does not enroll the schedule credential, which expires after 90 days —
sign in interactively again to renew; a successful login can still warn `schedule credential exchange
failed`, resolve it and test before relying on the schedule).

Kits: published kits such as `claude` or `oci://` references only — no local paths, no `git+` references, and
kits whose v3 config reads `kit.env` cannot be scheduled (run them with `sbx --cloud run <KIT>` instead).
The kit must accept a prompt or command without interactive input.

```console
$ sbx --cloud schedule create claude \
    --name weekly-issue-summary \
    --cron '0 9 * * 1' \
    --timezone Etc/UTC \
    --enabled=false \
    --max-run-duration 1h \
    --workdir /home/agent \
    --env REPOSITORY=<OWNER>/<REPOSITORY> \
    --allow-network api.github.com:443 \
    --prompt 'Summarize up to ten open issues and post one comment on the tracking issue. Stop on API errors. Do not ask for input.'
$ sbx --cloud schedule run <SCHEDULE_ID>                  # manual run, even while paused
$ sbx --cloud schedule runs <SCHEDULE_ID>
$ sbx --cloud schedule runs inspect <SCHEDULE_ID> <RUN_ID>
$ sbx --cloud schedule ls
$ sbx --cloud schedule inspect <SCHEDULE_ID>
$ sbx --cloud schedule update <SCHEDULE_ID> --enabled=true
$ sbx --cloud schedule rm <SCHEDULE_ID>                   # confirms; --force skips
```

Cadence: five-field quoted cron plus an explicit IANA `--timezone`. Exactly one of `--prompt` or
`--command`. Run settings: `--max-run-duration` (minimum and default `1h` — use it instead of `--ttl`),
`--cpus`/`--memory` overrides, `--workdir` (alias `--working-dir`; must exist in the sandbox; uploads
nothing), `--env KEY=VALUE` (bare `KEY` rejected — credentials belong in the secret store),
`--allow-network`. Commands take the schedule **ID**, not the name. An overlapping run is cancelled as
duplicate — wait for the active run.

Updates that change only `--name`, `--description`, `--cron`, `--timezone` or `--enabled` preserve the saved
run configuration. **Any** run-setting change replaces the whole saved configuration: repeat the prompt and
every flag you want to keep; omitted run settings reset (network rules, duration, resources, platform, env,
workdir, `--static-mcp`). Pause, replace, test, then re-enable. The CLI refuses replacements that would lose
multiple kits, policy IDs, a sandbox environment or a saved process user — use the schedule API for those.
A schedule stores resolved kit and secret **names**: replacing the configuration picks up new kit versions
or added credentials; changing only cadence does not.

A failed run: inspect the run's failure reason and exit code, check the external destination. Expired
Docker credential → `sbx login`. Authentication failures → fix the cloud secrets, then replace the run
configuration to pick them up.

## Move a sandbox

`sbx move` transfers a **filesystem snapshot**: capture the source as a template image, transfer it, create a
destination with a new ID. Processes, memory and open sockets do not transfer; the source is not deleted and
the two sandboxes never sync. The command spans both backends — **no** `--cloud` flag.

```console
$ sbx move local-project --to cloud --name cloud-project --ttl 2h --on-timeout stop
$ sbx move cloud-project --to local --name local-copy
```

Before moving: the platform must match on the destination side (`sbx move` never converts `linux/amd64` ↔
`linux/arm64`); `--name` must be free at the destination (checked before anything transfers). `--force`
skips confirmations without changing what transfers. Declining a confirmation cancels with a nonzero exit
(chained `&&` commands will not run).

What does not carry over, and what to do:

| State | Effect | Do |
| --- | --- | --- |
| Network policy | Local rules never copied to cloud, and vice versa; the destination uses its own policy (host default on cloud-to-local). L7 rules warn and confirm | Configure destination rules; verify with `policy ls`/`log` and real requests |
| Managed secrets | Never copied; credentials written inside the sandbox **are** part of the snapshot | Set up destination credentials; strip in-sandbox sign-in files first |
| Workspace and volumes | Host mounts and clone-mode volumes are not copied (warning + confirmation); cloud volumes do not come back | Transfer files with `sbx cp` before/after |
| Ports | TCP ports re-publish with cloud URLs (refused ones skipped with a warning); on the way back they bind to loopback, host port numbers may change | Inspect `port ls` on the destination; update clients |
| CPU and memory | Rounded up to a cloud size; missing limits use defaults with a warning; over-xl limits block the move; no override flags | Check workload performance before removing the source |
| Environment variables | Do not transfer cloud-to-local | Recreate them |

Expiration: the cloud destination always has one — default server TTL (typically 1 h), requesting `stop`
when supported. Set `--ttl`/`--on-timeout` explicitly for work to retain (`--ttl` minimum 1 h with
`restart`); these flags only apply to moves **to** the cloud. Cloud-to-local moves need local
virtualization and can require up to 32 GiB of temporary host disk for layer reuse. The move stops the local
source while capturing it (not deleted); on cloud-to-local it best-effort stops the cloud source — check
`sbx --cloud ls`. Verify files, credentials, ports and expiration on the destination **before** removing the
source.

## Known limitations

**Docker exec and healthchecks**: inside a cloud sandbox, `docker exec` (and `docker compose exec`, and
Docker healthchecks, which share the path) can reach the sandbox VM filesystem instead of the target
container's. Commands can fail on missing files — or succeed while reading and writing the **wrong** files,
so a zero exit status proves nothing. Healthchecks can misreport and `condition: service_healthy` can block
forever. A container's main process (`docker run`) uses the correct filesystem: prefer running setup or
readiness checks as the container's main command.

## Porting a local workflow to the cloud

1. Replace workspace mounts with a clone from inside (`--allow-network` for the Git host) or `sbx --cloud cp`.
2. Recreate every local secret in the cloud store (`sbx --cloud secret set ...`) — nothing copies.
3. Re-express network access: account policy (`sbx --cloud policy`) plus creation-time
   `--allow-network`/`--deny-network`; no L7 or protocol rules; expect an approval-free default-deny.
4. Replace host port bindings with `sbx --cloud port publish` URLs, and treat them as public.
5. Add expiration thinking: default 1 h TTL; set `--ttl` and `--on-timeout` deliberately; extend with
   `sbx --cloud ttl`.
6. Swap `sbx run` attach patterns for `attach`/`--detach` + `exec`, and expect flags rejected (not ignored)
   on resume.
7. Re-register MCP servers in Docker Agentic Platform; local registrations do not apply.
8. Check the Docker `exec`/healthcheck limitation if the workflow builds and tests containers.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when the
installed version differs.

- Cloud sandboxes — https://docs.docker.com/ai/sandboxes/cloud/
- Local and cloud differences — https://docs.docker.com/ai/sandboxes/cloud/local-vs-cloud/
- Use cloud sandboxes — https://docs.docker.com/ai/sandboxes/cloud/usage/
- Authenticate cloud agents — https://docs.docker.com/ai/sandboxes/cloud/credentials/
- Cloud network policy — https://docs.docker.com/ai/sandboxes/cloud/network-policy/
- Schedules — https://docs.docker.com/ai/sandboxes/cloud/schedules/
- Move a sandbox — https://docs.docker.com/ai/sandboxes/cloud/move/
- Cloud environment files — https://docs.docker.com/ai/sandboxes/cloud/environment-files/
