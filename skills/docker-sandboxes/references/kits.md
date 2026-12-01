# Kits: use, author, debug and distribute sandbox kits

Read this when a task involves a kit: running one, adding mixins or kit arguments, keeping kit data
across sandboxes, restricting or verifying kit sources, or writing, building, debugging and sharing
a kit. It covers the current v3 format and the still-supported v2 and v1 artifacts. Siblings:
`cli.md` (lifecycle, templates), `configuration.md` (settings, `sbxenv.yaml`), `credentials.md`
(secrets, bindings, registry logins), `network-policy.md`, `security.md`.

## Contents
- [Kit, template, environment file](#kit-template-environment-file) — what lives where
- [Formats: v3 is current](#formats-v3-is-current-v2-and-v1-still-load) — v3 vs v2 vs v1
- [Run a kit](#run-a-kit) — `--kit`, references, caching, composition
- [Kit arguments](#kit-arguments) — `--kit-arg`, `--kit-args-file`, precedence
- [Kit sets](#kit-sets) — one published reference for a combination
- [Kit data](#kit-data-volumes-and-host-directories) — volumes, `--mount`, `--volume`
- [Security knobs](#security-knobs) — sources, local kits, signatures, signers, transparency log
- [Author a v3 kit](#author-a-v3-kit) — anatomy, example, capabilities, base images, patterns
- [Build, debug, inspect](#build-debug-inspect) — `kit builder history`, logs, common failures
- [Distribute](#distribute) — registry image, Git source, signing, provenance
- [v1 and v2 kit artifacts](#v1-and-v2-kit-artifacts) — `sbx kit` commands, `spec.yaml`
- [Sources](#sources)

## Kit, template, environment file

A **kit** packages software with the sandbox settings it needs: a YAML **descriptor** declaring
network access, credentials, storage, setup hooks, arguments and agent instructions, plus, in v3,
a Dockerfile building the software into an image.

| Artifact | Holds | Selected with |
| --- | --- | --- |
| Kit | Software and runtime settings | Positional arg, `--kit`, `kits:` in an env file |
| Template | Image content only | `--template`/`-t`, with a built-in agent name |
| `sbxenv.yaml` | Per-sandbox setup: kits, workspace, resources | `sbx env run` (Experimental) |

- A template swaps a built-in agent's image and keeps the agent kit's settings and launch command;
  the image must support the same agent. Template references get no implicit `docker.io`: write
  `--template docker.io/docker/sandbox-templates:claude-code`.
- Tool requirements belong in the kit (they follow the tool); choices for one sandbox belong in the
  environment file (`configuration.md`). `FROM` a published kit image inherits files, not capabilities.

## Formats: v3 is current, v2 and v1 still load

The docs present **v3 as the current, recommended format**; v2 "remains supported and is not
deprecated", v1 "also remains accepted". Built-in agent names such as `claude` select v3 kits.

| | v3 (current) | v2 | v1 |
| --- | --- | --- | --- |
| Descriptor | `<name>.yaml` | `spec.yaml` | `spec.yaml` |
| Markers | `# syntax=docker/sandbox-kit:3`, `schemaVersion: "3"` | `schemaVersion: "2"` | `"1"` |
| Kinds | `workload`, `mixin`, `set` | `sandbox`, `mixin` | Not covered here |
| Built with | Docker Buildx, or `sbx` at creation | `sbx kit pack`, `push` | Same as v2 |
| Needs | sbx >= v0.45 (capabilities may need more) | sbx >= v0.36 | Not documented |
| Signing | OCI image only; source and Git kits can't be | `kit.sig.bundle`, OCI referrer | None |

- Every kit in a v3 sandbox must be v3: no v1/v2 kit combines with v3, and built-in names can't
  use v2 mixins. Moving to v3 means a v3 workload, v3 mixins and a separate sandbox; changing
  `schemaVersion` alone converts nothing.
- What changed: image content and launch command move into the Dockerfile (`sandbox.image` to
  `FROM`; `entrypoint`, `command`, `environment` to `ENTRYPOINT`, `CMD`, `ENV`; `setup.install` to
  `RUN` or a lifecycle `install` hook; `files/` injection to `COPY`). Setup becomes lifecycle
  `startup` and `files`; network, credentials and instructions become capabilities; `extends`
  becomes a mixin or a derived image; `${WORKDIR}` becomes `${{ kit.env.WORKSPACE_DIR }}`.

## Run a kit

The CLI marks `--kit`, `--kit-arg` and `--kit-args-file` **(Experimental)**.

```console
$ sbx run docker.io/sbx/codex:0.155.1 --name codex-v3-kit
$ sbx run docker.io/sbx/claude:2.1.267 --kit docker.io/sbx/playwright:1.61.1
$ sbx run codex --name codex-tools --kit docker.io/<NAMESPACE>/company-cli:1.0.0
$ sbx run "git+https://github.com/<ORG>/<REPOSITORY>.git#ref=<COMMIT>&dir=my-agent"
$ sbx run --name codex-v3-kit
```

- The first positional argument is a built-in agent name or a workload reference; repeat `--kit`
  to add mixins. `sbx create` takes the same kit arguments without launching the agent.
- Built-in names resolve to `docker.io/sbx/<NAME>:latest`. For a pinned agent version, run its
  versioned v3 workload (the docs' "Published v3 workloads" table, as in the first line above).
- A sandbox keeps the kit configuration it was created with, and `sbx run --name codex-v3-kit`
  reattaches. For another workload, mixins or arguments, create a sandbox under a different name:
  it won't inherit the previous sandbox's changes or kit volume data.
- Cloud: `sbx --cloud run` and `sbx --cloud create` take the same kit flags. Several capabilities
  differ or are unsupported in cloud (see Capability support).

| Source | Reference, and what `sbx` does |
| --- | --- |
| Published image | `docker.io/my-org/agent-kit:1.0.0`: pulled at creation |
| Local directory | `./my-agent`: built at creation; must start `./` or `../` |
| Git repository | `git+https://github.com/<ORG>/<REPO>.git#ref=<COMMIT>&dir=my-agent`: built |
| ZIP file | `../my-kit.zip`: v1/v2 only, made with `sbx kit pack` |

- A bare value keeps its agent or sandbox-name meaning, so local kits need `./` or `../`. Quote Git
  references (`&`): `ref` selects a revision, `dir` the kit subdirectory.
- Remote sources are limited to Docker Hub by default ([Security knobs](#security-knobs)). And
  `sbx` can't use an image that exists only in your host Docker image store: push it, or pass the
  source directory.
- Local and Git sources are built at creation in a shared builder sandbox, `sbx-kit-builder` (CLI
  help). Unchanged sources and arguments reuse the cache; unused build images are cleaned up after
  seven days and rebuilt later. Changing an argument can trigger a build.
- `--pull` (CLI help): `always`, `missing` or `never`; default `missing` for v3 kit compositions.
- `sbx settings set kit.shortcuts.claude myorg/claude:latest` (CLI help) makes `claude` resolve to
  your kit in local sandboxes.
- `requires: [gojq]` states a need and never downloads anything: include the providing kit or
  creation fails. Dependencies are applied first, whatever the order of your `--kit` flags.
- Two kits declaring the same feature in `provides`, or a kit added on top of a set containing it,
  are rejected. Tags of one repository share a kit name: give each kit its own repository.

### Kit arguments

```console
$ sbx run docker.io/<NAMESPACE>/codex-tools:1.0.0 --name codex-tools-fix --kit-arg lint_mode=fix
$ sbx run docker.io/<NAMESPACE>/codex-tools:1.0.0 --name codex-tools-fix \
    --kit-arg codex-tools.lint_mode=fix
```

- `name=value` applies to every selected kit declaring `name`; `<HANDLE>.<ARGUMENT>=<VALUE>`
  targets one kit and wins. Handle: last part of the repository name, the directory name, or the
  Git subdirectory name (else the repository name).
- `--kit-args-file <FILE>`: one `name=value` per line, handle prefixes allowed, blank lines and
  `#` comments ignored. Later files override earlier ones, `--kit-arg` overrides files, and the
  last repeated CLI key wins.
- Missing required values, unknown arguments, undeclared placeholders and invalid values fail
  before creation. For a published set, only the arguments its author exposed can change.
- Values are plain text: they land in shell history, sandbox state and unencrypted argument files.
  Never pass secrets; use stored credentials (`credentials.md`).

### Kit sets

`kind: set` lists published kits under `kits:` (for example `- ref: docker.io/sbx/codex:0.155.1`);
every `ref` must be a registry reference, never a local path or Git URL. A set has no Dockerfile
or `build:`: to add software, package it as a kit first.

- The build fails on a missing dependency, two kits declaring the same feature in `provides`, or
  more than one workload.
- It publishes as `kind: workload` with a workload, else `kind: mixin`, recording each component's
  image digest. A moved component tag changes nothing: rebuild, or pin with `digest` beside `ref`.
- Fix an argument under `ref` with `args: {mode: check}`, or expose it: define `lint_mode` on the
  set and pass `args: {mode: ${{ kit.args.lint_mode }}}`; users then pass `--kit-arg lint_mode=fix`.
- Run `sbx run <SET_REFERENCE> --name my-project`, or add a mixins-only set with `--kit`. In a set
  a later layer silently replaces a same-path file (with `--kit`, creation rejects collisions).

## Kit data: volumes and host directories

Declare storage in the kit; `sbx` allocates `512m` when `size` is omitted:

```yaml
capabilities:
  - type: com.docker.sandbox/volume@1
    config:
      path: /home/agent/.company-cli
      size: 1g
```

> [!WARNING]
> In a local sandbox only persistent kit volumes survive `sbx rm`, and only when the new sandbox
> reuses the same name, the same kit source and the same volume path. Everything else in the
> container filesystem is deleted: copy it out first. Tmpfs contents are discarded on stop.

- A published kit's tag or digest may change if its storage paths don't; a Git source keeps its
  repository and subdirectory, a local source its directory. Keep volume paths stable across
  releases. Volumes are create-time only: `sbx kit add` can't attach them.
- Host directory (local only): by default `sbx` manages a kit's host directory, shared by sandboxes
  with the same kit source and mount path. To choose your own, pass `--mount HOST:SANDBOX_PATH` at
  creation; it must exist and match a path the kit declares (`host-mount@1`). `sbx inspect` lists them.
- Sessions (local): `sbx run --rm claude --kit sbx/claude-sessions:1.0.0` and `sbx run --rm codex
  --kit sbx/codex-sessions:1.0.0` keep conversations across remove and recreate. Include the mixin
  each time; nothing is shared with an agent on your host.
- Cloud: `volume@1` paths get ordinary sandbox disk (tmpfs requests too). For persistence use cloud
  volumes (**Experimental**, `--cloud` only; `--volume` at creation only):

```console
$ sbx --cloud volume create dependency-cache
$ sbx --cloud create --name cloud-project \
    --volume dependency-cache:/workspace/cache claude
$ sbx --cloud volume ls
$ sbx --cloud volume inspect my-cache
$ sbx --cloud volume rm my-cache
```

One volume per sandbox, one sandbox per volume, snapshotted when the sandbox exits (the last to exit
wins). A new volume's root is owned by `root`: `sudo chown agent:agent <path>` inside. `sbx --cloud
volume rm` refuses volumes attached to active sandboxes. Details: `cloud.md`.

## Security knobs

> [!WARNING]
> Kits run install commands with root privileges inside the sandbox. Treat a third-party kit as code
> you run as root: read its descriptor (network rules, credentials, hooks) first, prefer signed
> images from publishers you trust, and keep the source allowlist narrow.

Kit policy lives in host settings (`sbx settings`; precedence and restarts: `configuration.md`).

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `kit.allowedSources` | JSON | `["docker.io/"]` | Permitted remote kit sources |
| `kit.allowLocalKits` | bool | `true` | Local directories, and v1/v2 ZIP files |
| `kit.requireSignature` | bool | `false` | Reject unsigned or untrusted kits, and ZIP kits |
| `kit.trustedSigners` | JSON | Docker employee identities | Signers whose signatures count |
| `kit.ignoreTransparencyLog` | bool | `false` | Accept private keyless signatures, no Rekor |

```console
$ sbx settings set kit.allowedSources '["docker.io/","github.com/docker/"]'
$ sbx settings set kit.allowLocalKits false
$ sbx settings set kit.trustedSigners \
    '[{"identity":"release-bot@example.com","issuer":"https://accounts.google.com"}]'
$ sbx settings set kit.trustedSigners '[{"key":"/path/to/cosign.pub"}]'
$ sbx settings set kit.requireSignature true
$ sbx settings set kit.ignoreTransparencyLog true
```

- Quote JSON so the shell passes it intact. A new array replaces the whole value: keep what you
  need, and put a key and an identity in one array to trust both.
- `kit.allowedSources` prefixes match on path-segment boundaries (`github.com/myorg/` doesn't admit
  `github.com/myorg-other/`); `["*"]` allows any remote source. Until its publisher is listed, a
  Git kit fails with a "source not in allowlist" error.
- Trusted signers alone require nothing. With `kit.requireSignature` on, `sbx` rejects unsigned
  kits, signatures matching none of your signers, and ZIP kits, for kits loaded from a local
  directory, Git or an OCI registry. Local kits get no exemption. Admin constraints still apply.
- Default signer policy: Docker employee identities ending in `@docker.com`, attested by Google's
  issuer. A keyless signer needs both `identity` and `issuer`.
- `kit.ignoreTransparencyLog` fits private kits signed keyless with `--tlog-upload=false`, whose
  signatures carry a timestamp-authority timestamp instead. It doesn't weaken signer verification
  and has no effect on public-key verification.

> [!WARNING]
> v0.55.0 no longer reads `DOCKER_SANDBOXES_KIT_ALLOWED_SOURCES`, `DOCKER_SANDBOXES_KIT_ALLOW_LOCAL`,
> `DOCKER_SANDBOXES_KIT_IGNORE_TLOG`, `DOCKER_SANDBOXES_KIT_REQUIRE_SIGNATURE` and
> `DOCKER_SANDBOXES_KIT_TRUSTED_SIGNERS`. Save each override with `sbx settings set <key> <value>`
> before upgrading: without a saved setting or administrator policy, signatures are optional and
> local kits are allowed, and restrictions set only through those variables lapse.

A signature covers the kit's own content (v2: `spec.yaml` and `files/`), not image tags or anything
its install and startup commands download: pin those by digest or checksum. And storing a secret
(`sbx secret set <service>`) never grants a kit the right to use it: you also approve the kit's
request, as a credential binding (`credentials.md`).

## Author a v3 kit

- The directory carries the kit's name; descriptor and Dockerfile share a filename stem
  (`my-kit.yaml` with `my-kit.dockerfile`). You can instead write the Dockerfile inline under
  `build: |`, select one with `dockerfile:`, or embed the descriptor in a Dockerfile comment.
- The first line, `# syntax=docker/sandbox-kit:3`, selects the kit build frontend: it reads both
  files and produces an image with the software, files and validated descriptor.
- The Dockerfile says what enters the image; capabilities say what `sbx` must do to prepare and run
  the sandbox. Docker alone never applies capability settings. `@1` is the capability's own
  version, unrelated to the kit format version and the `sbx` release.

### One complete mixin

A tool-state mixin from the patterns page: it ships a default configuration and gives the tool a
1 GB volume, seeded on first use.

```yaml
# syntax=docker/sandbox-kit:3
schemaVersion: "3"
kind: mixin

build: |
  FROM scratch
  COPY defaults.json /usr/share/company-cli/defaults.json

capabilities:
  - type: com.docker.sandbox/volume@1
    config:
      path: /home/agent/.company-cli
      size: 1g
  - type: com.docker.sandbox/lifecycle@1
    config:
      install:
        - command: |
            set -eu
            if [ ! -e /home/agent/.company-cli/config.json ]; then
              chown 1000:1000 /home/agent/.company-cli
              install -o 1000 -g 1000 -m 0644 /usr/share/company-cli/defaults.json \
                  /home/agent/.company-cli/config.json
            fi
          user: "0"
```

- `build:` is the Dockerfile. `FROM scratch` plus `COPY` ships only the added file.
- `volume@1` mounts persistent storage at `path`, hiding whatever the image had there: that is why
  the default lives elsewhere and is copied in by the hook.
- The `install` hook runs once at creation, before the agent. The `if` guard keeps a user's existing
  configuration; `user: "0"` runs it as root so it can `chown` the mount.
- Run it with a workload that has `chown` and `install`: `sbx run shell --name my-sandbox --kit
  ./my-kit`. After an edit, create a sandbox under another name.

### Network access, credentials, instructions, arguments

```yaml
capabilities:
  - type: com.docker.sandbox/network-policy@1
    config:
      runtime:
        allow: [api.my-service.com]
  - type: com.docker.sandbox/credential@1
    config:
      service: my-service
      phase: runtime
      apiKey:
        name: MY_SERVICE_TOKEN
        proxyManaged: true
        inject:
          - domain: api.my-service.com
            header: Authorization
            format: "Bearer %s"
```

- `runtime.allow` lists hosts reachable while the sandbox runs; Dockerfile downloads use the
  builder's network. `proxyManaged: true` puts a placeholder in the variable, and the host proxy
  inserts the key stored with `sbx secret set my-service` into that header for that domain.
- Network and credential access are separate: declare both. `sbx` doesn't use `inject[].scheme` in
  v3 kits.
- `args.<name>`: `default` or `required: true`; `enum` or `pattern`; optional `buildArg` naming the
  Dockerfile `ARG`. Reference `${{ kit.args.<name> }}`; `provides: ["claude@${{ kit.args.version }}"]`
  lets other kits state `requires` or `conflicts`.

### Hooks and generated files

- Timing: Dockerfile `RUN` and `COPY` at image build; lifecycle `install` once at sandbox creation,
  before the agent launches; lifecycle `files` right after install hooks; lifecycle `startup` at
  every sandbox start, alongside the agent.
- Startup hooks never delay the agent's launch: work that must finish first goes in the workload's
  entrypoint. Startup hooks replay at every start: make them idempotent.
- Install hooks get a limited environment: list extra names in the hook's `env`, such as
  `env: [WORKSPACE_DIR]` or `env: [SBX_AGENT]`. Startup hooks get the sandbox environment.
- `files` (`path`, `content`, `mode`) are written as UID 1000, to an absolute path (`$HOME` isn't
  expanded). In `content`, `${{ kit.env.NAME }}` inserts a container variable once; plain `$VAR`
  stays as written. In commands, use shell syntax such as `$WORKSPACE_DIR`.
- Give each command a short `description`: the progress row shows it (60 characters at most) with
  `kit=<name>` and `user=<uid>`. Hooks without `user` run as the agent user in the docs' examples;
  those installing packages or writing system paths set `user: "0"`.
- Install-phase credentials need their hosts in `install.allow`; a hook reading a credential
  variable needs that name in `env`.

### Capability support

Names carry the `com.docker.sandbox/` prefix. "Limited": `sbx` applies only part of the capability.

| Capability | Local | Cloud |
| --- | --- | --- |
| `network-policy@1`/`@2`, `credential@1` | v0.45.0 | Limited: install access kept after setup |
| `volume@1` | v0.45.0 | Limited: ordinary disk, no retention |
| `port@1` | v0.45.0 | Limited: IPv4 TCP only |
| `resources@1` | Limited: workload CPU, memory | Limited: required GPU request rejected |
| `host-mount@1` v0.50.0, `long-running@1` v0.47.0 | Yes | Unsupported |
| `git-identity@1`, `ssh-agent@1`, `privileged@1` v0.48.0 | Yes | Unsupported |
| `agent-skills@1`, `agent-skill@1` v0.48.0, `kit-registry@1` | Yes | Unsupported |
| `agent-context@2` v0.51.0 | Yes | Limited: mixins can't set `directory` |
| `agent-sessions@1` | Declared only | Declared only |
| `agent-interactive-sessions@1`, `usb-device@1` | Unsupported | Unsupported |

- `sbx@1`, `lifecycle@1`, `agent-context@1` and all "Yes" capabilities start at v0.45.0 unless
  noted. No MCP capability is documented on these pages; see `mcp-gateway.md`.
- `resources@1` goes on the workload; its `gpu` field doesn't select GPUs. Users override with
  `--cpus` and `--memory`.
- `long-running@1` (no `config`) keeps a local sandbox running like `sbx run --detach`; cloud
  refuses a kit that requires it. Set `optional: true` on a capability the kit also works without.
- Capability groups (v0.48.0 and later) need every capability available: an optional group is
  skipped whole, a required one blocks creation. `port@1` `family`: `ipv4`, `ipv6` or `dual`.
- Creation-only settings, which `sbx kit add` can't add: credentials, ports, resources, volumes,
  generated files, host-level deny rules.

### Base images

- Built-in agents are Debian-based kits at `docker.io/sbx/<NAME>:latest`: add tools with mixins.
- Docker templates, `docker/sandbox-templates:<variant>` (older Ubuntu images, non-root `agent`
  user with sudo): `claude-code`, `claude-code-minimal`, `codex`, `copilot`, `cursor-agent`,
  `devin`, `docker-agent`, `droid`, `kiro`, `opencode`. A `-docker` suffix adds Docker Engine and
  needs privileged mode. Docker rebuilds only the `claude-code`, `claude-code-minimal`, `gemini`,
  `claude-code-docker` and `gemini-docker` variants.
- Without an agent: `docker.io/sbx/shell-image:latest`, or `docker.io/sbx/shell-docker-image:latest`.
- Your own Linux image needs `curl`, `git`, CA certificates, `/bin/sh`, `/bin/bash`, an `agent` user
  (UID 1000, home `/home/agent`, in `/etc/passwd`, `USER agent`) and an `ENTRYPOINT` or `CMD`.
- `WORKDIR` doesn't choose the mount point: without a mounted workspace `sbx` uses the image's
  absolute `WORKDIR`, else `/home/agent/workspace`.

### Build an agent workload: the flow

The tutorial builds a v3 Claude Code workload on Red Hat UBI 9. It needs `sbx`, Docker with
Buildx, and an Anthropic API key.

1. As `root`, install `bash`, `ca-certificates`, `curl`, `git`, then create `agent` (UID and GID
   1000) owning `/home/agent`, with `workspace`, `.local`, config and state directories.
2. Trust: `sbx` adds the proxy CA under `/usr/local/share/ca-certificates`. On UBI, copy the bundle
   there and point `SSL_CERT_FILE`, `CURL_CA_BUNDLE`, `REQUESTS_CA_BUNDLE`, `NODE_EXTRA_CA_CERTS`
   at it.
3. Create an agent-owned `/etc/sandbox-persistent.sh`, source it from `/etc/profile.d/` and
   `.bashrc`, and set `BASH_ENV` to it: the agent is launched by non-interactive Bash, which reads
   neither login profiles nor `.bashrc`.
4. As `agent` (root installers land in `/root/`), install the agent, then set
   `WORKDIR /home/agent/workspace`, the `ENTRYPOINT` and `CMD []`.
5. Descriptor: `kind: workload` with `args`, `provides`, `sbx@1`, `network-policy@1`,
   `credential@1`, `lifecycle@1` writing a settings file, `agent-context@1`.
6. `sbx secret set anthropic`, then `sbx run --name claude-team ./claude-team`; approve the request.

### Tool mixins and patterns

- A mixin adds files only; the workload keeps its launch command, user and working directory, so
  check it has the libraries and shell your tool needs. Two kits providing the same feature
  (`claude`) conflict. Keep a tool's network rules and credential in its mixin.
- Internal CA: copy the `.crt` into `/usr/local/share/ca-certificates/` and run an install hook
  `update-ca-certificates` as `user: "0"`.
- Development service: declare `com.docker.sandbox/api@1` with `config.operation: ports.publish`
  and `approval: none`; inside, POST `[{"sandbox_port":8080}]` to `${HTTP_PROXY%/}/_sbx/api/ports`.
  The loopback-only ephemeral host port vanishes when the sandbox stops.

## Build, debug, inspect

No `sbx` validation command is documented for v3 kits: the Buildx build validates the descriptor,
and so does sandbox creation. `sbx kit validate` and `inspect` cover v1/v2 artifacts (next but one).

```console
$ docker buildx build -f my-kit/my-kit.yaml -t my-kit:dev my-kit/
$ sbx kit builder status
$ sbx kit builder history ls
$ sbx kit builder history logs 3b6l9x      # trace and inspect take the same record
$ sbx kit builder history export 3b6l9x --output build.dockerbuild
```

`sbx kit builder` is **(Experimental)**. Each `history` subcommand runs the matching
`docker buildx history` command inside the builder sandbox, arguments passed through verbatim.
`sbx kit builder rm --force` drops the builder and its build cache (recreated by the next source
build); `sbx kit builder history rm --yes 3b6l9x` drops a record.

```console
$ sbx exec my-sandbox cat /var/log/sbx-kits/my-kit/install-0.log
$ sbx exec my-sandbox cat /var/log/sbx-kit-startup.log
$ sbx -D create --name my-sandbox shell --kit ./my-kit
$ sbx exec <SANDBOX> -- which <TOOL>
$ sbx policy log
```

- `sbx create` and `sbx run` print one row per kit operation: ✓ with elapsed time or ✗ with the
  exit code, plus `kit=` and `user=`. A failed install shows its last 40 lines and a `docker run
  --rm -u 0 <base-image> sh -c '...'` line that reproduces it in plain Docker, outside the sandbox
  policy. Iterate there; if it works there, check the kit's network rules.
- Full logs: `/var/log/sbx-kits/<kit>/install-<n>.log` (`<n>` counts from 0) and
  `/var/log/sbx-kit-startup.log`. `sbx -D` streams all install output and prints the startup log.
  A failing startup command stops the later ones and warns; the sandbox stays usable.
- Host-side kit output is filtered (credential shapes become placeholders such as
  `<GITHUB_TOKEN>`): a guard against accidental echoes, not against crafted output. The install
  log inside the sandbox keeps raw output. `sbx policy log` shows blocked hosts and their rules.

| Symptom | Fix |
| --- | --- |
| Names don't resolve, or HTTP 403 from the proxy | Add the mirror to `install.allow` of `network-policy@1` |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another install holds the dpkg lock: retry later |
| `exec: <tool>: not found` at startup | Its install failed: fix that first |
| `Permission denied`, row shows `user=1000` | `user: "0"`, or write to an agent-owned path |

## Distribute

```console
$ docker login
$ docker buildx build ./my-kit -f ./my-kit/my-kit.yaml \
    -t docker.io/<NAMESPACE>/my-kit:1.0.0 --push
$ docker buildx build ./my-kit -f ./my-kit/my-kit.yaml \
    --platform linux/amd64,linux/arm64 -t docker.io/<NAMESPACE>/my-kit:1.0.0 --push
$ sbx kit sign docker.io/<NAMESPACE>/my-kit:1.0.0
$ sbx kit verify docker.io/<NAMESPACE>/my-kit:1.0.0 \
    --certificate-identity <SIGNER_IDENTITY> \
    --certificate-oidc-issuer <ISSUER_URL>
```

- v3 kits ship as OCI images built with Docker Buildx (a set: same command, its descriptor to
  `-f`). Push before use: `sbx` can't use an image only in your host Docker store. A kit argument
  that feeds a build argument is passed as `--build-arg version=<CLAUDE_VERSION>`.
- Recipients need the registry in `kit.allowedSources` and, for private images, host-only pull
  credentials: `sbx secret set --registry <host>` outside Docker Hub, where `sbx` reuses the
  `sbx login` session.
- Git source: commit the kit directory and share
  `git+https://github.com/<ORG>/<REPOSITORY>.git#ref=<COMMIT>&dir=my-kit`. v3 source and Git kits
  can't be signed: publish an OCI image when signatures are required.
- Signing (`sbx kit sign`, `verify`, `provenance`: **(Experimental)**) is keyless by default (Fulcio
  plus Rekor) and needs an OIDC token: automatic in a detected CI, else `--identity-token-file`
  (preferred over `--identity-token`, exposed in process arguments), else a browser login.
  Key-based: `--key cosign.key` to sign, `--key cosign.pub` to verify.
- `--tlog-upload=false` keeps a private keyless signature off the public Rekor transparency log and
  needs a timestamp authority; verify with `--insecure-ignore-tlog` or `kit.ignoreTransparencyLog`.
- `sbx kit push` attaches a SLSA provenance attestation (content digests, declared sandbox image,
  source commit). `sbx kit provenance <ref>` prints it, UNSIGNED unless pushed with `--sign`.

## v1 and v2 kit artifacts

Every `sbx kit` command is **(Experimental)**. `pack`, `push` and `pull` are for v1 and v2 only.

| Command | Does |
| --- | --- |
| `sbx kit validate <ref>` | Checks a directory, ZIP or Git kit is well-formed |
| `sbx kit inspect <ref>` | Shows details: `--json`, `--format`, `--resolved`, `--offline` |
| `sbx kit pack <dir> -o <file.zip>` | Validates a `spec.yaml` directory, writes a ZIP |
| `sbx kit push <dir> <ref>` | Pushes to an OCI registry, attaches provenance; `--sign` |
| `sbx kit pull <ref> [-o <file>]` | Downloads `.zip` (v1) or `.tar.gz` (v2) |
| `sbx kit add <SANDBOX> <ref>` | Adds a v2 mixin to an existing sandbox (recreates it) |

- A kit with required arguments is invalid until they're supplied: pass the same `--kit-arg`.
- `--offline` (local directory or ZIP only) skips the kit policy, so `validate` and `inspect` need
  neither the daemon nor a sign-in. It doesn't prove the kit may load.
- `pull` and `push` use the `sbx login` session on Docker Hub, `sbx secret set --registry`
  credentials elsewhere, and fall back to the Docker credential store.
- `sbx kit add` keeps kit-owned volumes and workspace data, accepts only `environment.variables`,
  `setup.install`, `setup.startup` and `permissions.network.allow`, and rejects static files.

> [!NOTE]
> The v3 "Use kits" page says `sbx kit add` can't add mixins to an existing v3 sandbox: choose
> mixins at creation. The capability page lists the v3 settings it can't apply. Create the sandbox
> with all its kits unless `sbx kit add --help` for the installed version says otherwise.

V2 essentials:

- `kind: sandbox` declares a `sandbox:` block unless it `extends:`; `mixin` declares neither that,
  `extends:` nor `mixins:`. `mixins:` and `sandbox.build` are parsed but have no runtime support.
- `setup.install` strings run through `sh -c` as root (`"0"`) by default, starting in the image's
  `WORKDIR`, which isn't necessarily the workspace. `setup.startup` is a string array without a
  shell, run as `"1000"`, at every start: idempotent, and it never delays the agent.
- Creation order: network and environment, `files/home/`, `setup.install`, `setup.files`, startup
  registration, then `files/workspace/`. An install command can use `files/home/` only.
- `${WORKDIR}` is a placeholder valid only in `setup.files[].content`; `$WORKSPACE_DIR` expands only
  in a shell; `WORKDIR` is the image's working directory.
- Never target an agent's sandbox-managed config files (`~/.claude.json`,
  `~/.claude/settings.json`, `~/.codex/config.toml`, ...). Don't set `DASH_`, `SBX_`, `DOCKER_`.
- Network: `permissions.network.allow` and `deny` (deny wins, also across kits). Only exact hosts,
  host and port, and `*.example.com` are enforced; `**.example.com`, port ranges, `*`, CIDR aren't.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when
the installed version differs. CLI-only facts come from the v0.55.0 `--help` tree.

- Kits overview — https://docs.docker.com/ai/sandboxes/customize/
- Use kits — https://docs.docker.com/ai/sandboxes/customize/use-kits/
- Kits v2 — https://docs.docker.com/ai/sandboxes/customize/kits-v2/
- Author kits — https://docs.docker.com/ai/sandboxes/customize/author/
- Base images — https://docs.docker.com/ai/sandboxes/customize/author/base-images/
- Workload tutorial — https://docs.docker.com/ai/sandboxes/customize/author/build-an-agent/
- Capability support — https://docs.docker.com/ai/sandboxes/customize/author/capabilities/
- Debug a kit — https://docs.docker.com/ai/sandboxes/customize/author/debug/
- Build and distribute — https://docs.docker.com/ai/sandboxes/customize/author/distribute/
- Kit sets — https://docs.docker.com/ai/sandboxes/customize/author/kit-sets/
- Authoring patterns — https://docs.docker.com/ai/sandboxes/customize/author/patterns/
- Tool mixin tutorial — https://docs.docker.com/ai/sandboxes/customize/author/tool-mixins/
- Release notes 0.55.0 — https://docs.docker.com/ai/sandboxes/release-notes/
- Kit settings — https://docs.docker.com/ai/sandboxes/configuration/settings/
- Services declared by kits, bindings — https://docs.docker.com/ai/sandboxes/configuration/credentials/
- Environment files — https://docs.docker.com/ai/sandboxes/configuration/environment-files/
- Templates — https://docs.docker.com/ai/sandboxes/usage/
- Cloud volumes and kits — https://docs.docker.com/ai/sandboxes/cloud/usage/
- Root-privilege caveat — https://docs.docker.com/ai/sandboxes/security/
- Kit allowlist error — https://docs.docker.com/ai/sandboxes/troubleshooting/
