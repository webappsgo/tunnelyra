# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never use strconv.ParseBool. Never expose secret values in logs, CLI output, API responses, or health responses. Never write application settings into the wrong owning file.

## CRITICAL - ALWAYS DO

Configuration files are node-local or area-owned according to Part 5. Secrets belong in secrets.yml and are mode 0600.

## Key Rules Summary

Use config.ParseBool/ParseBoolOrDefault for boolean values. Validate and normalize every configured route and filesystem path. Read Parts 6 and 12 before implementing their behavior.

For complete details, see AI.md PART 5, 6, 12. AI.md is authoritative; read the relevant PART before implementation.
