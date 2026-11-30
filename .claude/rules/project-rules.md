# Project Structure Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never place a Dockerfile in the root of this Go project. Never commit generated runtime config, secrets, data, logs, or build output.

## CRITICAL - ALWAYS DO

Use MIT licensing and preserve required dependency notices. Keep source under src/ and runtime data in OS-specific config, data, cache, log, and backup directories.

## Key Rules Summary

Resolve project variables from IDEA.md before fallbacks. Support Linux, macOS, Windows, FreeBSD and amd64/arm64. Follow the Part 4 native and container path maps.

For complete details, see AI.md PART 2, 3, 4. AI.md is authoritative; read the relevant PART before implementation.
