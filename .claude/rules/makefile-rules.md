# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never use Makefile targets from CI/CD. Never build Go directly on the host.

## CRITICAL - ALWAYS DO

The Makefile is the local development entry point and keeps build output outside the checkout.

## Key Rules Summary

Follow the Go-specific targets and container patterns in AI.md and memory conventions.

For complete details, see AI.md PART 26. AI.md is authoritative; read the relevant PART before implementation.
