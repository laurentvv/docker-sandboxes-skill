# Sandboxes API and SDK: drive cloud sandboxes from code

Read this when a program rather than the `sbx` CLI must create or drive **cloud** Docker Sandboxes
through the TypeScript/JavaScript SDK or raw REST calls: sign-in, resource model, lifecycle recipes,
errors, retries and limits. For the CLI route see [cloud.md](cloud.md); for local sandboxes, see
[cli.md](cli.md).

## Contents
- [What the API is for](#what-the-api-is-for) — scope, base URLs, install, relation to `sbx --cloud`
- [Authentication](#authentication) — browser sign-in, PAT, access token, token provider, scopes
- [Core concepts](#core-concepts) — sandbox, agent, session, timeouts, kits, images, options
- [Lifecycle and commands](#lifecycle-and-commands) — create, run, stop, restart, keep alive, delete
- [Ports, files, storage, snapshots](#ports-files-storage-snapshots) — publish, transfer, fork
- [Secrets, network reach, MCP gateway](#secrets-network-reach-mcp-gateway) — secrets, egress, MCP
- [Robustness and limits](#robustness-and-limits) — error codes, retries, etags, paging, quotas
- [Cookbook index](#cookbook-index) — every recipe and what it solves

## What the API is for

The Sandboxes API creates **cloud** sandboxes, runs commands and file transfers in them, and manages
images, snapshots, volumes and secrets. Local sandboxes are served by the local `sandboxd`, not by
this API. It needs an active Docker Agentic Platform subscription on the account you sign in with.

| Fact | Value |
| --- | --- |
| Management API | Base `https://connect.docker.com/sandboxes`; append `/v1` to a route, keeping the path |
| Sandbox API | The sandbox's `core.endpoint.uri`: run processes, read and write files there |
| Documented SDK | `@docker/sandboxes` (npm), TypeScript or JavaScript; no other language or version |
| API reference | https://docs.docker.com/reference/api/sandboxes/latest/ (not in this snapshot) |

> [!WARNING]
> The management API takes your Docker access token, never the PAT itself. A sandbox endpoint takes
> a token issued for that sandbox, which the SDK obtains for you. Never send the Docker Hub token
> used for management requests to a sandbox endpoint.

> [!NOTE]
> The docs mark Docker Agentic Platform as experimental ("Features and behavior may change"). Cloud
> compute is metered per second of runtime and billed separately from your Docker subscription.

**Relation to `sbx --cloud`.** The CLI's global `--cloud` flag sends a supported command to the same
Cloud Sandboxes API (its help: "instead of local sandboxd"), and one subscription covers the Console,
the CLI and the API or SDKs. Use the CLI to run agents from a terminal ([cloud.md](cloud.md)); use
the API or SDK when a program must create or drive sandboxes. SDK sign-in is separate from
`docker login` and `sbx login`: the SDK never reads environment variables or credentials saved by
Docker command-line tools on its own.

**Install** (Node.js 20 or later and npm; the Docker CLI is not needed). The tutorial's npm setup,
verbatim; run the program with `npx tsx index.ts`.

```console
$ npm init --yes
$ npm pkg set type=module
$ npm install @docker/sandboxes
$ npm install --save-dev tsx typescript @types/node
```

## Authentication

One credential source per client; managed sign-in and PAT use the default service address.

| Method | SDK setup (`auth:` value) | Use when |
| --- | --- | --- |
| Browser sign-in | `oauth({ onVerification })`, then `auth.getAccessToken()` | Interactive runs |
| PAT | `pat({ username, personalAccessToken })` | CI jobs; the SDK exchanges it for tokens |
| Access token | `bearer(accessToken)`, with `baseUrl` to override the address | You hold a JWT already |
| Token provider | `{ getAccessToken: tokenProvider }` | Your system supplies current tokens |

- **Browser sign-in**: print `verificationUriComplete` (or `verificationUri`) and `userCode` from
  `onVerification`. `getAccessToken()` waits for the sign-in, which supports SSO and 2FA. Credentials
  stay in memory: you sign in again at every start.
- **PAT**: create it at `https://app.docker.com/accounts/[username]/settings/personal-access-tokens`
  and select **Allow Cloud Sandboxes access** (`sandbox:use` scope; registry permissions alone do
  not grant it). Pass it as a PAT credential, never as a bearer token.
- **Access token**: fixed, with no refresh credential; create a client with a fresh token at expiry.

> [!WARNING]
> Keep the PAT on the machine running your application, in its secret store: never in a sandbox's
> environment, source code or logs. `fileOAuthCredentialStore` persists a browser sign-in in an
> unencrypted file, in Node.js on macOS or Linux only (not Windows, not browsers): keep it private,
> out of source control, and remove it yourself. For a keychain, implement `OAuthCredentialStore`.

**Without the SDK.** `POST https://hub.docker.com/v2/auth/token` with the JSON body
`{"identifier":"<DOCKER_ID>","secret":"<PERSONAL_ACCESS_TOKEN>"}` returns an access token, which you
renew yourself and send as `Authorization: Bearer <access_token>` to the management API.

**Permissions.** Leave the optional `parent` field empty. `sandboxesCreate`, `sandboxesRead` and
`sandboxesDelete` gate sandboxes; a command needs `sandboxesExec` and its sandbox token needs
`sandboxesCredential`. Account permissions also gate optional features such as volumes: an SDK
method's presence proves nothing.

**Two credentials for other jobs.** Docker sign-in never signs an agent in to its model provider:
store the provider key as a secret and attach it at creation (next sections).
`client.identity.exchangeDockerCredential({ idToken })` stores a credential as `secrets/docker`,
replacing the previous one and returning no material, from a fresh Docker OIDC identity token for
your identity that you obtain yourself. Treat that token as single-use and never log either. The
docs call this "for workloads that need Docker access"; they do not say it authorizes
private-image pulls, and private-registry pulls are not documented here.

## Core concepts

- **Sandbox**: server-assigned `name` of the form `sandboxes/<uid>`; pass the complete name, prefix
  included. `displayName` is only a changeable label. States named in these pages: `running`,
  `stopped`, `degraded`, `failed` (the full list is not in this snapshot).
- **Agent**: the AI agent a kit provides. Launching a kit submits no task; you run the agent
  yourself, for example `{ args: ['claude', '-p', prompt] }`. It needs its own provider key.
- **Session**: a tag you give a process at start, to find it later with
  `session=<tag>,state=running`. It is metadata, not the resource name; the field that sets it is
  not shown in these pages.
- **Timeouts**: `timeoutMs` on a call bounds your local wait only and never kills the process;
  without it the run has no timeout, and each create or read request has a 30-second one. The
  sandbox lifetime is `lifecycle.timeoutMs` plus `lifecycle.onTimeout` (`'stop'` or `'delete'`) at
  creation, extended with `renewTimeout()`. A wait deadline is separate: ending a wait deletes
  nothing.
- Create-time only, with no documented way to change them later: environment source and resources,
  volume, secret and network policy attachments, `autoResume`, the gateway itself.

| Create from | Call. None of these waits for the sandbox to run |
| --- | --- |
| Bundled kit | `client.kits.launch(kitName, opts, callOpts)`; `launchAndWait` also waits |
| Custom kit | `client.create({ resources, kits: [{ artifact }] }, callOpts)` with prepared v2 bytes |
| Registry image | `client.create({ displayName, imageRef, resources }, callOpts)` |
| Image resource | `client.create({ displayName, image }, callOpts)`; `image` is `images/<uid>` |

- Bundled kits in the npm package: `shell`, `claude`, `codex`, `cursor`, `devin`, `docker-agent`,
  `gemini`, `opencode`; `client.kits.list()` is authoritative. `launch` takes catalog names only.
- Community kits (https://github.com/docker/sbx-kits-contrib) are not bundled: serialize the kit in
  the v2 artifact format yourself and pass `artifact: { ref: { ref, kind: 'sandbox' }, inline }`
  (`inline`: `Uint8Array`; `ref` triggers no pull; raw `spec.yaml`, ZIP and OCI manifests rejected).
- `imageRef`: an OCI image the service can pull, by versioned reference or digest; it must include
  `/bin/sh`; supply `resources`; do not also pass `image` or `agent`.
- Image resource: `client.images.create({ displayName, fromImage: { resources }, startCmd }, callOpts)`
  returns the name and a temporary push target. Push with an OCI client before its credential
  expires, then poll `client.images.get(name)` for `COMPLETED` (`WAITING_FOR_PUSH`, `PREPARING`,
  `FAILED`). Repeating the create registers another image. Also `client.images.all({ filter })`,
  `image.getPullSpec()`, `image.delete()`. Templates are a CLI concept: `sbx template` ([cli.md](cli.md)).
- `opts`: `displayName`, `resources` (`'micro'`, `'small'`, `'medium'`, `'large'`, `'xl'`, or
  `{ cpus, memoryMib }`), `storage: { secrets, volumes }`, `network: { policyIds }`, `lifecycle`,
  `environment`, `platform`, `mcp` with kits. Calls take a final options object with `timeoutMs`,
  `signal`, `idempotencyKey`.

## Lifecycle and commands

```typescript
const client = new Sandboxes({ auth }); // any authenticator from the previous section
// One idempotency key per logical request: generate it once and keep it with the job.
const created = await client.kits.launch(
  'shell', // a bundled kit; defaults to the small size
  { displayName: 'my-sandbox' },
  { idempotencyKey: createKey },
);
const sandbox = await created.waitUntilRunning({ timeoutMs: 300_000 });
const result = await sandbox.processes.run(
  { args: ['echo', 'Hello from Docker Sandboxes'] },
  { timeoutMs: 300_000 },
);
if (result.exitCode !== 0) throw new Error(`Command exited with status ${result.exitCode}`);
console.log(result.stdout.trim()); // Hello from Docker Sandboxes
// Each call below returns a new handle carrying the new resource version: use it next.
const stopped = await (await sandbox.stop({ idempotencyKey: stopKey })).waitUntilStopped();
const running = await (await stopped.start({ idempotencyKey: startKey })).waitUntilRunning();
const deleting = await running.delete({ force: true }, { idempotencyKey: deleteKey });
await deleting?.waitUntilDeleted(); // force: delete from a state that would otherwise be refused
await client.close(); // local resources only: no sandbox is deleted
```

- **Accepted is not running**: `client.create()` and `client.kits.launch()` return once accepted
  (HTTP 202 over REST). Wait, or read the resource until it reaches the needed state or fails, then
  inspect its `failure` field. Creation can finish after your client stops waiting: read the sandbox
  again, by the name you saved, before launching another.
- **Running is not ready**: kit setup (tool installs, repository clones) can still be running. The
  SDK has no helper for it: poll for a completion marker or a health check, with a timeout.
- **Stop versus delete**: stop keeps the disk, frees the concurrency slot and still counts as stored;
  starting again needs a slot. A process connection from before the stop may not survive it.

> [!WARNING]
> Deletion removes the sandbox's processes and sandbox-local files: download results or snapshot
> first; deletion during a stop or resume can be refused. The process environment can contain
> credentials: never dump it into logs.

- **Lifetime**: `lifecycle: { timeoutMs, onTimeout: 'stop' | 'delete', autoResume }` at creation.
  `autoResume` lets a request to a published port start a stopped sandbox; omit it for the service
  default, `false` disables it. `renewTimeout({ timeoutMs })` sets the remaining lifetime from the
  renewal and can only extend. Read what is in force in `effectiveFeatures.timeouts.expiresAt` and
  `effectiveFeatures.lifecycle.autoResume`. Accounts with always-on access can select a restart
  action instead (literal value not in these pages); the service manages those timeouts, so do not
  renew them yourself. The API pages state neither default nor maximum lifetime: the cloud CLI guide
  says one hour by default, and `sbx ttl --help` (v0.55.0) describes a hard 24h-from-creation ceiling.
- **Commands**: arguments are an array, not shell syntax; for pipes, redirection or variables run
  `{ args: ['sh', '-c', script] }`. `env: { [name]: value }` in the request overrides a variable for
  that command only. Read `WORKSPACE_DIR` to locate the workspace.
- **Stream** with `start({ args }, { idempotencyKey })`, `connect()` and events `chunk` (`data`,
  `streamSequence`) and `exited` (`exitCode`); close in `finally`. A stream that ends without `exited`
  proves nothing: reconnect with `connect({ resumeFrom })`, never start a duplicate. Handle
  connections reconnect by themselves (30-second budget per episode) and never replay input.
- **Find a lost process** with `sandbox.processes.all({ filter: 'session=<tag>,state=running' })`:
  an empty list does not prove the command never started. **Signal** it with
  `(await sandbox.processes.get(name)).signal(signal)`. A signal never deletes the sandbox.

## Ports, files, storage, snapshots

| To | Call |
| --- | --- |
| Publish a TCP port | `sandbox.ports.create({ number, protocol: 'tcp' }, { idempotencyKey })` |
| List, withdraw ports | `(await sandbox.ports.list()).published`; `port.delete()` |
| Make a directory | `sandbox.files.mkdir(path, { mode, parents: true })` |
| Write, upload | `sandbox.files.write(path, content)`; `sandbox.files.upload(path, bytes, { mode })` |
| List, inspect | `sandbox.files.all(path).collect()`; `(await sandbox.files.stat(path)).info` |
| Read small text | `sandbox.files.read(path, { encoding: 'utf8', maxBytes })` |
| Download a stream | `sandbox.files.download(path)`: iterate the chunks, then `download.close()` |
| Move, remove | `sandbox.files.move(from, to)`; `sandbox.files.remove(path, { recursive })` |
| Volumes | `client.volumes.create({ displayName }, { idempotencyKey })`; `volume.delete()` |
| Attach volumes | `storage: { volumes: [{ volume, target }] }` at creation |
| Capture a snapshot | `sandbox.snapshot({ displayName, captureMode }, { idempotencyKey })` |
| Wait, list | `snapshot.waitUntilReady()`; `client.snapshots.all({ sandbox }).collect()` |
| Restore, delete | `snapshot.restore({ displayName }, callOpts)`; `snapshot.delete()` |

- File paths are absolute paths inside the sandbox. A failed upload may have written part of the
  data: inspect the destination before retrying, and treat a download as complete only when it ends
  well. `remove` returns `failedPath`: check it instead of assuming every removal succeeded.
- Volumes outlive sandboxes. Cloud Sandboxes takes one attachment per sandbox, exclusive, and only
  when volume access is enabled for your account; memory-snapshot images do not support it. To
  mount a volume elsewhere, release the first sandbox and create another.
- A snapshot is separate from its source, which need not stay running; a restore is a new sandbox
  with its own identity. `captureMode` is `'disk'`, or `'all'` to add memory (only if your
  environment supports it). A snapshot cannot be deleted while a sandbox restored from it runs.

> [!WARNING]
> Recursive removal deletes a directory tree: keep user-supplied paths inside the directory your
> application owns. Deleting a volume removes its contents for good. Snapshots can contain
> credentials and private project data, especially with memory: restrict access to them.

> [!WARNING]
> A published port is HTTP application access, not a general TCP tunnel, and Docker account
> authentication does not protect its URL: give the application its own authentication, and never
> send your Docker account token to it. The app must listen on an address reachable inside the
> sandbox, such as `0.0.0.0`; publishing neither starts it nor proves it is ready. Stopping keeps
> the publications; deleting the sandbox removes them.

## Secrets, network reach, MCP gateway

- **Secrets**: `client.secrets.create({ displayName, serviceType, token: { value } }, callOpts)`,
  `client.secrets.all()`, `secret.update({ serviceType, token: { value } }, callOpts)`,
  `secret.delete()`. Attach by resource name at creation, `storage: { secrets: [secret.name] }`: a
  display name selects nothing. `serviceType` must match the provider (`anthropic` for Claude Code;
  the others are in [credentials.md](credentials.md)). An update replaces the content: send
  `serviceType` again. Reads return metadata only.
- **Network policies**: personal policies of your account: `client.governance.policies.create(policy)`,
  `.list()`, `.get(id)`, `.update(id, replacement)`, `.delete(id)`. Set `status: 'POLICY_STATUS_ACTIVE'`
  or the service answers `unimplemented`. An update replaces the definition.
- Attach at creation with `network: { policyIds }`: attachments hold policy IDs, combine with the
  account policy and cannot grant what the account denies. List every destination the workload needs
  (model provider, package registries); a kit's needs do not override account restrictions.
- Inspect with `sandbox.networkPolicies.get()` (combined rules, default mode) and
  `sandbox.networkPolicies.logs.all({ filter: 'domain=network' }).collect()`. An empty log proves
  nothing about reachability.
- **MCP gateway**: pass `mcp: { servers, static: true }` with catalog server IDs when launching a
  kit. Read it with `client.getMcpGateway({ name })` (`name`: `sandboxes/{sandbox}/mcp-gateway`), wait
  with `client.mcpGateway(observed).waitFor(['ready', 'failed'], options)`, take `gateway.url`. Add
  servers with `sandbox.mcp.servers.add({ server })`; sign in with
  `client.mcp.authorizations.authorize({ server, forceReauth })`. No separate start or stop: to add
  a gateway to an existing sandbox, recreate it.
- **SSH**: `sandbox.ssh.issueCertificate({ publicKey, ttlMs })` returns a short-lived certificate
  with the host, port, username and host keys. Keep the private key on your machine.

> [!WARNING]
> Deleting a stored secret does not revoke a leaked credential at its provider. Keep gateway
> credentials private: the gateway's address and a published application URL are different endpoints.

## Robustness and limits

Read errors by `code`, not by HTTP status or message: several codes share one status. In the SDK,
test `error instanceof RequestError` and read `error.raw.code` and `error.raw.details` (inspect
`google.rpc.ErrorInfo` there for `reason` and `domain`). Never match message text.

| Code | What to do |
| --- | --- |
| `invalidArgument` | Correct the malformed request or unsupported value before retrying |
| `unauthenticated`, `permissionDenied` | Get a valid credential; check it allows the action |
| `notFound` | Check the resource name and URL; also returned for routes Cloud does not serve |
| `failedPrecondition` | Check the resource state, required features and any `If-Match` header |
| `resourceExhausted` | Read `details`: a quota, a rate limit, or a request-size limit |
| `unimplemented` | Check whether the backend supports the feature |
| `unavailable` | Retry after a delay, once you know the retry cannot duplicate work |

- HTTP 202 means accepted and still in progress (creating, deleting): keep reading the resource.
  204 means deletion is complete. 428 means a required `If-Match` header is missing; 412 a stale etag.
- **Failed wait, failed resource, failed command**: a wait that times out or is cancelled leaves the
  action running, so inspect the resource before retrying or deleting. Wait helpers throw `WaitError`
  (`ResourceWaitError` in the cookbook's code): `kind` `'interrupted'` with `state` `'degraded'`, or
  `kind` `'failure'` with `state` `'failed'`. A resource's `failure` field describes a failure after
  acceptance. A process helper can fail after the process started: the error retains that process,
  which may still run. An unknown error may be a lost response: never assume a write was rejected.
- **Idempotency**: a key identifies one request; a replay returns the original response (kept at
  least 24 hours). Same key with a changed request is an error; a different key is another action.
  The SDK generates one per supported mutation unless you pass `idempotencyKey`; when your own loop
  retries a create, pass the original key or a second sandbox appears. The SDK already makes up to
  two extra attempts for transient failures, reusing the key: with your own retry loop set
  `maxRetries: 0`. Process input, signals and file writes are not covered by the key.
- `Idempotency-Key` is optional for create (sandbox, image, process, port, snapshot, secret,
  volume), restore, start, stop, delete and secret update; required for a sandbox update.
- **Retry** `unavailable` after a delay, and `resourceExhausted` only when `details` says rate limit,
  honoring `error.retryAfter` (seconds or an HTTP-date), else `error.decoded.retryDelayMs`. A quota
  refusal needs cleanup or an account change: bound attempts and time, then stop.
- **Concurrent changes**: updates and deletion send the resource's `etag` in `If-Match`, quotes
  included. The SDK sends the etag of the handle you use, so chain returned handles. After a 412,
  `refresh()`, decide, and use a new idempotency key.
- **Pagination**: pages of 25 by default (100 at most) for sandbox, image, snapshot, volume and
  secret lists. Pass `nextPageToken` as `pageToken` with the same page size, filter and ordering
  until it is empty, even when a page is short. SDK: `client.all({ pageSize, filter, orderBy })` and
  `.collect()`. Filters are service-interpreted strings: fix an invalid one, never retry unfiltered.
- **Endpoint moved**: `sandbox.refresh()`, compare `core.endpoint.uri`, use the refreshed handle.
- In REST, send both `resources.cpus` and `resources.memoryMib` as a supported pair: 1 CPU with
  1024 MiB is rejected. With `image`, omit resources. Kit launches default to `small`.

| SDK size name | CPUs | Memory | | Account quota | Default limit |
| --- | ---: | --- | --- | --- | ---: |
| `micro` | 1 | 2 GiB (2048 MiB) | | Concurrent sandboxes | 10 |
| `small` | 2 | 4 GiB (4096 MiB) | | Stored sandboxes | 50 |
| `medium` | 4 | 8 GiB (8192 MiB) | | Volumes | 100 |
| `large` | 8 | 16 GiB (16384 MiB) | | Secrets | 100 |
| `xl` | 16 | 32 GiB (32768 MiB) | | Images being prepared at once | 3 |

Quotas are account-wide defaults and your account may differ. Stopping a sandbox frees its
concurrency slot unless it is always-on, but a stopped sandbox still counts as stored. `client.all()`
is a usage observation, not a reservation: the create response is the final decision. Waiting
resolves a rate limit; a quota needs reduced usage.

## Cookbook index

Recipe URL: `https://docs.docker.com/ai/sandboxes-api/cookbook/<slug>/`. Groups are the docs' own.

| Group | Recipe slug | What it solves |
| --- | --- | --- |
| Get started | `connect-to-cloud-with-a-bearer-token` | Sign-in, PAT, access token, token provider |
| | `run-a-complete-example` | Sign in, launch, greet, delete: one program |
| | `create-your-first-sandbox` | Launch a kit, run, scoped `withSandbox` |
| | `add-tools-with-kits` | Kit catalog, launch an agent kit, run it |
| | `run-your-first-command` | Open a sandbox, `processes.run`, direct `exec` |
| | `delete-a-cloud-sandbox` | Delete, wait, `force`, stale-version refusal |
| Working in a sandbox | `run-an-interactive-shell-in-a-cloud-sandbox` | PTY, input, signals |
| | `copy-a-file-into-a-cloud-sandbox` | `mkdir`, `write`, `upload` |
| | `read-files-out-of-a-sandbox` | List, `read`, `stat`, `download`, move, remove |
| | `expose-a-port-from-a-cloud-sandbox` | Publish, list, withdraw a port |
| | `stop-and-restart-a-sandbox` | Stop without deleting, start again |
| | `what-your-workload-starts-with` | Process environment, per-command override |
| | `run-something-that-produces-real-output` | Captured result or streamed output |
| Packaging and state | `register-and-manage-an-image` | Register, push target, status, delete |
| | `snapshot-and-fork-a-sandbox` | Capture, restore into a new sandbox |
| Security and policy | `control-what-a-sandbox-can-reach` | Policy IDs, effective rules, logs |
| | `manage-cloud-secrets` | Create, list, rotate, delete secrets |
| | `give-a-sandbox-an-mcp-gateway` | Configure, read URL, add server, sign in |
| | `add-a-docker-credential-for-cloud-sandboxes` | Store a credential as `secrets/docker` |
| | `get-a-stored-secret-into-a-sandbox` | Store a provider key, attach at creation |
| | `manage-network-policies` | Create, list, get, update, delete |
| Connect and configure | `run-your-own-container-image` | Create from a registry `imageRef` |
| | `keep-a-cloud-sandbox-running` | Lifetime, `onTimeout`, `renewTimeout` |
| | `attach-persistent-storage` | Create a volume, attach, delete |
| | `get-an-ssh-certificate` | Short-lived SSH certificate, connection details |
| | `get-image-pull-urls` | Manifest digest, references for an OCI tool |
| | `let-a-stopped-sandbox-resume-on-demand` | `autoResume` on a published-port request |
| Requests and responses | `handle-errors-and-degradation` | Classify request, wait, exit failures |
| | `retry-without-creating-duplicates` | One idempotency key per logical request |
| | `page-through-and-filter-lists` | Walk pages, filter and order server-side |
| | `send-values-the-api-accepts` | Durations, absent versus false, effective values |
| | `work-within-the-limits` | Sizes, quotas, bounded backoff |
| Long-running work | `find-a-process-you-lost-track-of` | Find by session tag, reconnect |
| | `clone-a-cloud-sandbox` | Copy image and environment, fresh sandbox |
| | `run-work-across-many-sandboxes` | One command on many sandboxes, bounded |
| | `recover-when-the-endpoint-moves` | Refresh the handle, compare endpoints |

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when
the installed version differs.

- Overview — https://docs.docker.com/ai/sandboxes-api/
- Run your first cloud sandbox — https://docs.docker.com/ai/sandboxes-api/get-started/
- Install the SDK — https://docs.docker.com/ai/sandboxes-api/install/
- Authentication and authorization — https://docs.docker.com/ai/sandboxes-api/authentication/
- API concepts — https://docs.docker.com/ai/sandboxes-api/concepts/
- Errors and retries — https://docs.docker.com/ai/sandboxes-api/errors/
- Compute sizes and limits — https://docs.docker.com/ai/sandboxes-api/limits/
- SDK cookbook (index and all 36 recipes) — https://docs.docker.com/ai/sandboxes-api/cookbook/
- Cloud sandboxes (cross-reference) — https://docs.docker.com/ai/sandboxes/cloud/
- Sign up and billing (cross-reference) — https://docs.docker.com/agentic-platform/signup/
