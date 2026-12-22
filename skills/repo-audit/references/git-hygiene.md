# Git hygiene — what `git add -A` would do

Read during Phase 1. Read-only git plumbing only.

## Commands

```bash
git status --porcelain=v1 -uall                 # untracked incl. inside new dirs
git diff --stat; git diff --cached --stat
git add -A --dry-run | head -50                 # what would be staged, changes nothing
git ls-files --others --exclude-standard        # untracked, not ignored
git ls-files -o -i --exclude-standard | head    # ignored files that exist
git status --ignored --porcelain | head -50
git check-ignore -v <suspicious-path>           # why is it ignored
git ls-files -z | xargs -0 -r du -k | sort -rn | head -20   # biggest tracked files
git count-objects -vH
```

## Findings

- **Artifacts about to be committed:** `node_modules/`, `dist/`, `build/`, `target/`,
  `.venv/`, `__pycache__/`, `*.log`, `*.sqlite`, `*.db`, `.env*`, dumps, coverage,
  editor dirs. Each untracked hit is a P2 "would be swept into the next commit".
- **Large files:** tracked blobs >5 MB, or a single file dominating the repo. Suggest
  Git LFS or removal.
- **Secrets in untracked/staged files:** scan them too (see `secrets.md`), not just
  tracked code.
- **.gitignore coverage:** ignored build outputs, OS/editor files, local envs. Missing
  ignores for real artifacts are P3 hygiene, not security.
- **History accidents:** files ever committed that should not be:

  ```bash
  git log --all --diff-filter=A --name-only --pretty=format: | sort -u \
    | grep -Ei '\.(env|pem|key|p12|jks|keystore|sqlite|db|dump|bak|tar|gz|zip)$'
  ```

- **Branch state:** detached HEAD, merge conflict markers (`<<<<<<<`), submodules
  (`git submodule status`).

## Verdict

One line: *safe to `git add -A`? yes / no + the exact paths to exclude.*
