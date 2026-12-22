# agents-setup

My agent system prompt and reusable skills.

## Contents

- [AGENTS.md](AGENTS.md) — personal system prompt: response style, code conventions, verification, scope/safety, git rules.
- [skills/repo-audit](skills/repo-audit/SKILL.md) — read-only repository audit skill: code security, secrets, dependencies and container freshness, CVEs, git hygiene, dead/duplicated code and performance, with a prioritized report template.

## Install

```bash
cp AGENTS.md ~/.agents/AGENTS.md
cp -r skills/repo-audit ~/.agents/skills/
```

## License

BSD 3-Clause — see [LICENSE](LICENSE).
