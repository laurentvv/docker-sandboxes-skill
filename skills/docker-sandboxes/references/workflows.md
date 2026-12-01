# Workflows: Git strategies, local services, CI and agent skills

Read this when deciding how an agent should receive code and hand it back (direct mount, clone mode, host
worktree, mountless), when running several agents on one repository, when the agent must build and test and
you need to reach a service it started, when running sandboxes from CI or a script, and when sharing skills
with sandboxed agents. Command syntax is in [cli.md](cli.md); the security behind each mode is in
[security.md](security.md).

## Contents

- [Choose how code moves](#choose-how-code-moves) — the four checkout strategies
- [Direct mode](#direct-mode) — live edits in your working tree
- [Clone mode](#clone-mode) — private clone, `sandbox-<name>` remote, parallel tasks
- [Host worktree](#host-worktree) — a branch per directory, Git handled on the host
- [Mountless sandbox](#mountless-sandbox) — everything inside the sandbox
- [Git details](#git-details) — ignore rules and commit signing
- [Build and test inside a sandbox](#build-and-test-inside-a-sandbox)
- [Reach a service](#reach-a-service) — sandbox to host, host to sandbox
- [CI and headless use](#ci-and-headless-use)
- [Agent skills store (experimental)](#agent-skills-store-experimental) — `sbx skills`
- [Agent configuration inside the sandbox](#agent-configuration-inside-the-sandbox)

## Choose how code moves

| Checkout | Changes visible in the host checkout | Agent can use Git |
| --- | --- | --- |
| Direct mount | Immediately | Yes |
| Mounted host worktree | Immediately, in the worktree | No |
| Clone mode (`--clone`) | After checking out or merging a fetched branch | Yes |
| Mountless sandbox | After pulling committed work from a Git remote | Yes |

Pick by how much you trust the agent and how you want to review:

- Collaborating turn by turn on one branch: direct mode.
- An unfamiliar agent, several agents on one repository, or a working tree that must stay clean: clone mode.
- Edits visible in a separate directory, with commits made on the host: a host worktree.
- The agent manages branches, worktrees and pushes results for review: a mountless sandbox.

For simultaneous tasks, have the agent create a separate worktree or clone per task. This works in clone mode
and in mountless sandboxes, and it keeps Git available to the agent. Branches alone do not isolate edits in a
shared working directory. Worktrees inside one sandbox share its tools and services: use separate sandboxes
when tasks also need independent environments.

## Direct mode

The sandbox mounts the working tree; the agent edits files in place. Both sides can use Git, so agree on who
manages branches and commits. Switching branches on either side changes the files both sides see.

```console
$ git checkout -b feat/my-feature
$ sbx run claude
$ git diff
$ git add -p
$ git commit
$ git push -u origin feat/my-feature
```

Review the files that execute code implicitly before committing, pushing or building (see
[security.md](security.md#review-after-a-direct-mount-session)).

## Clone mode

`sbx` clones the repository inside the sandbox; the host repository is mounted read-only at
`/run/sandbox/source`. The clone is independent, not a worktree linked to the host checkout.

```console
$ sbx run --clone claude .
```

Ask the agent to create a branch before it edits ("Create a branch `feat/my-feature` and make the changes."),
then bring the work back:

```console
$ git fetch sandbox-<name>
$ git log sandbox-<name>/feat/my-feature
$ git diff main..sandbox-<name>/feat/my-feature
$ git checkout -b feat/my-feature sandbox-<name>/feat/my-feature
$ git push -u origin feat/my-feature
```

Or ask the agent to push the branch to `origin` and open the pull request itself (it needs a
[GitHub credential](credentials.md)).

The `sandbox-<name>` remote on the host:

- Fetching goes through the daemon socket, restricted to your host user.
- `sbx stop` makes the remote unavailable; fetching does not start the sandbox. Starting it refreshes the
  remote configuration. `sbx rm` removes the remote with the sandbox.
- The in-sandbox clone inherits the host remotes such as `origin` and `upstream`, except local-path remotes
  (`file://` or filesystem paths). To fetch host commits through `origin` instead, set
  `clone.originFromSource` so that `origin` points at the read-only host repository.
- For Git clients that ignore the remote's `uploadpack` setting, `sbx settings set clone.legacyTcpRemote true`
  switches to a TCP transport at the next start. That mode exposes the repository through an unauthenticated
  localhost Git port that other local accounts on the host can reach, and it reserves port 9418, which cannot
  be published.

Parallel tasks in one clone-mode sandbox: open the agent's multi-session view and dispatch each task to its
own background session, with a project instruction such as:

```markdown
For each simultaneous task, create a separate Git worktree with its own branch and make all changes for
that task in that worktree.
```

Then `git fetch sandbox-<name>` and review `sandbox-<name>/feat/task-a`, `sandbox-<name>/feat/task-b`, and so
on. `--clone` is a create-time flag: to run both modes on one repository, create two named sandboxes.

## Host worktree

Give a task its own branch and directory while edits stay visible on the host. The sandbox mounts only the
worktree directory, so the agent cannot resolve the `.git` pointer file: it can edit files but cannot commit,
branch or check status.

```console
$ git worktree add -b feat/my-feature ../my-feature-work
$ sbx run claude ../my-feature-work
$ cd ../my-feature-work
$ git diff
$ git add -p && git commit
$ git push -u origin feat/my-feature
```

## Mountless sandbox

No host workspace: the agent clones the repository inside the sandbox and keeps the checkout, dependencies and
tools there. Files persist across stops and disappear with `sbx rm`, so push any work worth keeping first.

```console
$ sbx create --name my-project claude
$ sbx run --name my-project
```

One sandbox per project can be reused across tasks, with a worktree per task. A mountless sandbox can also
come from an `sbxenv.yaml` without `workspace` or `additionalWorkspaces`, started with `sbx env run` (see
[configuration.md](configuration.md)).

## Git details

**Ignore rules.** Git inside the sandbox receives a snapshot of the paths ignored on the host at creation,
not the host-specific patterns. Those patterns do not apply to files created later, but ignored directories
still cover files added inside them. This applies when the primary workspace is a Git repository root;
repository `.gitignore` files work as usual. Ignore rules never restrict the agent's access to files.

**Commit signing with SSH.** SSH agent forwarding is on by default (see
[credentials.md](credentials.md#ssh-agent)), so the agent can sign with a key loaded in your host agent. The
private key never leaves the host. Inside the sandbox, refer to the forwarded key rather than to a host file
path:

```console
$ ssh-add ~/.ssh/id_ed25519            # on the host
$ ssh-add -L                           # confirm the key appears
$ git config --global gpg.format ssh                        # inside the sandbox
$ git config --global user.signingkey "key::$(ssh-add -L | head -n 1)"
$ git commit -S -m "feat: my change"
```

GPG and S/MIME keys are not available inside the sandbox. When a repository requires them, let the agent
change files without committing and commit on the host, or re-sign afterwards on the host:

```console
$ git rebase --exec 'git commit --amend --no-edit -S' origin/main
```

A warning about `gpg.ssh.allowedSignersFile` only means Git cannot verify the signature locally; the commit is
signed. To apply the signing configuration to a built-in agent automatically, package it as a mixin kit (see
[kits.md](kits.md)).

## Build and test inside a sandbox

The agent has sudo, so it installs packages, starts databases and prepares the environment. Installed
packages persist for the sandbox's lifetime; for repeated setup, package the environment as a template or a
kit. `docker build` and `docker compose up` run against the sandbox's private daemon: the containers never
appear in the host's `docker ps`, and all images, containers and volumes inside the sandbox are deleted with
it.

## Reach a service

A server started inside a sandbox is unreachable from the host until its port is published. A service on the
host is unreachable from inside the sandbox through `127.0.0.1` or a LAN address.

```console
$ sbx run --publish 8080:3000 --name my-sandbox claude     # know the port at creation
$ sbx port publish my-sandbox 8080:3000                     # later, from another terminal
$ open http://localhost:8080
$ sbx port publish my-sandbox 3000                          # OS-assigned host port
$ sbx port ls my-sandbox                                    # read it
$ sbx policy allow network localhost:11434                  # a host service, by port
$ sbx exec my-sandbox -- curl -s http://host.docker.internal:11434
```

The sandboxed service must listen on `0.0.0.0` or `[::]`. Port details and lifecycle caveats are in
[cli.md](cli.md#publish-ports); the policy side is in [network-policy.md](network-policy.md#reach-a-service-on-the-host).

## CI and headless use

```console
$ echo "$DOCKER_PAT" | sbx login --username <your-docker-id> --password-stdin
$ sbx policy init balanced
$ sbx create --name ci-task --clone claude .
$ sbx exec ci-task -- claude --dangerously-skip-permissions -p "Review the code and commit your changes"
$ git fetch sandbox-ci-task
$ sbx rm --force ci-task
```

- The personal access token needs at least Read scope. Sign in before commands that need authentication;
  read-only commands and commands run with `--force` never open an interactive sign-in.
- A preset must be set, or `sbx run`, `sbx create` and `sbx exec` fail (see
  [network-policy.md](network-policy.md#before-the-first-non-interactive-run)). Workspace directories must
  exist before `sbx create` or `sbx run`.
- The pattern is `sbx create` in the background, tasks through `sbx exec`, then `sbx rm`. `sbx run` attaches an
  interactive agent session, which a runner cannot use.
- Agent credentials can be preconfigured as global secrets: `sbx secret import --all` imports every built-in
  service whose environment variable is set, and a secret store feeds one value with
  `sbx secret set anthropic --force -t "$ANTHROPIC_API_KEY"`. Kits that need a credential binding must have
  it created beforehand (see [credentials.md](credentials.md#credential-bindings-for-kits)).
- `sbx exec` returns the command's exit status; confirmations need `--force`. Details in
  [cli.md](cli.md#scripted-use).

Cloud sandboxes run the same jobs without local virtualization: see [cloud.md](cloud.md).

## Agent skills store (experimental)

`sbx` keeps skills in a persistent store that survives sandbox deletion and is mounted, read-only by default,
into new sandboxes running a supported agent. The store contents are mounted each time a sandbox starts, so
skills can be installed before or after creating it.

**From a Git repository.** The repository must contain valid `SKILL.md` files. `owner/repository` shorthand
and HTTPS or SSH Git URLs work.

```console
$ sbx skills add anthropics/skills
$ sbx skills add https://github.com/anthropics/skills --skill frontend-design --skill pdf
$ sbx skills ls
$ sbx skills update                     # or specific names
$ sbx skills rm frontend-design pdf     # asks first; --force in scripts
```

`sbx skills update` refreshes only skills installed with `sbx skills add`.

**From the host.** `sbx skills import --dry-run` previews, `sbx skills import` copies. Sources are scanned in
this order, and the first source holding a skill directory name wins:

| Agent | Host source | Mount target inside the sandbox |
| --- | --- | --- |
| Codex and Devin | `~/.agents/skills` | `/home/agent/.agents/skills` |
| Claude Code | `~/.claude/skills` | `/home/agent/.claude/skills` |
| OpenCode | `~/.config/opencode/skills` | `/home/agent/.config/opencode/skills` |
| Copilot | `~/.copilot/skills` | `/home/agent/.copilot/skills` |
| Cursor | `~/.cursor/skills` | `/home/agent/.cursor/skills` |
| Droid | `~/.factory/skills` | `/home/agent/.factory/skills` |

Import copies each skill directory and replaces it wholesale rather than merging; run it again to pick up
host updates. Top-level symlinks are followed, symlinks inside a skill and loose files are skipped, so replace
linked dependencies with real files first. An import over a repository-installed skill breaks its association
with the repository and `sbx skills update` no longer refreshes it. `--force` replaces without prompting.

The store lives at `~/Library/Application Support/com.docker.sandboxes/sandboxes/agent-skills` on macOS,
`~/.local/state/sandboxes/sandboxes/agent-skills` on Linux (under `$XDG_STATE_HOME` when set), and
`%LOCALAPPDATA%\DockerSandboxes\sandboxes\state\agent-skills` on Windows. `sbx reset` clears it.

**Access mode.** `--skills readonly|readwrite|off` on `sbx run` or `sbx create`, or the `skills.defaultMode`
setting for future sandboxes. The mode is applied at creation only: recreate a sandbox to change it. A
`readwrite` sandbox can change what other sandboxes, even `readonly` ones, later load, which puts them in one
trust boundary; use `--skills=off` to stay out of it. Agents scan for skills when a session starts, so start a
new session to see newly installed ones.

## Agent configuration inside the sandbox

Local sandboxes do not import user-level agent configuration: hooks and settings under `~/.claude` and
similar directories stay on the host. Project-level configuration in the working directory is available
inside the sandbox, and the shared skills store is the exception for skills. Keep project-specific skills and
configuration in the project, where they are versioned with the code, and do not symlink to host paths: a
sandboxed agent cannot follow them.

Agents run without approval prompts because the sandbox is the safety boundary. To get the prompts back,
change the permission mode inside the session (in Claude Code, `/permissions`), or set the launch command in an
`sbxenv.yaml` or in the agent's image (see [configuration.md](configuration.md) and [kits.md](kits.md)).

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when the
installed version differs.

- Use Git with sandboxes — https://docs.docker.com/ai/sandboxes/workflows/git/
- Develop and test locally — https://docs.docker.com/ai/sandboxes/workflows/development/
- Run sandboxes in CI — https://docs.docker.com/ai/sandboxes/workflows/automation/
- Share agent skills — https://docs.docker.com/ai/sandboxes/workflows/agent-skills/
- FAQ — https://docs.docker.com/ai/sandboxes/faq/
