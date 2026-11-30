# Project SPEC

Project: tunnelyra
Role: Efficient loader for AI.md

⚠️ **THIS FILE IS AUTO-LOADED EVERY CONVERSATION. FOLLOW IT EXACTLY.** ⚠️

- `AI.md` is the implementation source of truth and is read-only.
- `IDEA.md` defines product behavior; `SPEC.md` overrides `AI.md` when it addresses a rule.
- Read the relevant `.claude/rules/*.md` and AI.md PART before implementing.
- Never guess about product behavior, security, paths, or configuration.
- Keep source and documentation changes inside this project.
- Never run Go directly on the host; use the prescribed toolchain container and project Makefile.
- Preserve existing work and run the checks required by the project instructions before claiming completion.

## First Turn

On every new conversation or after context compaction, read the relevant rule files and verify requirements against `AI.md`.

## Sources

- `AI.md` — full implementation rules
- `IDEA.md` — product scope and behavior
- `SPEC.md` — product-specific overrides and optional-part activation
- `PLAN.AI.md` — implementation phases and exit criteria
