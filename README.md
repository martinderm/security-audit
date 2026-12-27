# security-audit

Coding-agent skill for security guidance, unit reviews, diff reviews, threat-model drafts and six-phase
security audits with independently verified, machine-readable findings. Six-phase audit mode writes
`run-metadata.json`, `architecture.md`, `coverage-ledger.json`, `findings.json`, `REPORT.md`,
`FINDINGS-DETAIL.md` and `NEEDS-VALIDATION.md`, and validates the two data files
(`coverage-ledger.json` and `findings.json`) with zero-dependency Node.js validators against
`report-schema.json`.

## Usage

See [SKILL.md](SKILL.md) for modes, phases and rules. Guidance mode answers security questions and
focused reviews. Diff review mode reviews one change. Unit review mode runs the default full audit.
Six-phase audit mode runs all six phases with a coverage ledger and writes the audit artifacts.
Threat-model draft mode writes one draft file.

Typical triggers: `security audit this codebase`, `find security vulnerabilities in ./src`,
`review this diff for security`, `draft a threat model`, `do a security review, output to
runs/security-audit/<repo>/run-1`.

### Standard template for `AGENTS.md`

```markdown
## Security Audit Skill

Dieser Workspace nutzt den Shared Skill bei `../skills/security-audit/` für Sicherheitsaudits.
Ein Voll-Audit nur auf ausdrückliche Anfrage, mit Workspace-Lock und ohne Änderung am Ziel-Quellcode.
Siehe [SKILL.md](../skills/security-audit/SKILL.md) für Modi, Phasen und Grenzen.
```

## Requirements

- A coding agent with tool use and parallel sub-agents.
- Node.js 18 or later for the zero-dependency scripts, validators and tests.
- The two validators (`validate-findings.cjs` and `validate-coverage-ledger.cjs`) share
  `safe-open.cjs`. POSIX `O_NOFOLLOW`/`O_NONBLOCK` is the strongest input check; on Windows the
  validators use the upstream `lstat`/`open`/`fstat`/`lstat` identity check; other platforms without
  those flags fail closed unless `--unsafe-open` or `SECURITY_AUDIT_UNSAFE_OPEN=1` is passed. This
  workspace does not use `--unsafe-open` to relax an audit; without safe-open protection, report the
  blocker instead of relaxing the check.
- An OS-enforced sandbox for any target-controlled build, test, process, browser or fuzzer. Without
  that sandbox the skill runs no target code and keeps execution-dependent leads at
  `needs_validation`; static source evidence and existing-check results remain allowed.

## Tests

Run the bundled suites with `node --test` from this repository root:
`node --test *.test.cjs` (top-level validators and scripts) and the nested
suites in `diff-review/`, `unit-review/`, `deps/` and `delegate/`.

Tested on plain Windows (2026-12-24, Node 24.22.1): the top-level suites pass
(238 tests, 190 pass, 0 fail, 48 skipped for FIFO, symlink and POSIX-path cases unavailable on
plain Windows). The nested suites fail on plain Windows because their fixtures
need POSIX symlinks, POSIX paths and shell scripts (EPERM/ENOENT/exit 127);
upstream CI likewise runs them only on Linux and macOS. Run the full suite under
Linux, macOS or WSL2/Docker for complete coverage.

## Workspace integration

Consuming workspaces link the skill under `.agents/skills/`:

```powershell
New-Item -ItemType Junction -Path .agents/skills/security-audit -Target ..\skills\security-audit
```

On *nix:

```bash
ln -s ../skills/security-audit .agents/skills/security-audit
```

## Provenance

This repository is a fork of
[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT), pinned at
commit `ff8913ca900023b4b50b7d0db54fb9c321d7d29f` (2026-12-17, "Ship the sparse-checkout fixture
inside the skill so copy-installed tests pass (#246)"). The upstream project lives at path
`skills/security-audit/` in its own repository; this fork carries that directory as the repository
root so a consumer can mount it as one submodule.

Local deviations from the pinned upstream:

1. **Layout**: only upstream `skills/security-audit/` is carried, flattened to the repository root;
   upstream repository-root files outside it (`bench/`, `containers/`, `.github/`, `CONTRIBUTING.md`,
   `SECURITY.md`, upstream root README) are not carried; this fork keeps its root `LICENSE` and
   `.gitattributes`. Upstream skill documentation that points to `containers/README.md` therefore
   references the upstream repository root, which this fork does not carry.
2. **`SKILL.md`**: the section `Local operation (Daedalus ecosystem)` covers output location, subagent
   mapping, the delegation-driver restriction, the sandbox boundary, the validator/safe-open
   requirement, dependency-check egress, the boundary to diff-scoped code review and workspace
   locking. One sentence in the six-phase output-directory rule points at that section. All other
   text is upstream.
3. **`README.md`**: this file replaces the upstream README; it documents requirements, integration and
   the update recipe.

## Updating from upstream

1. Pick the upstream commit to pin and note it in this README.
2. Fetch `skills/security-audit/` from that commit and copy its files flat to this repository root.
3. Keep the fork-specific files: `LICENSE`, `.gitattributes` and this `README.md`.
4. Re-apply deviation 2 in `SKILL.md` (the `Local operation (Daedalus ecosystem)` section and the
   one-sentence pointer in the six-phase output-directory rule).
5. Run `node --test` for the bundled `.test.cjs` suites: the top-level validators and scripts plus
   `diff-review/`, `unit-review/`, `deps/` and `delegate/`. Upstream CI runs the top-level suites on
   Windows; the `diff-review/`, `unit-review/`, `deps/` and `delegate/` suites use POSIX git/shell
   fixtures and are not verified on Windows. Upstream CI also runs
   `python3 -B delegate/omp-source.test.py` on non-Windows platforms. Record the actual results on
   the platform used.
6. Record the new pin and any behaviour change in the commit message.

## License

[MIT](LICENSE) — upstream copyright Cloudflare, Inc.
