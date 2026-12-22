# Repo audit — <repo> @ <sha>, <date>

Scope: <what was audited> · Mode: <quick/standard/deep> · Tools available: <list>

## Verdict

One paragraph: ship / ship with fixes / do not ship, and why.

## Summary

| Area | Status | P0 | P1 | P2 | Notes |
|---|---|---|---|---|---|
| Secrets | | | | | |
| Dependencies/CVEs | | | | | |
| Containers/IaC | | | | | |
| Code security | | | | | |
| Git hygiene | | | | | |
| Dead code/duplication | | | | | |
| Performance | | | | | |

## Findings (ordered by severity)

### P0 — <title>

- Evidence: `path:line` — <what and why>
- Impact: <reachable? precondition>
- Fix: <one concrete action>

## Dependency and image freshness

<per ecosystem: outdated counts, top upgrades, CVE table by severity>

## Git hygiene

Safe to `git add -A`: yes/no. Paths to exclude: …

## Dead code / duplication / complexity

<counts + top offenders>

## Coverage and limits

- Tools missing: …
- Not scanned: <vendored code, generated code, infra, mobile, …>
- Hypotheses not verified: …
- Network used for: osv.dev/deps.dev/registry APIs

## Appendix

Commands run, tool versions, artifact paths (`/tmp/*.json`).
