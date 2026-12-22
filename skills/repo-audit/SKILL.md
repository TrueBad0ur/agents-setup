---
name: repo-audit
description: Audit or review a repository end to end — code security (memory safety, injection, authz, secrets), dependency and container-image freshness, known CVEs, git hygiene (what `git add -A` would sweep in), dead/duplicated code, obvious performance problems. Read-only, evidence-backed, produces a prioritized report. Use when asked to audit or review a codebase, before shipping, or before a large commit.
---

# repo-audit

One read-only pass over the repo at the current working directory, any stack. The output
is a prioritized report with `path:line` evidence and an honest coverage section — not a
wall of tool output, not a lecture.

Phase detail lives in `references/`. Read only the file a phase names, at the moment it
names it; skip files whose trigger does not match the repo.

## Rules

1. **Read-only.** No edits, no `git add/commit/stash/clean`, no project code, tests,
   migrations or state-changing containers. `git add -A --dry-run` is allowed.
2. **Evidence or hypothesis.** Every finding cites `path:line` and why. Code you did not
   open this session is `[hypothesis]`.
3. **Never print a secret value.** `path:line` plus masked value (`AKIA…XXXX`).
4. **Tools are optional.** Detect what is installed and use the manual fallback. Never
   install tools, never `npm install` just to scan.
5. **Network only for CVE/freshness data** (osv.dev, deps.dev, registries, scanner rule
   downloads). Say so in the report.
6. **No fixes unless asked.** The deliverable is the report; offer patches afterwards.
7. **Style nits are not security.** Correctness/security and maintainability go in
   different sections.

## Modes

| Mode | Trigger | Phases |
|---|---|---|
| quick | <5k LOC, or "quick look" | 0, 1, 2, 8 |
| standard | default | all, one pass |
| deep | security-sensitive, >50k LOC, or asked | all + parallel slices |

Ask only when the repo is huge (>100k LOC) or the user named a narrower target.

## Phase 0 — recon (5 minutes)

```bash
ROOT=$(git rev-parse --show-toplevel 2>/dev/null || pwd); cd "$ROOT"
printf 'root=%s\n' "$ROOT"
find . -maxdepth 3 \( -name package.json -o -name pnpm-lock.yaml -o -name yarn.lock \
  -o -name bun.lock -o -name Cargo.toml -o -name go.mod -o -name pyproject.toml \
  -o -name requirements*.txt -o -name Gemfile -o -name composer.json \
  -o -name '*.csproj' -o -name pom.xml -o -name build.gradle* -o -name CMakeLists.txt \
  -o -name meson.build \) -not -path '*/node_modules/*' -not -path '*/vendor/*' | sort
find . -maxdepth 4 \( -iname 'Dockerfile*' -o -iname 'docker-compose*' -o -name '*.tf' \
  -o -name 'Chart.yaml' -o -name 'kustomization.yaml' \) -not -path '*/node_modules/*' | sort
ls .github/workflows .gitlab-ci.yml Jenkinsfile 2>/dev/null
git ls-files | wc -l; du -sh .git 2>/dev/null; git log -1 --format='%h %s (%ci)'
```

Record: stack(s), package managers, lockfiles, CI, deploy target, repo age, branch
state. Pick the mode, then work the phases in order.

## Phase 1 — git hygiene

```bash
git status --porcelain=v1 -uall; git diff --stat; git diff --cached --stat
git add -A --dry-run | head -50
git ls-files --others --exclude-standard | head -50
git status --ignored --porcelain | head -50
git count-objects -vH
```

Verdict line required: *safe to `git add -A`? yes/no + the exact paths to exclude*.
Full command set, artifact patterns, large-blob and history checks:
**read `references/git-hygiene.md`.**

## Phase 2 — secrets

```bash
gitleaks git . --redact 2>/dev/null                 # history + worktree
trufflehog git "file://$PWD" --json --only-verified 2>/dev/null | head -50
find . -name '.env*' -not -path '*/node_modules/*' -not -path '*/.git/*'
```

A committed secret is **P0**: rotate, then purge history. Fallback greps, masking rules
and false-positive filters: **read `references/secrets.md`.**

## Phase 3 — dependencies

| Ecosystem | CVEs | Freshness |
|---|---|---|
| Node | `npm audit --omit=dev --json` / `pnpm audit` | `npm outdated --json` |
| Python | `pip-audit -r requirements.txt` | `pip list --outdated` / `uv pip list --outdated` |
| Go | `govulncheck ./...` | `go list -m -u all` |
| Rust | `cargo audit` | `cargo outdated` |
| Ruby / PHP / Java | `bundle audit` / `composer audit` / OWASP dep-check | `bundle outdated` / `composer outdated` / `versions:display-dependency-updates` |
| Any | `osv-scanner scan source -r .`, `trivy fs --scanners vuln .`, `grype dir:.` | deps.dev API |

Report per ecosystem: deps, outdated major/minor/patch, CVE counts by severity, top 5
upgrades, and whether a runtime-reachable critical CVE exists. Distinguish dev-only from
production. Full matrix and freshness heuristics: **read `references/deps.md`.**

## Phase 4 — containers and IaC

```bash
trivy config . ; trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL .
hadolint Dockerfile* ; checkov -d . --compact ; docker scout cves <image>
```

Checklist: pinned tag or digest, non-root runtime, multi-stage, `.dockerignore`, no
secrets in `ARG`/`ENV`/layers, no `curl | sh`, pinned package installs, compose
(`privileged`, host network/PID, docker socket, exposed DB ports). Details:
**read `references/containers-iac.md`.**

## Phase 5 — code security

```bash
semgrep --config=p/security-audit --config=p/owasp-top-ten --error --json -o /tmp/semgrep.json .
bandit -r . -f json -o /tmp/bandit.json ; ruff check --select S .
gosec ./... ; cargo clippy --all-targets -- -D warnings ; cppcheck --enable=warning,performance --inconclusive .
```

Treat scanner output as candidates: verify each hit by reading the enclosing function,
deduplicate by root cause. Manual hot spots are where the real findings are — memory
safety, injection, authz/IDOR, crypto, deserialization, SSRF. Read
**`references/code-security.md`** before Phase 5 whenever the repo contains C/C++,
unsafe Rust, FFI, or an HTTP/CLI surface.

## Phase 6 — quality

```bash
knip --no-progress ; depcheck ; vulture . --min-confidence 80
deadcode ./... ; staticcheck -checks U1000 ./... ; cargo machete
jscpd --threshold 5 --min-tokens 50 --reporters console .
lizard -w -C 15 . ; radon cc -s -a . ; gocyclo -over 15 .
```

Thresholds: duplication >5%, complexity >15, files >500 LOC, internal unused exports.
Confirm "dead" with `lsp references` or repo-wide grep before reporting it — reflection,
routes, DI and string keys are common. Full checks: **read `references/quality.md`.**

## Phase 7 — performance

Heuristics: N+1 queries, unbounded queries and missing indexes, blocking I/O in request
paths, allocations/copies in loops, unbounded concurrency and missing timeouts,
repeated identical expensive calls, image/layer bloat. Report only what you can point
at with `path:line` and why it matters at this scale. Full list:
**read `references/performance.md`.**

## Phase 8 — report

Write to chat; a file only if asked. Template:
**read `assets/report-template.md`.** Mandatory sections: verdict, summary table,
findings by severity with evidence, dependency/image freshness, git-hygiene verdict,
quality counts, and **Coverage and limits** (tools missing, not scanned, hypotheses).

Severity mapping:

- **P0** — committed secret; remotely reachable memory-safety bug; critical CVE in a
  runtime path; auth bypass/IDOR on sensitive data; RCE.
- **P1** — high CVE with a plausible path; injection requiring auth; SSRF; unsafe
  deserialization; missing authz on non-critical data.
- **P2** — medium CVE; outdated major with breaking risk; missing validation;
  dangerous defaults; git hygiene that would leak artifacts.
- **P3** — low CVE; dead code; duplication; complexity; minor freshness.

## Parallelization

For a large repo split into three read-only slices and merge: **security** (Phases 2, 5),
**supply-chain** (3, 4), **quality** (1, 6, 7). Each returns
`{severity, category, path, line, evidence, impact, fix}`. The lead deduplicates,
re-verifies reachable claims, writes the report. No builds, no full test suites.

## Gotchas

- `npm audit` needs the lockfile, not `node_modules`, but needs network; in a monorepo
  run it from each package, not the root.
- `gitleaks detect` is renamed in v8.19+ (`gitleaks git` / `gitleaks dir`); the old verb
  is an alias and warns on stderr.
- `semgrep --config=auto` and `--config=p/...` **download rules** (~seconds to minutes,
  network). On >50k LOC expect minutes; it fails loudly offline, not silently.
- `trivy fs --scanners vuln` pulls a vulnerability DB (~100 MB) on first run; offline
  only if the DB is already cached.
- `knip` / `depcheck` without `node_modules` report false "unused"; either install or
  skip them and say so in coverage.
- `lsp references` exists only with a running language server; otherwise grep and mark
  the claim `[hypothesis]`.
- Vendored (`vendor/`, `third_party/`) and generated code: exclude from findings, list
  under "not scanned".
- `git add -A --dry-run` on a repo with large untracked trees prints thousands of lines;
  pipe through `head`.
- Docker/registry commands need network and credentials; a `docker scout` failure is
  "not checked", not "clean".

## Anti-patterns

- Don't dump raw scanner output; summarize and verify.
- Don't call a dependency "vulnerable" without the CVE id and affected range.
- Don't flag every `eval`/`exec` — check whether input is attacker-controlled.
- Don't propose rewrites; propose the smallest fix with evidence.
- Don't claim "no vulnerabilities" — claim "no findings in what was checked" and list
  what was not checked.

## Definition of done

Every finding has `path:line` and a severity from the table; the summary table matches
the findings; coverage names missing tools, unscanned areas and unverified hypotheses;
the git-hygiene verdict lists exact paths. Then stop — no fixes.
