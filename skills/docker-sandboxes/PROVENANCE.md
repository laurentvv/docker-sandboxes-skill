# Provenance

## Sources

- Official documentation: repository `docker/docs`, commit `d24e3d8c6ef857fb3d9c72d801c22a927fcffe8f`
  (2026-11-30), paths `content/manuals/ai/sandboxes/**`, `content/manuals/ai/sandboxes-api/**`,
  `content/manuals/ai/governance/**` and `content/manuals/agentic-platform/**` (150 markdown files).
  Live pages: https://docs.docker.com/ai/sandboxes/. The upstream repository is Apache-2.0; this skill
  distils the documentation into original wording, tables and examples and does not reproduce its text.
- CLI cross-check: Docker Sandboxes `sbx` v0.55.0 (build 46438929366.1) installed on the authoring machine,
  identical to the latest release documented in the snapshot. Its full `--help` tree (137 commands) was
  dumped read-only and used as ground truth for commands and flags. Only `--help` invocations were run; no
  sandbox was created, started or modified.

## What was verified and how

Scripted checks over every skill file (verifiers kept out of the repository, in the authoring scratch area):

- **CLI drift check**: all 882 `sbx ...` invocations written in the files (command path, long and short
  flags) validated against the v0.55.0 help tree (137 commands). Flags that appear only in a command's own
  usage examples or behind experimental settings are recognised as such.
- **Source grounding**: all 2,178 single-word code spans (settings keys, paths, service names, literals)
  checked to appear verbatim in the documentation snapshot or the help dump, so no identifier is invented.
  Three invented identifiers found by this check were removed (an undocumented kit capability, an invented
  SDK option-object name, an ungrounded path shorthand).
- **Links**: all 293 relative links and anchors resolve to an existing file and heading.
- **Frontmatter**: validated with the skill-creator `quick_validate.py`.
- Known debt: `references/configuration.md` (829 lines) and `references/kits.md` (551 lines) exceed the
  450-line budget set for reference files; correct but not yet tightened.

## Known documentation errata (verified against sbx v0.55.0)

- The Troubleshooting page shows `sbx start <name>`, which does not exist in v0.55.0; use
  `sbx run --name <name>` to restart a stopped sandbox.
- `sbx ports` is a deprecated hidden alias of `sbx port ls|publish|unpublish`, still shown on some pages.
- `sbx events` exists but is hidden from the command list.
- The Authenticate-tools page shows `-g` on registry secrets: deprecated alias of the default global scope.

## Test status

- Static checks above: green at authoring time (drift 882/0, grounding 2178/0, links 293/0).
- Behavioural tests: `evals/evals.json` holds three no-side-effect scenarios (clone-mode plan, CI workflow
  repair, port publishing on re-attach) intended for the skill-creator test loop (runs with and without the
  skill, human review). Not run yet at authoring time.
