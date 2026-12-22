# Secrets

Read during Phase 2.

## Tools

```bash
gitleaks git . --redact --report-format json --report-path /tmp/gitleaks.json 2>/dev/null
gitleaks dir . --redact 2>/dev/null                  # worktree only (v8.19+)
trufflehog git "file://$PWD" --json --only-verified 2>/dev/null | head -50
```

`gitleaks detect` still works as an alias of `gitleaks dir`/`git` in v8.19+, but warns.

## Fallback greps (no tools installed)

```bash
grep -rInE --exclude-dir={.git,node_modules,vendor,dist,build,target,.venv} \
  '(api[_-]?key|secret|token|passwd|password|private[_-]?key|access[_-]?key)[[:space:]]*[:=][[:space:]]*["'"'"'][^"'"'"']{12,}' . | head -50
grep -rInE --exclude-dir={.git,node_modules,vendor} 'BEGIN (RSA|OPENSSH|EC|PGP) PRIVATE KEY' .
find . -name '.env*' -not -path '*/node_modules/*' -not -path '*/.git/*'
```

## Rules

- Never print the value. `path:line` + masked (`AKIA…XXXX`, `sk-…7f3a`).
- A committed secret is **P0**: rotate it, then purge history. A secret only in an
  untracked `.env` is P1 hygiene (one `git add -A` away from P0).
- Filter false positives before reporting: test fixtures, documented example keys,
  `example`/`changeme`/`xxx` placeholders, public observable values (Stripe `pk_`,
  Firebase config), hashes that are not credentials.
- Check `.gitignore` actually covers the `.env` files you found.
- Grep is noisy: 50 hits is a sample, not a count. Say "sampled", not "N secrets".

## Report shape

| Location | Kind | In git history | Action |
|---|---|---|---|
| `src/config.ts:12` | AWS access key | yes (`a1b2c3d`) | rotate, purge, P0 |
