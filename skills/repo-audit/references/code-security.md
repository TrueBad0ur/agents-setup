# Code security

Read before Phase 5 when the repo has C/C++, unsafe Rust, FFI, or an HTTP/CLI surface.

## 5a. Automated SAST (pick what is installed)

```bash
semgrep --config=p/security-audit --config=p/owasp-top-ten --error --json -o /tmp/semgrep.json .
semgrep --config=auto .                                  # broader, noisier
bandit -r . -f json -o /tmp/bandit.json                  # Python
ruff check --select S .                                  # Python security rules
eslint . --format json                                   # JS/TS
gosec ./...                                              # Go
staticcheck ./... ; go vet ./...                         # Go
cargo clippy --all-targets -- -D warnings                # Rust
cppcheck --enable=warning,style,performance,portability --inconclusive .   # C/C++
clang-tidy <files> -- -I<include>                        # C/C++ (compile db)
phpstan analyse ; psalm                                  # PHP
spotbugs ; pmd check                                     # Java
```

Treat output as candidates. Verify each hit by reading the enclosing function before
reporting. Deduplicate by root cause.

## 5b. Manual hot spots (where real findings are)

### Memory safety (C/C++/unsafe Rust/FFI)

- unbounded copies: `strcpy/strcat/sprintf/gets/scanf("%s")`; `memcpy(dst, src, len)`
  with a length from input; allocation arithmetic (`n * size` overflow);
- off-by-one in loops/indexing, signedness conversions, truncation to `int`;
- use-after-free / double free / dangling pointers; ownership across callbacks;
- uninitialized reads, unchecked `malloc/read/write` returns;
- format-string bugs (`printf(user_input)`), TOCTOU on file paths;
- Rust: `unsafe {}`, `transmute`, `from_raw_parts`, `get_unchecked`, raw FFI ownership,
  manual `Send/Sync`; `cargo geiger` if available;
- Go: slice bounds, data races (`go test -race`), ignored errors, `defer` in loops.

### Injection / input handling

```bash
grep -rEn --include='*.{js,ts,tsx,py,go,rb,php}' '(\$where|\$regex|\.query\(|\.execute\(|raw\(|f"SELECT|f"INSERT)' .
grep -rEn 'child_process|execSync|spawn\(|popen|os\.system|subprocess\.(run|call|Popen)|shell=True' .
grep -rEn '\beval\(|new Function\(|pickle\.loads|yaml\.load\(|unserialize\(|ObjectInputStream' .
grep -rEn 'dangerouslySetInnerHTML|v-html|innerHTML[[:space:]]*=' .
grep -rEn 'path\.join\(.*(req\.|params|query|body)|os\.path\.join\(.*request' .
grep -rEn 'fetch\(.*(req\.|params|query)|requests\.(get|post)\(.*request' .   # SSRF
grep -rEn 'tarfile\.extractall|ZipFile\(.*extract|unzip' .                   # zip slip
```

For every hit: is the input attacker-controlled? If not, it is not a finding.

### Auth surface (highest value, least toolable)

- enumerate routes (`app.get/post`, `router.*`, Next `route.ts`, gRPC services, CLI);
- for each: auth checked server-side in the handler; authorization checked (does the
  object belong to the caller — IDOR); input validated; response filtered;
- session/cookies: `HttpOnly`, `Secure`, `SameSite`; CSRF on state-changing routes;
- password reset / email change: single-use, expiring, session invalidation;
- admin paths separate; error messages do not enumerate users.

### Crypto and randomness

`md5/sha1`, ECB, static IV, hardcoded keys, `Math.random` for tokens, weak password
hashing (no bcrypt/argon2/scrypt).

### Deserialization and parsers

pickle, unsafe YAML load, Java serialization, PHP unserialize, XML external entities,
image/archive parsers on untrusted input.

### SSRF / path traversal

User-controlled URLs and file paths, redirects, `file://`, cloud metadata endpoints
(`169.254.169.254`).

### Dependencies in code

`curl | sh`, `eval` of remote content, disabled TLS verification
(`rejectUnauthorized:false`, `verify=False`), permissive CORS with credentials.

## Report

One row per root cause, not per hit: `path:line`, reachability, precondition, severity,
smallest fix. Say explicitly which scanners ran and which did not.
