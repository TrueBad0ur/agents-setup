# Dependencies — CVEs and freshness

Read during Phase 3. Run from the manifest directory.

## Matrix

| Ecosystem | CVEs | Freshness |
|---|---|---|
| Node (npm/pnpm/yarn/bun) | `npm audit --omit=dev --json` / `pnpm audit --json` / `yarn npm audit --json` / `bun audit` | `npm outdated --json` / `pnpm outdated` / `bun outdated` |
| Python | `pip-audit -r requirements.txt` (or `pip-audit` in venv) | `pip list --outdated` / `uv pip list --outdated` / `poetry show --outdated` |
| Go | `govulncheck ./...` | `go list -m -u all` |
| Rust | `cargo audit` | `cargo outdated` |
| Ruby | `bundle audit check --update` | `bundle outdated` |
| PHP | `composer audit` | `composer outdated --direct` |
| Java | `mvn org.owasp:dependency-check-maven:check` / `gradle dependencyCheckAnalyze` | `mvn versions:display-dependency-updates` / `gradle dependencyUpdates` |
| Any | `osv-scanner scan source -r .` (v2) or `osv-scanner --recursive .` (v1); `trivy fs --scanners vuln .`; `grype dir:.` | registry API |

## Freshness without tools

- lockfile mtime and age; deps pinned to exact old versions;
- `latest`/`*` ranges; deprecated packages; abandoned repos (no release in 2+ years);
- direct deps far behind majors (`npm outdated`).

## Lookup

```bash
curl -s https://api.deps.dev/v3/systems/npm/packages/react | head -c 800
# systems: npm, pypi, cargo, go, maven, nuget
```

## Report

Per ecosystem: total deps, direct/transitive, outdated major/minor/patch, CVE counts by
severity, top 5 actionable upgrades, and **whether a runtime-reachable critical CVE
exists**. Distinguish dev-only from production dependencies — a dev-only CVE is P3, not
P0. Cite the CVE id and the affected range; do not call a package vulnerable without
both.
