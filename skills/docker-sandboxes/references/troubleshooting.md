# Troubleshooting and FAQ

Read this when an `sbx` command fails, a sandbox misbehaves (not responding, missing files, mount errors,
will not restart), an agent cannot authenticate or reach the network, disk space runs low, Git or SSH
misbehaves inside a sandbox, or the user asks a common question about Docker Sandboxes.

## Contents

- [First moves](#first-moves) — the four commands to run before anything else
- [Symptom index](#symptom-index) — symptom to section
- [Startup and daemon](#startup-and-daemon)
- [Workspace and mounts](#workspace-and-mounts)
- [Disk space](#disk-space)
- [Builds and page sizes](#builds-and-page-sizes)
- [Network and credentials](#network-and-credentials)
- [Certificate errors behind a TLS-inspecting proxy](#certificate-errors-behind-a-tls-inspecting-proxy)
- [Git, SSH and commit signing](#git-ssh-and-commit-signing)
- [Kits and MCP](#kits-and-mcp)
- [Reset and downgrade recovery](#reset-and-downgrade-recovery)
- [Documentation errata for v0.55.0](#documentation-errata-for-v0550) — commands the docs show that the CLI does not have
- [FAQ](#faq)
- [Report an issue](#report-an-issue)

## First moves

```console
$ sbx diagnose                     # checks with suggested fixes; --json, --format yaml, --format github-issue
$ sbx ls                           # status of every sandbox
$ sbx inspect my-sandbox
$ sbx daemon logs --tail 200       # --follow while reproducing
$ sbx daemon restart               # when commands hang or fail to connect; deletes nothing
$ sbx df                           # disk usage of sandbox images, containers and volumes
```

`sbx diagnose` covers a missing CLI binary, daemon reachability, a CLI/daemon version mismatch, missing
storage directories and broken authentication. For cloud sandboxes, `sbx --cloud diagnose` checks connectivity
and account access; local daemon restarts and `sbx reset` do not repair cloud sandbox state.

Several fixes below remove a sandbox, which deletes everything inside it. Copy out anything worth keeping
with `sbx cp` first, and confirm with the user before running them.

## Symptom index

| Symptom | Section |
| --- | --- |
| Commands hang or return daemon errors; `running (not responding)` | [Startup and daemon](#startup-and-daemon) |
| `You are not authenticated to Docker` | [Startup and daemon](#startup-and-daemon) |
| Sandbox does not contain the project files; mount state errors; will not restart after a drive disconnect | [Workspace and mounts](#workspace-and-mounts) |
| Low disk space; sandbox out of disk space | [Disk space](#disk-space) |
| Build fails on arm64 asking for 4 KB pages; slow `git status` | [Builds and page sizes](#builds-and-page-sizes) |
| Agent cannot install packages or call an API; `Approval required`; SSH fails; host service unreachable | [Network and credentials](#network-and-credentials) |
| `self-signed certificate in certificate chain` | [Certificates](#certificate-errors-behind-a-tls-inspecting-proxy) |
| Clone mode fails on WSL; SSH agent socket missing; commits not signed | [Git, SSH and commit signing](#git-ssh-and-commit-signing) |
| Kit source not in allowlist; kit install or startup command fails; MCP stream stalls | [Kits and MCP](#kits-and-mcp) |
| Daemon fails to start after a downgrade | [Reset and downgrade recovery](#reset-and-downgrade-recovery) |

## Startup and daemon

- **Not responding.** `sbx ls` shows `running (not responding)`. Run `sbx stop <name>`, then
  `sbx run --name <name>` to start it again and attach. Files are kept.
- **Docker session expired.** In a terminal the CLI prompts to sign in again; in a script, run `sbx login`.
- **Daemon errors.** Restart the daemon before resetting state. Restarting deletes nothing.
- **Image pulls fail with an I/O error.** When `sbx diagnose` reports `state directory is on eCryptfs`, move the
  sandbox state to another filesystem.
- **Kiro, Copilot or Droid fail to launch by name.** Only on v0.42, where these agents moved to public kits.
  Upgrade to v0.43.0 or later, or run the full kit reference such as `docker.io/sbx/kiro-kit:latest`.

## Workspace and mounts

- **The project files are missing.** The sandbox is mountless: `sbx create` without a path mounts nothing,
  whereas `sbx run` mounts the current directory. The workspace is fixed at creation: copy out what matters,
  `sbx stop`, `sbx rm`, then recreate with a path.
- **`saved mount metadata does not match the container`.** Remove and recreate the sandbox.
- **`a recorded mount source now resolves to a different path`.** A directory of the mount was replaced by a
  symlink to another location. Restore the original path, or recreate the sandbox.
- **Will not restart after a drive disconnects.** With a mapped SMB drive as an additional workspace on
  Windows, restore the original drive mapping before restarting. To use another path, recreate the sandbox.

## Disk space

```console
$ sbx df --verbose
$ sbx prune --dry-run                  # stopped sandboxes
$ sbx template prune --dry-run         # then sbx template prune; --all also removes unused tagged images
```

Images used by running or stopped sandboxes are protected. `sbx df` counts shared layers once and excludes
host bind mounts, logs and caches.

Inside a sandbox, the root filesystem defaults to 20 GB and the Docker data disk at `/var/lib/docker` to
10 GB. Raise them with environment variables set before creating the sandbox (`DOCKER_SANDBOXES_ROOT_SIZE`,
`DOCKER_SANDBOXES_DOCKER_SIZE`); see [cli.md](cli.md#resources).

## Builds and page sizes

On arm64 hosts some tools require 4 KB memory pages. Check with `sbx exec <name> getconf PAGESIZE`; when the
value is larger, create another sandbox with `--page-size 4k`. The page size is fixed at creation.

Filesystem operations that are slow on a large directly mounted repository are usually cached by virtiofs
already, since the cache is on by default. Disable it only when Git reports index corruption or unexpected
file content: recreate the sandbox with `DOCKER_SANDBOXES_ENABLE_VIRTIOFS_CACHE=0`.

## Network and credentials

Most "the agent cannot do X" reports are network policy. The full decision procedure is in
[network-policy.md](network-policy.md#symptom-quick-reference). The short version:

```console
$ sbx policy log                              # blocked hosts, the rule that matched, the proxy path
$ sbx policy allow network "*.npmjs.org,*.pypi.org,files.pythonhosted.org"
$ sbx policy allow network "myhost:22"        # SSH and other non-HTTP traffic; use an IP rule when no DNS
$ sbx policy allow network localhost:11434    # a host service; reach it as host.docker.internal
$ sbx policy approval ls                     # when the agent saw "Approval required"
```

Agent authentication failures (API key errors) come from an invalid or expired key, a key not configured in the
shell that ran `sbx secret`, or a key set by hand inside the sandbox to an invalid value: the proxy injects
credentials on outbound requests regardless of the variable. When the key is right and calls still fail,
check the `PROXY` column of `sbx policy log`: requests on the `transparent` path get no injection, typically
a process inside a container built by the agent that ignores `HTTP_PROXY`.

## Certificate errors behind a TLS-inspecting proxy

Symptom: `SSL certificate problem: self-signed certificate in certificate chain`. A corporate proxy re-signs
HTTPS traffic, and the error stops the request before the credential proxy can inject anything.

For a repeatable setup, package the internal root CA as a mixin kit that installs it when the sandbox is
created, then run `sbx run claude --kit ./internal-ca/`. For an existing sandbox:

```console
$ sbx cp ./internal-ca.crt my-sandbox:/tmp/internal-ca.crt
$ sbx exec my-sandbox -- sudo install -m 0644 /tmp/internal-ca.crt /usr/local/share/ca-certificates/internal-ca.crt
$ sbx exec my-sandbox -- sudo update-ca-certificates
```

Use a PEM-encoded certificate with a `.crt` extension, and install each proxy's root CA before running
`update-ca-certificates`.

> [!IMPORTANT]
> Install the CA into the system trust store as shown. Do not point `SSL_CERT_FILE` and similar variables at
> the internal CA alone: that replaces the system bundle and breaks the trust the credential proxy depends on,
> so requests on the `forward` path fail.

Which requests need the CA, per the `PROXY` column of `sbx policy log`: on `forward` the proxy terminates TLS
with its own certificate, which the sandbox already trusts, so no internal CA is needed. On `forward-bypass`
and `transparent` the sandbox sees the organization's certificate directly, so the internal CA applies.

Containers started by the sandbox's Docker Engine have their own trust stores. For an HTTPS download in a
Dockerfile, write the sandbox's proxy CA into the build context and install it in the image:

```console
$ printf '%s' "$PROXY_CA_CERT_B64" | base64 -d > sbx-proxy-ca.crt
$ docker build --build-arg HTTP_PROXY --build-arg HTTPS_PROXY --build-arg NO_PROXY -t my-app .
```

```dockerfile
FROM python:3.13-slim
COPY sbx-proxy-ca.crt /usr/local/share/ca-certificates/sbx-proxy-ca.crt
RUN update-ca-certificates
```

Keep the generated certificate out of version control and rebuild the image when the proxy CA changes.

## Git, SSH and commit signing

- **Clone mode reports "not in a Git repository" on WSL.** Git on Windows refuses a repository owned by
  another user across the WSL boundary. Add it to `safe.directory`, then retry:
  `git config --global --add safe.directory '%(prefix)///wsl.localhost/<distro>/home/<user>/repo'`.
- **`SSH_AUTH_SOCK` is set but `ssh-add -L` fails.** A custom template must include `socat`; OpenSSH client
  tools alone are not enough. Docker-provided templates include it. If the socket exists, check
  `sbx settings get ssh.agentForwardingEnabled` and `ssh.agentSocketPath`, reconnect from a shell whose
  `SSH_AUTH_SOCK` points at the intended agent, and run `sbx daemon restart` after changing a setting.
- **`The agent has no identities.** The host agent has no loaded key: `ssh-add ~/.ssh/id_ed25519` on the host.
- **Signing works on the host but not in the sandbox.** Git is configured with a host key file path. Use the
  inline public key form, `user.signingkey "key::$(ssh-add -L | head -n 1)"`, inside the sandbox
  (see [workflows.md](workflows.md#git-details)). A missing `ssh-keygen` means the template lacks OpenSSH
  client tools.

## Kits and MCP

- **Kit fails to install: source not in allowlist.** Kit sources default to Docker Hub only. Keep the entries
  you want and add the publisher: `sbx settings set kit.allowedSources '["docker.io/","github.com/docker/"]'`,
  then run the command again (see [kits.md](kits.md)).
- **A kit install or startup command fails** (a ✗ on an install command). The full output is inside the
  sandbox: `sbx exec <name> cat /var/log/sbx-kits/<kit>/install-<n>.log` (`<n>` is the command's position,
  from 0) or `sbx exec <name> cat /var/log/sbx-kit-startup.log`. `sbx -D create` or `sbx -D run` streams
  every install command while the sandbox is created.
- **An MCP server stream stalls.** Re-register the server with `--disable-http2` to use HTTP/1.1. The flag
  requires `--url` and cannot be combined with `--command` or `--local` (see
  [mcp-gateway.md](mcp-gateway.md)).

## Reset and downgrade recovery

`sbx reset` stops all VMs and deletes all sandbox data; create fresh sandboxes afterwards. Add
`--preserve-secrets` to keep stored secrets.

After a downgrade, the daemon may refuse to start with a database version mismatch (`database is at major
version 6, but this binary only supports up to major version 1`). The only recovery is
`sbx reset --preserve-secrets`.

As a last resort, when `sbx reset` is not enough, remove the state directory after stopping every sandbox:

| Platform | State directory |
| --- | --- |
| macOS | `~/Library/Application Support/com.docker.sandboxes/` |
| Windows | `%LOCALAPPDATA%\DockerSandboxes` |
| Linux | `~/.local/state/sandboxes/`, `~/.cache/sandboxes/`, `~/.config/sandboxes/` (or the directories named by `XDG_STATE_HOME`, `XDG_CACHE_HOME` and `XDG_CONFIG_HOME` when they are set) |

This deletes all sandbox data, configuration and cached images.

## Documentation errata for v0.55.0

Commands that the official pages show but the installed CLI does not have, verified against `sbx` v0.55.0:

- `sbx start <name>` (Troubleshooting page) does not exist. Start a stopped sandbox with `sbx run --name <name>`.
- `sbx ports` is a deprecated, hidden alias. Use `sbx port ls`, `sbx port publish`, `sbx port unpublish`.
- `sbx events` exists but is hidden; `sbx events --json` streams newline-delimited daemon events.
- `-g` on registry secrets (Authenticate command-line tools page) is the deprecated `--global`, which is the
  default scope; omit it.

## FAQ

**Is it free? Can it be used commercially?** The `sbx` CLI and local sandbox compute are free, including for
commercial work. Cloud compute is pay-as-you-go, model-provider charges are separate, and organization
governance for local sandboxes needs a paid plan.

**Why sign in?** Each sandbox gets a verified identity, which anchors governance, enables team features and
authenticates pulls from Docker infrastructure. The account email is used for authentication only.

**Which domains must a restricted network allow?** For `sbx` to authenticate, pull images and report
diagnostics: `login.docker.com`, `hub.docker.com`, `api.docker.com`, `marlin-2.docker.com`,
`marlin-api.docker.com`, `registry-1.docker.io`, `auth.docker.io`, `dhi.io`, and
`sbx-diagnostics.s3.us-east-1.amazonaws.com`. Cloud operations also need
`api.sandboxes-cloud.docker.com`.

**Does the CLI collect telemetry?** It records the command, its success, its duration, the host OS (not on
Linux) and the Docker username when signed in. Prompts and code are not included. To disable it:
`sbx settings set telemetry.disabled true`, then `sbx daemon restart`; `SBX_NO_TELEMETRY=1` also opts out.
Automatic diagnostics uploads are opt-in (`sbx settings set diagnostics.autoUpload yes`).

**Can images be pasted into an agent?** Text paste works. Reading a clipboard image from the host is opt-in
because it lets a sandbox process read host clipboard images on paste:
`sbx settings set clipboard.imagePaste true`. Images over 64 MiB are ignored.

**Which storage paths are used as root?** On Unix, `sbx` run as root uses root's registered home directory and
ignores inherited overrides of `HOME`, the `XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `XDG_CACHE_HOME`
variables, `SANDBOXES_STORAGE_ROOT` and `DOCKER_SANDBOXES_API`. Stop an
older root daemon that uses custom storage before upgrading.

**Headless Linux?** Yes. Without a desktop keyring, secrets go to a permission-protected file. To keep them
in a keyring, run `gnome-keyring` under `dbus-run-session` or a login session that unlocks it.

Custom environment variables, approval prompts, user-level agent configuration and how to tell whether an
agent runs in a sandbox: see [cli.md](cli.md#set-environment-variables) and
[workflows.md](workflows.md#agent-configuration-inside-the-sandbox).

## Report an issue

When nothing above helps, generate a diagnostics bundle and file an issue at
`github.com/docker/sbx-releases/issues`:

```console
$ sbx diagnose --format github-issue     # Markdown snippet for the issue
$ sbx diagnose --upload                  # uploads a bundle and prints a diagnostics ID
```

Without terminal input, `--upload` saves the bundle locally and skips the upload; the presence of a
diagnostics ID tells whether the upload happened.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0), with the errata verified against
the installed CLI. Fetch the live page when the installed version differs.

- Troubleshooting — https://docs.docker.com/ai/sandboxes/troubleshooting/
- Troubleshoot governance — https://docs.docker.com/ai/governance/troubleshooting/
- FAQ — https://docs.docker.com/ai/sandboxes/faq/
