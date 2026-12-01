# MCP gateway

Read this when connecting MCP (Model Context Protocol) servers to a sandboxed coding agent: registering
servers on the host, OAuth and header secrets, static versus dynamic mode, adding or removing a server on a
running sandbox, and what an organization can govern. Cloud sandboxes configure MCP in the Docker Agentic
Platform instead — see [cloud.md](cloud.md). Supported agent integrations are listed in
[agents.md](agents.md).

## Contents

- [How the gateway works](#how-the-gateway-works) — one endpoint for the agent, host-side management
- [Prerequisites](#prerequisites)
- [Register a server](#register-a-server) — `sbx mcp add`, remote URL, local stdio, Docker Hardened Images
- [Custom request headers](#custom-request-headers) — API-key headers with `mcp:` secrets
- [Authorize OAuth-backed servers](#authorize-oauth-backed-servers) — flows, scopes, pre-registered clients
- [Static and dynamic mode](#static-and-dynamic-mode) — `--static-mcp`, discovery tools
- [Add or remove a server on a running sandbox](#add-or-remove-a-server-on-a-running-sandbox) — `mcp load`, `mcp unload`
- [Manage registrations](#manage-registrations) — `ls`, `inspect`, `rm`
- [Built-in gateway tools](#built-in-gateway-tools) — what the agent can call on its own
- [Governance](#governance) — organization MCP policies
- [Troubleshooting](#troubleshooting)

## How the gateway works

Every sandbox gets one MCP gateway endpoint. Supported agent integrations read it at startup and register it
with the agent, so the agent inside the sandbox sees a single MCP connection while `sbx` manages servers,
OAuth credentials and lifecycle on the host. This is not the agent's own MCP configuration: servers are
registered once on the host and reused across sandboxes.

Where a server runs depends on how it is registered:

- **Remote endpoint URL**: the server runs remotely; the gateway connects to it.
- **Registry or manifest metadata with `--local`**: describes an OCI-packaged stdio server; `sbx` resolves
  the image and runs it on the host with Docker (Docker must be installed and running).
- **Explicit command**: a stdio process launched on the host.

> [!WARNING]
> Local stdio servers run on the host, outside sandbox isolation. A command that starts a Docker container
> uses host Docker isolation, and the process can reach host files, host network resources and credentials
> available to it. Register only servers you trust, and avoid mounting host paths or passing credentials
> unless the server needs them.

> [!NOTE]
> The Docker Sandboxes MCP gateway is separate from the Docker Desktop MCP Toolkit; their server settings
> are not shared.

If a `--url` hostname resolves to a private, loopback, link-local or cloud-metadata address, `sbx` registers
the server but warns. Register only URLs you trust — fetching a manifest from an untrusted URL can expose
internal services, and DNS rebinding can redirect a checked hostname. `--skip-ssrf-check` suppresses both the
URL check and the OAuth metadata checks; use it only when you trust the MCP host, the OAuth provider and all
redirect destinations.

## Prerequisites

`sbx login` done; an agent integration that configures MCP at startup (Claude Code, Codex, Devin, Kiro or
OpenCode); for OAuth servers without Dynamic Client Registration, a client registered with the provider; and
host Docker for `--local --url` registrations that resolve to OCI packages and for explicit
`--command docker ...` registrations.

## Register a server

`sbx mcp add` records a server definition on the host; it does not attach the server to any sandbox. Expose
it with `--static-mcp` at creation or `sbx mcp load` on a running sandbox. Names accept letters, numbers,
dots, hyphens and underscores; `none` is reserved.

```console
$ sbx mcp add notion --url https://mcp.notion.com/mcp     # remote; OAuth flow starts if needed
$ sbx mcp ls                                              # transport, status, gateway, details
$ sbx run claude --name mcp-demo --static-mcp notion      # sandbox with the server pre-loaded
```

Remote endpoints:

```console
$ sbx mcp add linear --url https://mcp.linear.app/mcp
```

Local stdio from registry or manifest metadata (must describe an OCI stdio package; `npm` and other
non-OCI types are rejected — register an explicit command instead):

```console
$ sbx mcp add fetch --local \
  --url https://registry.modelcontextprotocol.io/v0/servers/fetch-mcp/versions/latest
$ sbx mcp add opine --local --url https://example.com/mcp/opine/server.yaml
```

Local stdio from an explicit command (`--dir` sets the host working directory, only with `--command`):

```console
$ sbx mcp add playwright --command npx --args @playwright/mcp@latest
$ sbx mcp add local-image-server --command docker \
  --args "run,-i,--rm,your/image"
$ sbx mcp add local-fs --command node --args server.js --dir /srv/data
```

Docker Hardened Image references go straight in `--url`, with a tag or digest
(`dhi.io/<IMAGE>:<TAG>`, `dhi.io/<IMAGE>@sha256:<DIGEST>`):

```console
$ sbx mcp add fetch --url dhi.io/fetch-mcp:latest
```

## Custom request headers

`--header 'Name: value'` (repeatable, remote HTTP endpoints only — cannot combine with `--command` or
`--local`) sends custom headers, typically authentication. A `${placeholder}` in the value names a host
secret of the form `mcp:<server>:<placeholder>`; the gateway substitutes the stored value when a sandbox
connects. Credential headers such as `Authorization` must use a placeholder, and an explicit
`Authorization` header takes precedence over an OAuth access token. Quote values so the shell keeps the
placeholder; placeholders read host secrets, not environment variables.

```console
$ sbx mcp add acme --url https://mcp.acme.com/mcp \
  --header 'Authorization: Bearer ${api-key}' \
  --header 'Accept: application/json, text/event-stream'
$ sbx secret set mcp:acme:api-key
$ sbx run claude --name acme-demo --static-mcp acme
```

Header secrets are global (no `--sandbox`) and need a stored value: `--ref` and `--command` dynamic sources
are not supported. `sbx mcp inspect acme` shows the header templates and whether their secrets are set,
never the values. An automatically managed `:endpoint` record (such as `mcp:acme:api-key:endpoint`) binds
each secret to the server's URLs; after changing a server's endpoint, follow the CLI guidance to set the
secret again. Rotating means running `sbx secret set` with the same name. After setting, changing or
removing a header secret, restart the sandbox or the daemon for an existing gateway: a live connection keeps
its previous value, and a server skipped for a missing secret is not retried automatically. `sbx mcp rm`
keeps header secrets and prints the `sbx secret rm` commands to remove them.

## Authorize OAuth-backed servers

`sbx mcp add` starts the authorization flow by default; OAuth tokens stay in the host credential store.

```console
$ sbx mcp add notion --url https://mcp.notion.com/mcp --skip-auth   # register without authorizing
```

For a server without Dynamic Client Registration: publish-OAuth-metadata servers take `--client-id`; others
also take `--oauth-authorization-server` with a local file path or an HTTP(S) URL to an RFC 8414 metadata
document defining `authorization_endpoint` and `token_endpoint` (both flags require `--url`). A confidential
client has **no** `--client-secret` flag: store the secret first, under `mcp:<server>:client_secret`.
Without it, registration succeeds but authorization is skipped — store it, then run `sbx mcp auth <server>`.

```console
$ sbx mcp add slack --url https://slack.example.com/mcp --client-id <CLIENT_ID>
$ sbx secret set mcp:slack:client_secret
$ sbx mcp add serverx --url https://mcp.serverx.example/mcp \
  --oauth-authorization-server ./serverx-authorization-server.json \
  --client-id <CLIENT_ID>
```

Re-registering a name with a different client ID, issuer or token endpoint makes `sbx` refuse the previously
bound secret: verify the registration, set the secret again, remove the `:identity` binding, then authorize
(setting the secret alone does not clear the binding). Legacy `mcp:<server>.client_secret` names must be
re-set under the `mcp:<server>:client_secret` form.

```console
$ sbx secret set mcp:slack:client_secret
$ sbx secret rm mcp:slack:client_secret:identity
$ sbx mcp auth slack
```

Scopes: `--scope` (repeatable) on `sbx mcp add` records defaults; `sbx mcp auth <server> --scope` overrides
them for one authorization. Without `--no-scope`, `sbx` requests the first available set among: scopes given
to `mcp auth --scope`, recorded defaults, scopes the protected resource requires, then whichever of `openid`,
`email`, `profile`, `offline_access` the server advertises. Recorded defaults and resource-required scopes
also request `offline_access` when advertised, so a refresh token avoids re-authorizing; scopes passed
explicitly are used exactly as given. Refused scopes produce a suggestion (retry without them, or
`--no-scope`); `sbx` never retries automatically. `--no-scope` cannot combine with `--scope`.

`--resource` overrides the OAuth resource indicator (token audience) when the provider requires one; it must
have a scheme and host, no fragment, and changing it means removing and re-adding the registration. The
hosted gateway ignores it unless `--oauth-authorization-server` or `--client-id` routes authorization through
the host.

Host-side management — `--all` applies any of these to every registered OAuth-backed server:

```console
$ sbx mcp auth status notion            # granted, recorded and supported scopes; add --json for scripts
$ sbx mcp auth notion                   # (re-)authorize
$ sbx mcp auth rm notion                # remove the OAuth access token
```

## Static and dynamic mode

Every sandbox starts a gateway; `--static-mcp` at creation chooses the mode, and the choice persists across
restarts:

- **Static**: loads exactly the named servers (comma-separated or repeated flag), or none with
  `--static-mcp none` (case-insensitive, cannot combine with names, local sandboxes only). No discovery
  tools are exposed: the gateway does not offer `mcp-find`, `mcp-add` or `mcp-config-set` to the agent. A
  sandbox created with `none` stays static for its lifetime, even after loading servers.
- **Dynamic** (default, no `--static-mcp`): pre-loads nothing and exposes `mcp-find`, `mcp-add` and
  `mcp-config-set`, so the agent can search the registered catalog and attach servers during the session. A
  registration added while a dynamic sandbox runs appears in the catalog without a restart (it is still not
  attached until the agent or `sbx mcp load` does it).

`--static-mcp` on a re-attach does not replace the initial set — the set is chosen at creation. Check the
mode and connected servers with `sbx inspect <SANDBOX>` (fields `MCP mode` and `MCP servers`; `-` means
unavailable). Host registrations are a separate list: `sbx mcp ls`.

## Add or remove a server on a running sandbox

`sbx mcp load` attaches a registered server to a running sandbox, in either mode; connected agent sessions
receive a tool-list update without reconnecting, and the attachment survives restarts:

```console
$ sbx mcp load linear --sandbox my-session
```

`sbx mcp unload` detaches one (v0.48.0+, local sandboxes only — cloud and hosted gateways do not support
it). It also removes the saved attachment so the server is not restored on restart; the host registration
and credentials stay, and other sandboxes that loaded the server are unaffected. Unloading does not prevent
a dynamic-mode agent from re-attaching. Unloading every server of a named static set keeps the sandbox
static for the session; after a daemon restart and reconnect, discovery becomes available again — except
for a `--static-mcp none` sandbox, which never gets discovery back.

```console
$ sbx mcp unload linear --sandbox my-session
```

To load host registrations into every sandbox an environment file creates, add a `postCreate` lifecycle
command (runs on the host after creation; `SBX_SANDBOX_NAME` holds the sandbox name; reconnecting skips
`postCreate`):

```yaml
lifecycle:
  postCreate:
    - name: Connect host MCP registrations
      command: |
        set -eu
        for server in grafana notion slack-keychain; do
          sbx mcp load "$server" --sandbox "$SBX_SANDBOX_NAME"
        done
      timeout: 3m
```

## Manage registrations

```console
$ sbx mcp ls
$ sbx mcp inspect notion
$ sbx mcp inspect filesystem --sandbox my-sandbox   # required when several registrations share a name
$ sbx mcp rm notion
```

Removing a registration does not detach it from sandboxes that already loaded it — `sbx mcp unload` each one
first. For OAuth-backed servers, `sbx mcp rm` removes the access token but keeps a client secret and its
`:identity` binding (printing the `sbx secret rm` commands); remove only the token with `sbx mcp auth rm`.

## Built-in gateway tools

The gateway itself exposes a few tools on the same connection, so they show up in agent tool lists, logs and
approval prompts like server tools. Normal setup never calls them directly; they matter because agents can
call them and admins can govern them separately.

| Tool | What it does | Mode |
| --- | --- | --- |
| `mcp-exec` | Executes a tool by name through the gateway | both |
| `code-mode` | Creates an ephemeral JavaScript tool that can call selected tools through the gateway | both |
| `mcp-find` | Searches the registered server catalog without changing state | dynamic only |
| `mcp-add` | Attaches a registered server to the sandbox | dynamic only |
| `mcp-config-set` | Sets per-session configuration overrides for an attached server | dynamic only |
| `<server>-authorize` | Starts or restarts OAuth authorization for an exposed OAuth-backed remote server | both |

Servers attached through `mcp-add` persist across restarts. A tool generated by `code-mode` is shared by all
clients of that gateway and disappears with it. Local stdio servers expose no `-authorize` helper.

## Governance

Organizations with AI Governance use organization MCP access policies (written in Cedar) to control
registration, tool calls, gateway meta-tools, resources, prompts and approval requirements. In such
policies, built-in gateway tools are `MCP::Primordial` resources with the `invokePrimordial` action, and
tools of registered servers are `MCP::Tool` resources with `invokeTool`. Enforcement happens on the gateway
path: registration is checked when the server is stored, and requests are checked before tool calls,
resource reads, prompt retrieval and meta-tool execution.

## Troubleshooting

- **A remote server's streams stall.** Re-register with `--disable-http2` to use HTTP/1.1. The flag requires
  `--url` and cannot combine with `--command` or `--local`; it applies to later connections to that server:
  `sbx mcp add acme --url https://mcp.acme.com/mcp --disable-http2`.
- **The agent sees no MCP tools.** Check the agent integration supports the gateway (Claude Code, Codex,
  Devin, Kiro, OpenCode), that the server is registered (`sbx mcp ls`), and the sandbox's mode and servers
  (`sbx inspect <SANDBOX>`).
- **Authorization skipped on a confidential client.** The `mcp:<server>:client_secret` secret was missing at
  authorization time; store it and run `sbx mcp auth <server>`.
- **A header change did not take effect.** Restart the sandbox or the daemon; existing gateway connections
  keep their previous secret value.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when the
installed version differs.

- MCP gateway — https://docs.docker.com/ai/sandboxes/mcp-gateway/
- MCP policy reference — https://docs.docker.com/ai/governance/reference/mcp-policy/
- Organization MCP policies — https://docs.docker.com/ai/governance/organization/policies/mcp/
