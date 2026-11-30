# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never install toolchains inline in workflow steps. Never use unpinned third-party actions or skip vulnerability checks.

## CRITICAL - ALWAYS DO

Use CI/CD provider conventions selected from the Git remote and follow the complete Part 28 requirements.

## Key Rules Summary

Keep CI commands explicit, use Renovate, and apply the prescribed provider-specific workflow and security gates.

For complete details, see AI.md PART 28. AI.md is authoritative; read the relevant PART before implementation.
