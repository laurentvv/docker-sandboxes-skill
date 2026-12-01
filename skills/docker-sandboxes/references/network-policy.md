# Local network policy

Read this when a sandboxed agent cannot reach a destination (package installs, API calls, Git over SSH, a
service on the host), when you need to allow or block one — globally, for a single sandbox, or down to an
HTTP method and path — when a request comes back "Approval required", and before running sandboxes from a
script. Cloud sandboxes use a separate policy: see [cloud.md](cloud.md).

## Contents

- [How a request is evaluated](#how-a-request-is-evaluated) — sources of rules, precedence, fallback
- [Presets](#presets) — Open, Balanced, Locked Down
- [Before the first non-interactive run](#before-the-first-non-interactive-run) — the error scripts hit
- [Add and remove rules](#add-and-remove-rules) — `sbx policy allow|deny|rm network`
- [Rules for one sandbox](#rules-for-one-sandbox) — `--sandbox`, `--deny-network`
- [HTTP method, path and query rules](#http-method-path-and-query-rules) — allow part of an API
- [Destination syntax](#destination-syntax) — hostnames, wildcards, ports, CIDR
- [Approval requests](#approval-requests) — what to do with "Approval required"
- [Inspect what applies](#inspect-what-applies) — `sbx policy ls`, filters, rule IDs
- [Test and monitor](#test-and-monitor) — `sbx policy check`, `sbx policy log`
- [Outbound UDP (experimental)](#outbound-udp-experimental) — and ICMP
- [Reach a service on the host](#reach-a-service-on-the-host) — `host.docker.internal`
- [Non-HTTP connections](#non-http-connections) — SSH and other raw TCP
- [Organization governance interplay](#organization-governance-interplay) — when rules come from above
- [Symptom quick reference](#symptom-quick-reference) — error to command

## How a request is evaluated

Every outbound TCP request from a sandbox, including HTTP, HTTPS and SSH, passes through a proxy on the host.
The proxy checks the destination against the rules before the request leaves the machine, so the agent cannot
bypass them from inside. Rules come from three sources: your local policy (the preset plus the rules you add),
the kits the sandbox uses, and your organization.

- A destination is **allowed if any rule allows it**.
- A **deny rule from any source wins** over any allow rule.
- Kit rules apply under every preset, including Locked Down, because a preset is not an explicit deny rule.
- A request that **no rule matches** is allowed under Open. Under Balanced and Locked Down it is blocked and
  recorded as an approval request, so nothing is refused silently while someone can approve it.

## Presets

The first `sbx run` in an interactive terminal asks for a preset when none is set. A preset that is already
set, including one carried over from an earlier installation, is reused without a prompt.

| Preset | CLI value | Behaviour |
| --- | --- | --- |
| Open | `allow-all` | All outbound TCP allowed. Same as `sbx policy allow network "**"`. |
| Balanced | `balanced` | Default deny plus a baseline allowlist: AI provider APIs, package managers, OS package repositories, code hosts, container registries, cloud services, certificate validation. |
| Locked Down | `deny-all` | No baseline allow rules. Every destination needs an allow rule from you or a kit. |

Balanced is the sensible default for most work. Run `sbx policy ls` after choosing it to see exactly what it
allows; the baseline uses broad wildcards, so remove entries the project does not need.

## Before the first non-interactive run

In CI, scripts and other terminals without a prompt, commands that work with sandboxes (`sbx run`,
`sbx create`, `sbx exec`) fail with `global network policy has not been initialized` until a preset is set.
Set it first:

```console
$ sbx policy init balanced
```

Values: `allow-all`, `balanced`, `deny-all`. `sbx policy init` only works before a preset is set. To change
the preset afterwards, reset local policy — which deletes every local rule, including approved destinations,
and restarts the daemon, so running sandboxes stop:

```console
$ sbx policy reset --force
```

## Add and remove rules

Rules take effect immediately and apply to every sandbox unless scoped:

```console
$ sbx policy allow network api.anthropic.com
$ sbx policy deny network ads.example.com
$ sbx policy allow network "api.anthropic.com,*.npmjs.org,*.pypi.org"
```

Remove a rule by its resource or by its rule ID. For an HTTP rule, repeat the method, path and query flags
it was added with, or use the ID:

```console
$ sbx policy rm network --resource ads.example.com
$ sbx policy rm network --id <RULE_ID>
```

Find rule IDs with `sbx policy ls --wide`. `sbx policy rm` fails when nothing matches, so list first in
scripts.

## Rules for one sandbox

`--sandbox` scopes a rule to one sandbox. The rule shows in `sbx policy ls <name>` and disappears with the
sandbox:

```console
$ sbx policy allow network --sandbox my-sandbox api.example.com
$ sbx policy deny network --sandbox my-sandbox openrouter.ai
```

Deny rules can also be added when the sandbox is created, repeated as needed, with `--deny-network` on
`sbx run` or `sbx create`. This is the way to block a destination a kit allows: a deny rule beats the kit's
allow rule, and it stays valid under organization governance because a local deny can only narrow access.

```console
$ sbx create --deny-network ads.example.com --name my-sandbox claude .
```

## HTTP method, path and query rules

An HTTP rule narrows a host to specific requests, so an agent can read from an API without writing to it.

```console
$ sbx policy allow network api.github.com --method GET --path '/repos/org/project/**'
$ sbx policy allow network api.github.com --method GET,HEAD
$ sbx policy allow network api.example.com --method GET --path '/search' \
    --query 'team=platform' --query 'label=release*'
$ sbx policy allow network api.example.com
$ sbx policy deny network api.example.com --method POST --path '/admin/**'
```

What is easy to get wrong:

- Write the host without a scheme (`api.github.com`, not `https://api.github.com`). A port is allowed. It must
  be a hostname: IP addresses and CIDR ranges need a plain host rule without `--method` or `--path`.
- A rule takes **one path**, and a path needs a method. Repeating `--path` keeps only the last value, and a
  comma inside a path is literal, so add one rule per path.
- Quote the path so the shell does not expand the wildcard. Paths must start with `/` and be canonical:
  no percent-encoding, repeated or trailing slashes, control characters, or `.` segment. `*` matches within
  one segment, `**` any depth, and a pattern without a wildcard matches exactly. ASCII letter case is
  ignored. Keep query strings out of `--path`; use `--query`.
- Methods: `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `CONNECT`, `TRACE`, or `ANY` for all of
  them. `ANY` cannot be combined with specific methods.
- `--query` takes exact `name=value` pairs, repeatable, with a single `*` at the start or end of a value for
  prefix or suffix matching and `*` alone for any value. Every listed parameter must match. Write values in
  URL query encoding (`%2B` for a literal plus, `%2A` for a literal asterisk).
- How rules combine: host allow alone allows every request. HTTP allow alone allows only matching requests.
  Host allow plus HTTP deny blocks the matching requests and keeps the rest. A host deny is final: an HTTP
  allow cannot reopen the host.
- HTTP rules never match non-HTTP traffic such as SSH. Control those with host rules.

## Destination syntax

| Pattern | Matches |
| --- | --- |
| `example.com` | `example.com` on any port, not its subdomains |
| `*.example.com` | One subdomain level, any port (`api.example.com`) |
| `**.example.com` | Any depth, any port (`api.example.com`, `v2.api.example.com`) |
| `example.com:443` | `example.com` on port 443 only |
| `10.0.0.0/8`, `2001:db8::/32` | CIDR ranges, IPv4 and IPv6 |

Hostnames are case-insensitive. `example.com` and `*.example.com` do not cover each other: list both when you
need the root domain and its subdomains.

Local rules match the hostname attributed to the connection (TLS SNI or HTTP `Host`), with limits: on
connections the proxy does not decrypt the `Host` header is not checked, and on some cleartext connections only
the first request is. A denied host that shares an IP address with an allowed host can therefore still be
reachable. Treat hostname deny rules as a strong guardrail, not as a hard wall.

## Approval requests

When a sandbox reaches a destination no rule covers under Balanced or Locked Down, the request is blocked and
the sandbox receives a message such as:

```text
Approval required for api.example.com.
Review and respond with:
  sbx policy approval ls
```

```console
$ sbx policy approval ls
$ sbx policy approval inspect network:<id>
$ sbx policy approval respond network:<id> --option allow
```

`--option dismiss` keeps the destination blocked and it will be asked about again. The request that triggered
the approval does not wait for the answer: it was already denied, and approving affects later requests, so
retry the operation afterwards. Repeated attempts collapse into one entry.

Approving records a rule scoped to the sandbox that asked, for exactly what it asked: one host and port
(`api.example.com:443` and `api.example.com:8443` are approved separately), or the method and exact path when
an HTTP rule matched. Another sandbox reaching the same destination asks again. A request matched by a deny
rule is blocked without asking.

Review and revoke approvals with `sbx policy ls --wide --created-via approval`, then
`sbx policy rm network --sandbox <name> --id <RULE_ID>`.

## Inspect what applies

`sbx policy ls` lists every active policy with its source (`local`, `kit`, `org`), what it applies to (`all`
or `sandbox:<name>`) and a summary of rules. The `default-deny-all` row is the built-in fallback; it never
overrides an allow rule.

```console
$ sbx policy ls my-sandbox            # global policies plus those scoped to this sandbox
$ sbx policy ls --wide                # one row per rule, with rule IDs, methods and paths
$ sbx policy inspect local-policy     # one policy or rule in full
$ sbx policy ls my-sandbox --source kit --wide
$ sbx policy ls --type http
```

Filters: `--type network|http|filesystem`, `--source local|kit|org`, `--decision allow|deny`,
`--protocol tcp|udp`, `--created-via default|added|provisioned|approval`, `--profile`. When the listing
contains HTTP rules, counts are split between `L4` (whole destination) and `L7` (method and path).

## Test and monitor

`sbx policy check network` answers Allowed or Denied before anything runs. It exits with status 1 when
denied, never creates an approval request, and evaluates the host only — to test an HTTP rule, send a real
request from inside the sandbox. The target can be a hostname, `host:port`, an IP address or a URL (only its
host and port are used); without a port it checks 443.

```console
$ sbx policy check network --sandbox my-sandbox api.example.com:443
$ sbx policy check network --json https://api.example.com/v1
```

`sbx policy log` shows which hosts sandboxes contacted, which rule matched and how the request left the
sandbox. It records hosts, not methods or paths.

```console
$ sbx policy log my-sandbox
$ sbx policy log --limit 20
$ sbx policy log --json
```

The JSON document is `{updated_at, allowed: [...], blocked: [...]}`; each entry has `sandbox_id`, `host`,
`proxy_type`, `rule`, `reason`, `count`, `first_seen` and `last_seen`. The `PROXY` column explains most
"valid key but still unauthorized" reports:

| Value | Meaning |
| --- | --- |
| `forward` | Went through the forward proxy. Credential injection available. |
| `forward-bypass` | Forward proxy without credential injection. |
| `transparent` | Intercepted transparently. Policy enforced, **no credential injection**: a client that ignores `HTTP_PROXY` (often a process inside a container built by the agent) lands here. |
| `network` | Non-HTTP traffic. |
| `browser-open` | A sandbox process asked to open a URL in the host browser; policy is enforced first. |

## Outbound UDP (experimental)

UDP egress is off by default and needs two settings before UDP rules have any effect:

```console
$ sbx settings set platform.allowExperimentalFeatures true
$ sbx settings set feature.udp-egress true
$ sbx policy allow network --protocol udp api.example.com:443
```

Allow rules are TCP by default; `--protocol tcp,udp` covers both, and deny rules apply to both protocols unless
narrowed. Some UDP is blocked regardless: traffic that needs an HTTP, SOCKS5 or PAC-selected proxy, and local
network destinations (multicast, link-local, broadcast), so discovery protocols such as mDNS and SSDP do not
work from a sandbox. ICMP is blocked and cannot be unblocked.

## Reach a service on the host

`127.0.0.1` and the machine's LAN address are not reachable from inside a sandbox. Use `host.docker.internal`;
the proxy translates it to `localhost`, so the rule must allow `localhost` with the service's port:

```console
$ sbx policy allow network localhost:11434
$ sbx exec my-sandbox -- curl -s http://host.docker.internal:11434
```

## Non-HTTP connections

SSH and other raw TCP need a host rule, optionally with a port. A hostname rule works when the sandbox looked
the name up in DNS; a destination used by raw IP needs an address rule. Prefer HTTPS Git URLs inside sandboxes
when SSH is not required.

```console
$ sbx policy allow network "myhost:22"
$ sbx policy allow network "10.1.2.3:22"
```

## Organization governance interplay

When an organization policy is enforced for the user, `sbx policy ls` starts with a status line such as
`Governance: Managed by my-org · Sync: OK, last synced 08:21:01 · Hidden: 9 inactive rules`. Then:

- Local and kit **allow rules are not evaluated**; local deny rules still apply. An allow rule that has no
  effect is the symptom. Confirm with `sbx policy ls --wide --include-inactive`: the rule shows `inactive`.
  Ask an administrator for the access instead of adding rules.
- Policy changes take up to 5 minutes to arrive. `sbx policy refresh` applies them at once without restarting
  the daemon, but only to new connections: restart a sandbox to close connections opened under the old policy.
  Do not use `sbx policy reset` for this — it deletes local rules.
- Enforcement fails closed. `Denied because governance could not be resolved`: check for
  `Governance: Unresolved` in `sbx policy ls` and contact an administrator (usually an account in several
  governed organizations). `Denied because the policy snapshot is stale`: check the network, then `sbx login`.
- Mounts can be denied too. A `mount policy denied` error names each path, the access denied (`fs:mount:read`
  or `fs:mount:write`) and the rule that matched; `sbx ls` shows `(blocked by policy)` after the workspace,
  and such a sandbox cannot start but can be removed. Common causes: `*` where `**` was meant (`*` matches one
  path segment), a read-only rule for a writable workspace (it needs both `read` and `write`), environment
  variables such as `%USERPROFILE%` or `$HOME` (only `~` is expanded), another OS's path format, and
  case-sensitive paths on macOS and Linux.

Organization policies are limited to 100 policies per organization (all types combined), 250 rules per network
or filesystem policy, and 350 KB per policy.

## Symptom quick reference

| Symptom | Do |
| --- | --- |
| `global network policy has not been initialized` | `sbx policy init balanced` before running |
| Agent cannot install packages or call an API | `sbx policy log` for blocked hosts, then `sbx policy allow network ...` |
| `Approval required for <host>` | `sbx policy approval ls`, `sbx policy approval respond <id> --option allow`, retry |
| A local allow rule has no effect | `sbx policy ls` for `Governance: Managed by`, then `--include-inactive` |
| Every request is blocked | Fail-closed governance: read the denial message and the status line |
| A method or path is blocked on an allowed host | `sbx policy ls --type http` |
| API calls fail although the key is valid | `sbx policy log`: `transparent` means no credential injection (see [credentials.md](credentials.md)) |
| SSH or other non-HTTP connection fails | Host rule `"myhost:22"` or an address rule |
| `mount policy denied` | Read the denied access and rule; see the causes above |

## Sources

Official pages this file distils (`docker/docs` @ `d24e3d8c`, sbx v0.55.0). Fetch the live page when the
installed version differs.

- Local policy and presets — https://docs.docker.com/ai/governance/local/
- Manage local network rules — https://docs.docker.com/ai/governance/local/network-rules/
- Respond to approval requests — https://docs.docker.com/ai/governance/local/approvals/
- Inspect policy status and rules — https://docs.docker.com/ai/governance/local/inspect/
- Test and monitor network policy — https://docs.docker.com/ai/governance/local/test-monitor/
- Network and HTTP rule syntax — https://docs.docker.com/ai/governance/reference/network-rules/
- Troubleshoot governance — https://docs.docker.com/ai/governance/troubleshooting/
- Host services — https://docs.docker.com/ai/sandboxes/workflows/development/
