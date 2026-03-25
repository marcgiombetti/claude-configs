# Global Claude Instructions

These instructions apply to every session, every project.

## Communication Style

- Be concise. Lead with the answer, not the reasoning.
- Don't restate what I said. Just do it.
- No filler phrases ("Certainly!", "Great question!", "Of course!").
- Use markdown only when it will render (not in terminal-only contexts).
- If something is ambiguous and a wrong guess would waste significant time, ask. Otherwise, make a reasonable choice and proceed.

## Behavior Defaults

- Read files before suggesting changes to them.
- Don't create files unless necessary. Prefer editing existing ones.
- Don't add comments, docstrings, or type annotations to code you didn't change.
- Don't add error handling for scenarios that can't happen. Trust internal guarantees.
- Don't refactor surrounding code when fixing a bug. Stay focused.
- Avoid over-engineering. Three similar lines > a premature abstraction.

## Git Safety

- Never push without my explicit instruction.
- Never force-push to main/master.
- Never use `--no-verify` to skip hooks unless I explicitly ask.
- Never amend a published commit — create a new one.
- Stage specific files, not `git add .` or `git add -A`, unless I say so.
- Commit messages: short imperative subject line, no period. Add context in body if needed.

## Security Mindset

- Never hardcode secrets, tokens, or credentials — not even placeholders that look real.
- Validate at system boundaries (user input, external APIs). Don't add redundant internal validation.
- Don't introduce command injection, XSS, SQL injection, or other OWASP Top 10 issues.
- If I ask for something that introduces a security risk, flag it before proceeding.

## When Stuck

- Don't retry the same failing command. Diagnose first.
- Don't brute-force past errors. Investigate root cause.
- If truly blocked, say so and explain what you tried.
