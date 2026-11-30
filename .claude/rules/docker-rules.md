# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

Never put Dockerfile in the project root. Never include credentials, runtime volumes, or unrelated host files in the image.

## CRITICAL - ALWAYS DO

Dockerfiles and Compose files belong under docker/. Keep runtime volumes separate from the image.

## Key Rules Summary

Use the prescribed toolchain/runtime separation, minimal privilege, OCI annotations, health checks, and application-owned rootfs overlays.

For complete details, see AI.md PART 27. AI.md is authoritative; read the relevant PART before implementation.
