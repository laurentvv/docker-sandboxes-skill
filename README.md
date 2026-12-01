# docker-sandboxes — an Agent Skill for Docker Sandboxes (`sbx`)

[![sbx CLI](https://img.shields.io/badge/sbx-0.55.0-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/ai/sandboxes/)
[![Docs pinned](https://img.shields.io/badge/docs%20pinned-docker%2Fdocs%20%40%20d24e3d8c-6a737d)](https://github.com/docker/docs)
[![Format](https://img.shields.io/badge/format-Agent%20Skills%20(SKILL.md)-222)](https://docs.docker.com/ai/sandboxes/workflows/agent-skills/)
[![License MIT](https://img.shields.io/badge/license-MIT-green)](#license--provenance)

**A skill that teaches a coding agent to operate Docker Sandboxes safely: run AI agents in isolated microVM
sandboxes locally or in Docker's cloud, choose the right workspace mode, manage network policy, credentials,
kits, MCP servers, schedules and the Sandboxes API — with every command verified against the shipped CLI.**

Docker Sandboxes is the `sbx` CLI that runs each AI coding agent (Claude Code, Codex, Copilot, Cursor,
OpenCode, Droid, …) inside its own microVM: separate kernel, filesystem, Docker Engine and network, with
deny-by-default egress and host-side credential injection. The official documentation is thorough — but a
coding agent still has to choose a workspace mode, know which flags are create-time only, which store holds
which secret, and why a request fails on the `transparent` proxy path. This skill turns that operating
knowledge into an on-demand reference an agent can load while it works, and it fixes what the docs get wrong
(see [Errata](#documentation-errata-fixed-by-this-skill)).

## Prerequisites & install

The `sbx` CLI and local sandbox compute are free, including commercially, and `sbx` **does not need Docker
Desktop or Docker Engine** on the host.

| Platform | Install `sbx` | Extra for **local** sandboxes |
| --- | --- | --- |
| macOS 14+ (Apple silicon) | `brew trust docker/tap` then `brew install docker/tap/sbx` | Nothing more |
| Windows 11 (64-bit Intel/AMD) | `winget install -h Docker.sbx` (per-user, no admin), or the machine-wide MSI from the [releases page](https://github.com/docker/sbx-releases/releases) | Windows Hypervisor Platform, from an elevated PowerShell: `Enable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform -All` |
| Ubuntu 24.04+ | `curl -fsSL https://get.docker.com \| sudo SBX=1 sh` (Engine + `sbx`), or `REPO_ONLY=1` then `sudo apt install docker-sbx` | KVM available (`lsmod \| grep kvm`) and your user in the `kvm` group (`sudo usermod -aG kvm $USER`) |

Notes: Ubuntu derivatives (Linux Mint, Pop!_OS) are not supported by the convenience script; local sandboxes
inside a VM need nested virtualization; **cloud** sandboxes need `sbx` 0.45.0+ and no local virtualization at
all.

Then sign in and pick a network preset (the CLI asks at the first run in an interactive terminal; set it
explicitly for scripts):

```console
$ sbx login                                    # browser OAuth; in CI: echo "$DOCKER_PAT" | sbx login --username <id> --password-stdin
$ sbx policy init balanced                     # allow-all | balanced | deny-all
$ sbx run --name my-sandbox claude             # first run pulls the agent image
```

More detail: the official [Install](https://docs.docker.com/ai/sandboxes/install/) and
[Get started locally](https://docs.docker.com/ai/sandboxes/get-started/) pages — or the skill's own
[Before the first run](skills/docker-sandboxes/references/cli.md#before-the-first-run) section.

## What's inside

```
skills/docker-sandboxes/
├── SKILL.md            # mental model, 8 anti-mistake rules, workspace-mode decision guide,
│                       # task -> command -> reference routing, machine-safety charter
├── references/         # 12 on-demand deep dives (each: table of contents + sourced)
│   ├── cli.md              # lifecycle: run/create/attach, `--` args, workspaces, env, exec, cp,
│   │                       # ports, templates, stop/rm/prune, scripted output, v0.48.0 migration, command map
│   ├── security.md         # trust boundaries, 5 isolation layers, default posture, workspace risks,
│   │                       # post-session review checklist
│   ├── network-policy.md   # presets, allow/deny (host, per-sandbox, HTTP L7), approvals, UDP, monitoring,
│   │                       # organization governance, symptom quick reference
│   ├── credentials.md      # proxy injection, sbx secret, dynamic sources (1Password/AWS), custom secrets,
│   │                       # registries, kit credential bindings, SSH agent, CI recipe
│   ├── workflows.md        # Git strategies (direct/clone/worktree/mountless), build & test, services,
│   │                       # CI/headless, shared agent skills store
│   ├── troubleshooting.md  # diagnose-first, symptom index, TLS-inspecting proxies, Git/SSH fixes, FAQ, errata
│   ├── configuration.md    # sbx settings keys, sbxenv.yaml, models, GPU passthrough, registry mirror, upstream proxy
│   ├── kits.md             # using kits, kit security knobs, persistent volumes, authoring, building, debugging
│   ├── mcp-gateway.md      # registering MCP servers, OAuth and header secrets, static/dynamic mode, governance
│   ├── agents.md           # every supported agent (auth, startup command) + editor/app integrations over SSH
│   ├── cloud.md            # sbx --cloud: resources, TTL, public port URLs, cloud secrets/policy, schedules,
│   │                       # volumes, sbx move, cloud-only limitations
│   └── api-sdk.md          # Sandboxes API and SDKs: auth, lifecycle recipes, errors, limits, cookbook index
├── evals/evals.json    # 3 no-side-effect test scenarios (clone-mode plan, CI repair, port re-attach)
├── PROVENANCE.md       # pinned sources, verification method and numbers, known debt
└── LICENSE             # MIT
```

## How to use it

Any agent that reads `SKILL.md` folders (Claude Code, Codex, ZCode, …) can use the skill:

```bash
# clone the repository and point your agent's skills directory at it
git clone https://github.com/<org>/docker-sandboxes-skill.git
# then either install it the way your agent expects, e.g. for Claude Code:
#   ~/.claude/skills/docker-sandboxes -> <repo>/skills/docker-sandboxes
# or run it inside a Docker Sandbox itself:
#   sbx skills add <org>/docker-sandboxes-skill
```

The frontmatter `description` triggers on Docker Sandboxes / `sbx` talk — "run this agent in a sandbox",
"the agent can't reach the registry from its sandbox", "isolate it from my machine" — and the body routes to
a single reference file per task, so context cost stays small.

The skill documents **sbx v0.55.0** and says so up front: it opens with `sbx version` and instructs the agent
to trust `sbx <command> --help` over the skill whenever versions differ.

## How it was verified

Everything in the skill was checked by scripts against two ground truths: the official documentation at a
pinned commit (`docker/docs` @ `d24e3d8c`, 2026-11-30 — the release that documents sbx 0.55.0) and the
`--help` tree of the installed sbx 0.55.0 CLI (137 commands, dumped read-only; no sandbox was ever created
during authoring).

| Check | Scope | Result |
| --- | --- | --- |
| CLI drift | every `sbx …` invocation in the files (commands + flags) | 882 checked, 0 unknown |
| Source grounding | every identifier (settings keys, paths, service names) | 2,178 spans, 0 invented |
| Links | every relative link and anchor | 293 checked, 0 broken |
| Frontmatter | skill-creator `quick_validate.py` | valid |

Behavioural evals (the 3 scenarios in `evals/evals.json`) are drafted but not yet run through a
with/without-skill test loop; see `PROVENANCE.md` for the honest status.

## Documentation errata fixed by this skill

Verified against the installed CLI, recorded in `PROVENANCE.md` and corrected in the reference files:

- The Troubleshooting page recommends `sbx start <name>` — **no such command in v0.55.0**; restart a stopped
  sandbox with `sbx run --name <name>`.
- `sbx ports` is a deprecated hidden alias; use `sbx port ls | publish | unpublish`.
- `sbx events` exists but is hidden from the command list.
- `--model`, `--provider`, `--gpu` exist but stay hidden until experimental settings are enabled
  (`feature.model`, `feature.sandbox-gpu`).
- `-g` on registry secrets is a deprecated alias of the default global scope.

## License & provenance

- Skill content: **MIT** (see [LICENSE](skills/docker-sandboxes/LICENSE)).
- Upstream documentation: Docker docs repository, Apache-2.0 — this skill distils it into original wording,
  tables and examples and does not reproduce its text. Sources are cited per reference file.
- Detailed provenance (pinned commit, verification method, numbers, known debt):
  [skills/docker-sandboxes/PROVENANCE.md](skills/docker-sandboxes/PROVENANCE.md).
