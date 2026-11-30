# AI Assistant Rules (PART 0, 1)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never guess about requirements, values, paths, or security. Never trust unvalidated input or expose secrets. Never use host Go tooling; use the prescribed container workflow.

## CRITICAL - ALWAYS DO

AI.md is read-only; implement the product behavior in IDEA.md and follow SPEC.md overrides. Read each relevant PART completely before working.

## Key Rules Summary

Validate all inputs, parameterize database queries, encode output, protect browser mutations with CSRF, rate-limit public endpoints, and keep user-facing errors free of internals.

For complete details, see AI.md PART 0, 1. AI.md is authoritative; read the relevant PART before implementation.
