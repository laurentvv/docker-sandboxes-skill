# Credentials and secrets

Read this when the sandboxed agent needs an API key, a GitHub token, a registry login or any other secret;
when choosing how an agent authenticates; when a request from inside a sandbox fails although the key is
valid; or when deciding whether a value may go into an environment variable. Cloud sandboxes have a separate
setup, covered in [cloud.md](cloud.md). Per-agent flows are in [agents.md](agents.md).

## Contents

- [How injection works](#how-injection-works) — why the key never enters the sandbox
- [Choose the mechanism](#choose-the-mechanism) — stored secret, custom secret, OAuth, registry
- [Stored secrets](#stored-secrets) — `sbx secret set`
- [Built-in services](#built-in-services) — service names, environment variables, API domains
- [Dynamic sources](#dynamic-sources) — `--ref` (1Password, AWS Secrets Manager), `--command`
- [Import from the environment](#import-from-the-environment) — `sbx secret import`
- [List and remove secrets](#list-and-remove-secrets)
- [Custom secrets (experimental)](#custom-secrets-experimental) — `sbx secret set-custom`
- [Registry credentials](#registry-credentials) — pull templates, kits and images
- [Credential bindings for kits](#credential-bindings-for-kits) — approvals in `credentials.yaml`
- [SSH agent](#ssh-agent) — Git over SSH and commit signing
- [Rules that keep secrets out of the sandbox](#rules-that-keep-secrets-out-of-the-sandbox)
- [Recipe for CI](#recipe-for-ci)

## How injection works

A proxy on the host intercepts the sandbox's outbound HTTPS requests. For each request it decides whether it
matches a service that the agent's kit declares, which header to write, and which value to inject. The kit
declares the match and the header; you provide the value on the host with `sbx secret`. The real value never
enters the sandbox: the agent sees only a sentinel such as `proxy-managed`.

Consequences worth knowing before debugging anything:

- Injection needs **HTTPS**. Plain-HTTP requests follow network policy but carry no host credential. Managed
  OAuth exchanges over HTTP are rejected with `403`. Switch the endpoint to HTTPS.
- Only the **forward proxy** injects. A request that left through the `transparent` path carries no
  credential — check the `PROXY` column of `sbx policy log` (see [network-policy.md](network-policy.md)).
- When several sources hold a value for the same service, the stored secret wins, and a sandbox-scoped
  secret wins over the global one.

## Choose the mechanism

| Need | Use |
| --- | --- |
| A built-in or kit-declared service | [Stored secret](#stored-secrets): `sbx secret set <service>` |
| The value must appear in an environment variable the agent validates, or the service model does not fit | [Custom secret](#custom-secrets-experimental) (experimental) |
| The agent supports it (Claude Code, Codex, Cursor, Droid) | OAuth: the sign-in flow runs on the host and the token never enters the sandbox |
| Pulling templates or kits from a private registry, pushing images from the sandbox | [Registry credential](#registry-credentials) |

## Stored secrets

`sbx secret set` stores a value or a dynamic source in the OS keychain, keyed by a service identifier.
Built-in agents declare a fixed set of services; custom kits declare their own.

```console
$ sbx secret set anthropic                     # prompts for the value
$ sbx secret set openai --sandbox my-sandbox   # scope it to one sandbox
```

Service secrets are global by default, so every sandbox can use them. Adding, updating or removing one takes
effect in existing local sandboxes without a restart, including secrets defined with `--command` or `--ref`.

Where the values live: the system Keychain on macOS, Windows Credential Manager on Windows, and the Secret
Service of the desktop keyring on Linux. On Linux hosts without a running Secret Service (headless servers,
some WSL setups) `sbx` falls back to a permission-protected file under
`$XDG_CONFIG_HOME/com.docker.sandboxes` (default `~/.config/com.docker.sandboxes`) and prints
`No keychain detected`. Any process that can read that file can read the secrets, so treat the directory as
sensitive. Secrets whose names start with `mcp:` belong to the [MCP gateway](mcp-gateway.md) and stay on the
host.

Agents are pre-configured to use proxy-managed credentials: do not set API keys by hand inside the sandbox.
When a custom template requires an environment variable such as `OPENAI_API_KEY` to exist before the agent
starts, set it to the placeholder `proxy-managed`.

## Built-in services

`sbx secret import` reads the listed variables, and the proxy injects the stored value into requests to the
listed domains.

| Service | Environment variables | API domains |
| --- | --- | --- |
| `anthropic` | `ANTHROPIC_API_KEY` | `api.anthropic.com`, `console.anthropic.com`, `claude.ai`, `mcp-proxy.anthropic.com` |
| `cursor` | `CURSOR_API_KEY` | `api2.cursor.sh`, `api3.cursor.sh`, `repo42.cursor.sh`, `cursor.com` |
| `droid` | `FACTORY_API_KEY` | `api.factory.ai`, `app.factory.ai`, `relay.factory.ai` |
| `github` | `GH_TOKEN`, `GITHUB_TOKEN` | `api.github.com`, `github.com`, `raw.githubusercontent.com`, `gist.github.com`, `copilot.github.com`, `api.githubcopilot.com` |
| `google` | `GOOGLE_API_KEY` | `generativelanguage.googleapis.com`, `oauth2.googleapis.com`, `aiplatform.googleapis.com`, `vertexai.googleapis.com` |
| `groq` | `GROQ_API_KEY` | `api.groq.com` |
| `mistral` | `MISTRAL_API_KEY` | `api.mistral.ai` |
| `nebius` | `NEBIUS_API_KEY` | `api.studio.nebius.com`, `api.tokenfactory.nebius.com` |
| `openai` | `OPENAI_API_KEY` | `api.openai.com`, `openai.com`, `chatgpt.com`, `www.chatgpt.com` |
| `openrouter` | `OPENROUTER_API_KEY` | `openrouter.ai` |
| `xai` | `XAI_API_KEY` | `api.x.ai` |

The `github` service makes `gh` work inside the sandbox (pull requests, issues, API calls):

```console
$ sbx secret set github --command 'gh auth token'
```

It does not cover `npm.pkg.github.com`; see the recipe under
[Custom secrets](#custom-secrets-experimental).

For a service a kit declares, use the identifier from the kit's documentation: `sbx secret set my-service`.
There is no separate registration; approve the kit's credential request when prompted (see
[Credential bindings](#credential-bindings-for-kits)).

## Dynamic sources

A dynamic source stores a reference or a command instead of the value. Resolution and caching happen on the
host, and the sandbox still sees only the placeholder.

```console
$ sbx secret set anthropic --ref 'op://Work/Anthropic/credential'
$ sbx secret set openai \
    --ref 'arn:aws:secretsmanager:us-west-2:123456789012:secret:openai-api-key'
$ sbx secret set github --command 'gh auth token'
```

- The `op` or `aws` CLI must be installed and authenticated on the host, and its directory must be an
  **absolute** entry of the host `PATH` (empty and relative entries are ignored). Set `OP_ACCOUNT` or
  `AWS_PROFILE` when running `sbx secret set` to pin an account or profile.
- Resolution and verification run in a fresh temporary directory on the host, outside the project. Use
  absolute paths for provider configuration, and configure version managers such as asdf or mise globally
  rather than per project.
- `--command` is replayed by the daemon through the host shell, and its text is stored: never embed a secret
  in it (shell history, process listings). Run a helper by name from an absolute `PATH` entry, by absolute
  path, or `cd` to its directory inside the command.
- Resolved values are cached for 55 minutes by default. `--refresh 30m` changes the duration;
  `--refresh on-demand` resolves for every use.
- `sbx` verifies the source when you register it and hides the resolver's stderr. `--no-verify` stores a
  source that cannot be resolved right now; `--show-error` reveals the resolver's error while debugging
  (it can contain sensitive data). The two cannot be combined.
- `--ref` and `--command` are mutually exclusive and cannot be combined with `--token`, `--oauth` or
  `--registry`.

## Import from the environment

```console
$ sbx secret import               # scans the environment for built-in services, confirms each
$ sbx secret import openai
$ sbx secret import --all         # no prompts; existing entries untouched
$ sbx secret import openai --force
$ sbx secret import --dry-run
```

## List and remove secrets

```console
$ sbx secret ls
$ sbx secret ls --sandbox my-sandbox
$ sbx secret ls --service github
$ sbx secret ls --json            # or -q for names only
$ sbx secret rm github
$ sbx secret rm github --sandbox my-sandbox   # the global secret, if any, applies again
```

`sbx secret rm` fails when nothing matches, so list before removing in scripts. `sbx reset` deletes every
stored secret; `sbx reset --preserve-secrets` keeps them.

## Custom secrets (experimental)

Custom secrets are keyed on one or more target domains, an environment variable name and optional request
headers, for services the model does not fit. Prefer the service flow whenever a kit offers it.

```console
$ printf '%s' "$API_KEY" | sbx secret set-custom \
    --host api.example.com \
    --env API_KEY \
    --header X-Api-Key \
    --value-stdin
```

Inside the sandbox `API_KEY` holds a generated placeholder (`sbx-cs-<rand>`). When a process sends an HTTPS
request to one of the hosts and the placeholder appears in a bound request header, the proxy swaps in the
real value. Headers only, never bodies.

- Values must be at least eight characters long, including values from dynamic sources.
- `--header` is repeatable. Without it, local secrets use the headers listed in the setting
  `secret.custom.defaultHeaders` (common authentication headers such as `Authorization` and `X-Api-Key`).
  Since v0.55.0 a secret is substituted only into headers it is explicitly bound to, or into the default list
  when it has no binding: bind another header explicitly. Proxy-controlled headers such as `Host` and
  `Content-Length` are rejected.
- To change only the headers, find the placeholder with `sbx secret ls` and pass it with `--placeholder`
  (add `--sandbox` for a scoped secret): the value, hosts and variable stay.
- Repeat `--host` for several domains. Patterns follow the network-rule syntax: `*` for one label, `**` for
  any depth.
- List with `sbx secret ls --host <host>`, `--env-name <VAR>`, `--placeholder <PLACEHOLDER>`,
  `--sandbox <name>`.
- `--value`, `--token`, `--value-stdin`, `--ref` and `--command` supply the value: `--value-stdin` cannot be
  combined with the others; `--ref` and `--command` cannot be combined with `--value` or `--token`. Dynamic
  custom secrets resolve on demand by default; `--refresh <duration>` caches them.
- When the proxy inserts a custom secret, it masks the value in the response headers and body (also in
  JSON-escaped, percent-encoded and base64 forms). The masking is best effort: WebSockets are not inspected,
  and a service that splits the value defeats it. Masked requests return `502` instead of partial (`206`)
  responses.
- If a kit's credential approval blocks the route, the proxy strips `Authorization` and `x-api-key`; custom
  secrets placed in those headers go with them.

Recipe: private npm packages from GitHub Packages. Register the token source for the sandbox, then use the
printed placeholder, not the token, in the sandbox:

```console
$ sbx secret set-custom \
    --sandbox my-sandbox \
    --host npm.pkg.github.com \
    --env NODE_AUTH_TOKEN \
    --command 'gh auth token'
```

Set `NODE_AUTH_TOKEN` to the placeholder for an agent session with `sbx run -e`, or in
`/etc/sandbox-persistent.sh` for future sessions, and reference it literally in the project's `.npmrc`:

```ini
@my-org:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

## Registry credentials

Registry credentials authenticate pulls of templates and kits from private OCI registries, and can let the
agent run `docker pull` and `docker push` from inside the sandbox through the proxy. For Docker Hub, `sbx`
reuses the `sbx login` session and no secret is needed; for other registries (GitHub Container Registry, ECR,
ACR, a self-hosted Nexus), store one:

```console
$ gh auth token | sbx secret set --registry ghcr.io --password-stdin
$ echo "$ACR_PASSWORD" | sbx secret set \
    --registry myregistry.azurecr.io \
    --username myuser \
    --password-stdin
$ gh auth token | sbx secret set --all-sandboxes --registry ghcr.io --password-stdin
$ gh auth token | sbx secret set --sandbox my-app --registry ghcr.io --password-stdin
```

The scope decides where the credential is used:

| Scope | Pull templates and kits on the host | Registry login from inside sandboxes |
| --- | --- | --- |
| No scope flag (host-only) | Yes | No |
| `--all-sandboxes` | Yes | Every sandbox **created after** the secret was stored |
| `--sandbox <name>` | Yes | That sandbox only, even if it already exists |

All-sandboxes credentials are not picked up by existing sandboxes: use a sandbox-scoped one for those, and
prefer the sandbox scope in general to limit exposure. The value always stays on the host.

A self-hosted registry that authenticates through another host needs that endpoint trusted explicitly. The
URL must be HTTPS and match host and path exactly, with no query string or embedded credentials:

```console
$ echo "$GITLAB_PAT" | sbx secret set --sandbox my-app \
    --registry registry.example.com \
    --username "$GITLAB_USER" \
    --registry-auth-endpoint https://gitlab.example.com/jwt/auth \
    --password-stdin
```

Remove with `sbx secret rm --registry ghcr.io -f` (host-only and all-sandboxes entries),
`sbx secret rm --all-sandboxes --registry ghcr.io -f` (all-sandboxes only) or
`sbx secret rm --sandbox my-sandbox --registry ghcr.io -f`.

`sbx kit pull` and `sbx kit push` use the `sbx login` session for Docker Hub, these credentials for other
registries, and fall back to the Docker credential store. Version 3 kits are published with Buildx, which
uses the credentials from `docker login` (see [kits.md](kits.md)).

## Credential bindings for kits

Kits shipped with `sbx` need no separate approval. Other kits ask you to approve the credentials they request
and the domains that may receive them. Approvals live in `credentials.yaml`, at
`~/.config/sbx/credentials.yaml` or `%APPDATA%\sbx\credentials.yaml`, one entry per service with separate
domain lists for API keys and OAuth. The file stores approvals, never values. An entry with both lists empty
grants nothing.

```yaml
bindings:
  anthropic:
    apiKey:
      domains: [api.anthropic.com]
  github:
    apiKey:
      domains: [api.github.com, github.com]
```

In CI or with `--detach` nobody can answer the prompt, and the sandbox **starts with the credential withheld**
(`sbx` prints a warning rather than failing). Run the kit interactively once, or write the entry, before
running unattended. A kit that extends a built-in agent needs approval for the inherited credentials too.

## SSH agent

SSH agent forwarding is on by default: private keys stay on the host, and processes inside the sandbox can
request authentication and signatures (Git over SSH, SSH commit signing). `sbx` uses the `SSH_AUTH_SOCK` of
the client that creates, starts or joins the sandbox. For a stable socket, such as the 1Password SSH agent:

```console
$ sbx settings set ssh.agentSocketPath "$SSH_AUTH_SOCK"
$ sbx daemon restart
```

`ssh.agentForwardingEnabled` switches forwarding off. Restart the daemon after changing either setting so
existing sandboxes pick it up. Outbound SSH still follows network policy. Custom templates need `socat` for
the forwarded socket to work; Docker-provided templates include it. Signing setup is in
[workflows.md](workflows.md#git-details).

## Rules that keep secrets out of the sandbox

- Environment variables (`-e`, `--env-file`, `/etc/sandbox-persistent.sh`) are readable by every process in
  the sandbox. Use them for configuration, and `sbx secret` for credentials.
- `--value "$API_KEY"` and `--token` put the secret in process arguments and shell history. Prefer the
  prompt, `--value-stdin` or `--password-stdin`, `--ref` or `--command`.
- A secret written inside a sandbox is captured by `sbx template save` and shared with everyone who gets the
  template.
- Credential helpers and the host temporary directory must stay outside writable sandbox mounts; an agent
  able to rewrite a helper controls what it prints.
- Do not point `SSL_CERT_FILE` and similar variables at a private CA: it breaks the trust the credential
  proxy depends on. Install the CA in the system trust store instead (see
  [troubleshooting.md](troubleshooting.md#certificate-errors-behind-a-tls-inspecting-proxy)).

## Recipe for CI

```console
$ echo "$DOCKER_PAT" | sbx login --username <your-docker-id> --password-stdin
$ sbx secret import --all
$ sbx secret set anthropic --force -t "$ANTHROPIC_API_KEY"
```

The personal access token needs at least Read scope. `--force` overwrites an existing entry. `-t` exposes the
value in the runner's process arguments, which is acceptable on an ephemeral runner only.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when the
installed version differs.

- Manage credentials — https://docs.docker.com/ai/sandboxes/configuration/credentials/
- Authenticate command-line tools — https://docs.docker.com/ai/sandboxes/workflows/authentication/
- CI and headless use — https://docs.docker.com/ai/sandboxes/workflows/automation/
- Release notes 0.55.0 (custom secret headers) — https://docs.docker.com/ai/sandboxes/release-notes/
