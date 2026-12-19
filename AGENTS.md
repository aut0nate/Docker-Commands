# Docker Commands Reference

Maintain the learning cheatsheet in [Readme.md](Readme.md). Keep its filename,
existing categories, examples and warnings. Write in British English.
Explain what each command does and mark any placeholders to replace.

## Safe Examples

Check the Docker context with `docker context show`. Distinguish images, containers and volumes. Explain which data survives removal and flag any prune commands. Bind local examples to loopback.

## Verification

Preview the Markdown. Check the contents links against the headings,
code fences, quoting and line continuations. Verify unfamiliar flags
against the relevant command help. No build is required. Do not run
examples against live systems to check the documentation.

## Source Control

Use an isolated branch and worktree. Preserve unrelated edits and history.
Keep secrets, private notes, live data and generated logs out of Git.
Review the full diff and run `git diff --cached --check` after staging.
Obtain explicit approval before merging into `main` and separate approval
before pushing, publishing or deploying.
