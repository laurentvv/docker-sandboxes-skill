# Security model and default posture

Read this when deciding how much of the host to expose to an agent (workspace mode, credentials,
network, MCP servers), when explaining what a sandbox does and does not guarantee, and after a
direct-mount session to know what to review. For the commands behind network rules see
[network-policy.md](network-policy.md); for secrets see [credentials.md](credentials.md).

## Contents

- [The model in one paragraph](#the-model-in-one-paragraph) — what crosses the boundary, in both directions
- [Five isolation layers](#five-isolation-layers) — what each one gives and where it is configured
- [Default posture](#default-posture) — what `sbx run claude` allows with no flags
- [Workspace modes](#workspace-modes) — how much of the host each mode exposes
- [Review after a direct-mount session](#review-after-a-direct-mount-session) — files that run code implicitly
- [Narrow channels worth knowing](#narrow-channels-worth-knowing) — shared skills, MCP servers, clipboard, SSH agent, hard links
- [Organization governance](#organization-governance) — when rules come from the organization

## The model in one paragraph

Each sandbox is a microVM with its own Linux kernel, filesystem, Docker Engine and network. The agent has
full privileges inside it (sudo, package managers, its own Docker) and none outside, except for what you
explicitly share. Isolation is enforced outside the sandbox (hypervisor, host proxy), so the agent cannot
loosen or bypass it, whatever it does inside the VM.

What crosses **into** the sandbox:

- **Host workspace**, only when you mount one. A direct mount is read-write. `--clone` mounts the repository
  read-only and gives the agent a private clone. A mountless sandbox shares nothing.
- **Credentials**: the host-side proxy writes authentication headers into outbound HTTPS requests. The raw
  values never enter the VM; the agent sees a sentinel such as `proxy-managed`.
- **Network access**: outbound TCP to destinations allowed by policy, proxied through the host.
- **Shared agent skills store**, read-only by default, for supported agents (`--skills` to change).
- **MCP traffic**, through a gateway that runs on the host side.

What crosses **back out**: workspace file changes (direct mount), outbound TCP to allowed destinations, and
shared-skill changes when a sandbox has `readwrite` access to the skills store.

Outside the mounted workspace and the skills store the agent cannot reach the host filesystem, the host
Docker daemon, the host network directly, or any destination policy does not allow. Sandboxes cannot talk to
each other. ICMP is always blocked; outbound UDP is off unless you enable the experimental feature.

## Five isolation layers

| Layer | What it gives | Configured by | Limit to remember |
| --- | --- | --- | --- |
| Hypervisor | Separate kernel per sandbox; no shared memory or processes with the host | Nothing to configure | The agent has root inside the VM; in-VM privilege separation is not the control |
| Network | All outbound TCP goes through a host proxy that enforces policy | Preset, `sbx policy`, kits, organization policy | UDP needs the experimental feature; ICMP blocked; only the forward proxy injects credentials |
| Docker Engine | A private engine per sandbox; `docker build` / `compose up` never touch the host daemon | Nothing to configure | Does not apply to local stdio MCP servers, which run on the host |
| Workspace | You choose mountless, direct or clone mode at creation | `sbx run` / `sbx create` arguments | Fixed at creation; change it by recreating the sandbox |
| Credential proxy | API keys are injected into headers; values never stored in the VM | `sbx secret` (see [credentials.md](credentials.md)) | Plain-HTTP requests and the `transparent` proxy path get no injection |

## Default posture

A sandbox created with `sbx run claude` and no other flag behaves as follows.

**Network.** All outbound TCP, including HTTP, HTTPS and SSH, is blocked unless a rule allows the
destination. The rules come from the preset chosen at first use, the rules you add, kit rules and, when
enforced, the organization policy. The **Balanced** preset allows common development services through broad
wildcards (`*.googleapis.com` and similar cover many services beyond AI APIs): run `sbx policy ls` and
remove what the project does not need. DNS uses the sandbox's internal resolver, which enforces policy.

**Workspace.** The current directory is mounted read-write. The agent can create, modify and delete any file
in it, including hidden files, configuration, build scripts and Git hooks. A workspace whose resolved path
overlaps the Docker Sandboxes configuration, state or filesystem-credential directories is rejected, even
for read-only access; choose a narrower directory rather than switching on
`mounts.allowSensitiveState` (see [configuration.md](configuration.md)).

**Skills.** Supported agents get the shared skills store mounted read-only (experimental; see
[workflows.md](workflows.md#agent-skills-store-experimental)).

**Credentials.** None, until you provide them with `sbx secret` or environment variables. Environment
variables are readable by every process inside the sandbox; treat them as configuration, not as a secret
store.

**Inside the sandbox** the agent runs as a non-root user with sudo, has a private Docker Engine, installs
packages with `apt`, `pip`, `npm` and others, and reads and writes the whole VM filesystem. Everything it
installs or creates persists across stop and start. `sbx rm` deletes the VM and its contents; directly
mounted workspace files and the skills store stay on the host.

**Blocked for every sandbox, whatever the policy says**: host filesystem access outside mounted workspaces
and the skills store, the host Docker daemon, direct network communication between sandboxes, and ICMP.

## Workspace modes

| Mode | Command | Agent edits | Host risk | Choose when |
| --- | --- | --- | --- | --- |
| Direct mount | `sbx run claude` or `sbx run claude <path>` | Your working tree, live | High: any file in the path, including Git hooks and CI config | Focused work on one branch, reviewed turn by turn |
| Clone mode | `sbx run --clone claude .` | A private clone inside the VM | Medium: the repository is still readable, untracked and ignored files included | Unfamiliar agent, several agents on one repository, keep the tree clean |
| Host worktree | `git worktree add ...` then `sbx run claude ../wt` | The worktree, live; no Git access | Same as direct mount, limited to the worktree | Edits visible in a separate directory, Git handled on the host |
| Mountless | `sbx create --name scratch claude` | Only the sandbox filesystem | Low: nothing shared but the skills store | Untrusted work, one sandbox per project, results pushed through Git |

Clone mode protects the host repository from **modification, not inspection**. The repository is mounted
read-only at `/run/sandbox/source` with untracked files and files excluded by `.gitignore`, so a `.env` in
the working directory is readable by the agent. Keep secrets outside the working directory or rely on
credential injection.

Direct mounts enforce access **by path**. A workspace file that is a hard link to a file outside the
workspace gives the agent read and write access to that file through the workspace path, and filesystem
policy does not block it because it evaluates the workspace path. Symlinks pointing outside the workspace
are not followed.

Sandbox environment files (`sbxenv.yaml`) can declare lifecycle and credential commands that run **on the
host with your privileges**. `sbx` shows them in a plan and asks for approval: review the plan before
approving (see [configuration.md](configuration.md)).

## Review after a direct-mount session

In direct mode the agent edited the same files you see, including files that execute code when you commit,
push, build or open the project. Treat sandbox-modified files like a pull request from an untrusted
contributor: review before running anything.

- `git status` and `git diff` for ordinary changes.
- `ls -la .git/hooks/` — Git hooks live under `.git/` and never appear in `git diff`.
- CI configuration: `.github/workflows/`, `.gitlab-ci.yml` — runs on push.
- Build files: `Makefile`, `package.json` scripts, `Cargo.toml` — run on build or install.
- IDE configuration: `.vscode/tasks.json`, `.idea/` run configurations — can run when the project opens.
- AI project configuration: `.claude/settings.json`, `.codex/config.toml` — can define hooks and startup
  commands.

Also check the host clipboard before pasting on the host after running untrusted code: a process in a
local sandbox can write text to it.

## Narrow channels worth knowing

- **Shared skills store.** With `--skills readwrite`, one sandbox can change the instructions or scripts
  another sandbox (even a `readonly` one) later loads. That puts the participating sandboxes in the same
  trust boundary. It does not expose the rest of the host filesystem, and the store is not executed on the
  host. Create the sandbox with `--skills=off` to stay outside this boundary.
- **Local stdio MCP servers** registered with the gateway run on the host, not in the VM. A server that
  starts a host process or a host Docker container runs with host permissions and host isolation, not
  sandbox isolation. Register only servers you trust (see [mcp-gateway.md](mcp-gateway.md)).
- **Kits** run their install commands with root privileges inside the sandbox, which is safe for the host
  but is a supply-chain risk for the agent's environment. Kit installs are restricted to an allowlist of
  sources that defaults to Docker Hub only (see [kits.md](kits.md)).
- **Clipboard.** Text paste works because the terminal sends it. Reading a clipboard image from the host
  is opt-in (`clipboard.imagePaste`): when on, a sandbox process can read host clipboard images on paste.
- **SSH agent forwarding** is on by default. Private keys stay on the host, but any process inside the
  sandbox can ask the forwarded agent to authenticate or sign.
- **Remote storage as workspace.** Avoid network drives, SMB or NFS shares and cloud-synced folders as
  workspaces: every file operation crosses the network and slows the agent down.

## Organization governance

On a single machine, rules are local. When an organization policy is enforced for the user (a paid plan),
only organization allow rules are evaluated: local and kit allow rules become inactive, local deny rules
still apply, and the organization can also restrict which host paths sandboxes mount and which MCP servers
they may use. Enforcement fails closed: when the policy cannot be resolved, every request and mount is
blocked.

`sbx policy ls` shows the status in its first line (`Governance: Managed by <org>`, `Sync: ...`,
`Hidden: ...`). See [network-policy.md](network-policy.md#organization-governance-interplay) for what to do
with it.

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when the
installed version differs.

- Security model — https://docs.docker.com/ai/sandboxes/security/
- Isolation layers — https://docs.docker.com/ai/sandboxes/security/isolation/
- Default security posture — https://docs.docker.com/ai/sandboxes/security/defaults/
- Workspace modes and Git — https://docs.docker.com/ai/sandboxes/workflows/git/
- Architecture — https://docs.docker.com/ai/sandboxes/architecture/
