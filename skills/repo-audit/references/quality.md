# Quality — dead code, duplication, complexity

Read during Phase 6.

## Commands

```bash
# dead / unused
knip --no-progress                                   # JS/TS (unused files, exports, deps)
depcheck                                             # unused npm deps
ts-prune | head -50                                  # unused TS exports
vulture . --min-confidence 80                        # Python
deadcode ./... ; staticcheck -checks U1000 ./...     # Go
cargo machete ; cargo +nightly udeps                 # Rust
# duplication
jscpd --threshold 5 --min-tokens 50 --reporters console .
# complexity
lizard -w -C 15 . ; radon cc -s -a . ; gocyclo -over 15 .
```

`knip` and `depcheck` need `node_modules` to be accurate; without them, results are
false positives — skip and say so.

## Manual checks

- unused exports/functions: confirm with `lsp references` or repo-wide grep before
  calling dead — reflection, routes, DI and string keys are common;
- commented-out code blocks, `TODO/FIXME/HACK/XXX`, deprecated shims kept "just in case";
- duplicated logic across modules (same validation/parsing copy-pasted 3+ times);
- god files/functions (>500 LOC / cyclomatic >15), deep nesting, boolean parameter soup;
- stale feature flags, unreachable branches, dead config keys, orphan migrations;
- tests: deleted code still covered, or no tests for changed paths (report, don't run).

## Thresholds

Duplication >5% (jscpd), cyclomatic complexity >15, files >500 LOC, internal unused
exports. Report counts plus the top offenders, not the full list.
