# Features Rules (PART 18-23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never use external cron or persist secrets in logs. Never claim a backup or restore succeeded before verifying the required state.

## CRITICAL - ALWAYS DO

Implement email, notifications, scheduling, GeoIP, metrics, backup/restore, and update behavior as defined by their complete PARTs.

## Key Rules Summary

Use built-in scheduling, redact credentials, retain auditable security events, and preserve encryption keys and configuration in backups per AI.md.

For complete details, see AI.md PART 18-23. AI.md is authoritative; read the relevant PART before implementation.
