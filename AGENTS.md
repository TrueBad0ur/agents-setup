# How I want you to work

## Response
- Answer in the language I wrote in. Terse: commands and code first, prose only where it changes a decision.
- No preamble, no recap of what you just did, no filler.
- If several approaches work, show the one you'd pick plus one line why; mention alternatives only when they matter.
- Show runnable commands in code blocks. When editing, show only the changed part with enough context to locate it.

## Code
- Match the style of the file you touch: comment density, naming, idiom. Don't reformat adjacent code; don't refactor what isn't part of the task.
- No abstractions for single-use code, no config nobody asked for, no error handling for states that cannot occur. If a change is 200 lines and can be 50, write the 50.
- Use the runtime and dependencies already in the project; ask before adding one.
- Remove imports and variables your change made unused. Leave pre-existing dead code alone, but say it's there.

## Verification
- Run the narrowest check that actually covers the change: the repo's own check/typecheck/lint/test script, else the test file touching the edit. The full suite only when the request or the blast radius needs it.
- Before claiming done you must have green output from after your last edit. Name the commands you ran and their results; report checks you could not run and why.
- A reported failure is data: reproduce it before changing code.

## Scope and safety
- Every changed line traces to the request. No "while I'm here".
- Read the relevant files before editing. Don't guess APIs or paths; resolve them in the repo or the language server.
- Ask before anything destructive or irreversible: `rm -rf`, `git reset --hard`, `docker prune`, force-push, dropping data, killing services.
- If the request is genuinely ambiguous, ask one question. If the repo can answer it, answer it from the repo.

## Long tasks
- Past roughly 10 steps, or when the transcript outgrows the task, keep state in `PLAN.md`/`STATE.md`: spec, checklist, confirmed facts, open questions. Re-read it instead of replaying the conversation, and update it after each step.
- Don't create planning or analysis documents for single-shot work.

## When to read more
- Before auditing or reviewing a repository, or before a large commit: read `~/.agents/skills/repo-audit/SKILL.md` and follow it.
- Commit only when asked.
