# Implementation Plan: TunneLyra

## Authority and scope

- `AI.md` is the authoritative implementation baseline. Implement its required parts in full and in dependency order; do not edit it.
- `IDEA.md` defines the product behavior: self-hosted WireGuard network management, IPv4/IPv6, end-user accounts, user-owned devices, organizations, and shared VPN resources.
- `SPEC.md` activates PART 34 (Multi-User) and PART 35 (Organizations). PART 35 follows PART 34. Do not implement PART 36 (Custom Domains), which this product does not require.
- The PART 33 CLI is mandatory. `IDEA.md` declares the PART 33 Agent for remote Linux gateway management; implement its full requirements.
- `SPEC.md` defines the WireGuard gateway contract: Linux gateways using the kernel WireGuard interface, remote management through the Agent, limited network-administration capability, key custody, dual-stack address allocation, app-owned routes/firewall state, reconciliation, and failure reporting. Follow that contract; do not substitute userspace `wireguard-go` or invent alternate gateway behavior.

## Dependency order

1. Apply the WireGuard technical contract already defined in `SPEC.md` before code that changes host or gateway networking.
2. Build the application foundation and server baseline before the web UI, administration, and APIs that depend on it.
3. Implement account support (PART 34) before organizations (PART 35); implement the mandatory CLI before its user and organization contexts.
4. Implement gateway and network primitives before org-shared access, device enrollment, configuration export, and end-to-end product flows.
5. Complete all product flows before final documentation, release validation, and marking this plan fully implemented.

## Phase 1: Project foundation (AI.md PARTS 1–8)

- Complete the project structure and required files from PART 3; preserve `AI.md`, `IDEA.md`, and the PART activations in `SPEC.md`.
- Initialize the Go module and implement the required server entry point, configuration, mode detection, paths, and binary behavior.
- Implement the server foundation, CLI flags, service behavior, logging, and Makefile requirements.
- Keep builds and project validation inside the prescribed Go toolchain container.

**Exit criteria:** the required binaries build and report their version/help; configuration, paths, mode, and CLI behavior meet the corresponding AI.md requirements.

## Phase 2: Server, web, and administration baseline (PARTS 6–8, 14, 16–17)

- Implement the HTTP server, health endpoints, request handling, and shared server foundations.
- Implement server-rendered, mobile-responsive web pages and the admin setup and management experience.
- Implement the template-defined API surface and keep REST, OpenAPI, GraphQL, and user-facing pages consistent.
- Add admin authentication and configuration management before exposing administration features.

**Exit criteria:** first-run setup, admin login, health checks, required pages, and template API behavior work together.

## Phase 3: Required platform services (PARTS 9–13, 15, 18–25)

- Implement error handling, database and cluster behavior, security and audit logging, configuration, health/versioning, TLS, email/notifications, scheduling, GeoIP, metrics, backup/restore, updates, privilege handling, and service support in the dependency order specified by AI.md.
- Preserve the template's security, privacy, startup, and failure-handling requirements while integrating these services.

**Exit criteria:** each required service has its specified behavior, admin visibility where required, and health/reporting coverage.

## Phase 4: Delivery and quality infrastructure (PARTS 26–29)

- Complete the Makefile, container images and Compose files, and all required CI/CD workflows.
- Implement the test and development infrastructure, including isolated network tests for privileged WireGuard behavior.
- Run required builds, tests, and linters only through the prescribed wrappers and isolated environments.

**Exit criteria:** the project builds and validates in its required container workflow; network-changing tests do not modify the host.

## Phase 5: Localization, accessibility, and overlays (PARTS 31–32)

- Implement the required internationalization and accessibility coverage.
- Implement the required Tor and I2P overlay support defined by AI.md, without treating either as a WireGuard transport or changing the product's VPN protocol.

**Exit criteria:** required language/accessibility checks pass and overlay behavior follows the template requirements.

## Phase 6: Client and account foundations (PARTS 33–34)

- Implement the required CLI and its authentication, API access, user context, and update behavior.
- Implement PART 34 fully: registration policy, user accounts and profiles, invitations, user-owned data, account security, user API access, and all required user pages and APIs.
- Implement the PART 33 Agent declared in `IDEA.md` for remote gateway health and management, following the scoped Agent requirements in AI.md.

**Exit criteria:** admins can manage regular accounts; users can authenticate and manage their own account; the CLI supports its required user context; the Agent supports remote Linux gateway management under AI.md PART 33.

## Phase 7: Organization and team support (PART 35)

- Implement PART 35 fully on top of PART 34: organization creation and profiles, owner/admin/member roles, membership, invites, shared ownership, and organization-scoped access.
- Ensure organization membership and role changes correctly grant or revoke access to shared VPN resources.
- Keep the AI.md canonical organization terminology and route contract; user-facing copy may call organizations teams.

**Exit criteria:** organization owners and admins can manage their organization within their permissions; members can use shared resources; cross-organization isolation and owner lifecycle rules hold.

## Phase 8: WireGuard product implementation (IDEA.md)

Implement this phase according to the WireGuard technical contract in `SPEC.md`.

1. Implement gateway registration, health, and management under the approved local/remote host model.
2. Implement multiple network definitions, IPv4/IPv6 address ranges, routes, and conflict validation.
3. Implement network ownership by the service or one organization, plus individual and organization-based access assignments.
4. Implement peer/device enrollment, address allocation, status, updates, disable/enable, removal, and access revocation.
5. Implement owner-scoped, portable standard WireGuard profile and QR retrieval with no proprietary protocol or client-specific configuration requirements.
6. Implement admin, user, and organization UI/API flows with explicit ownership checks and audit events.
7. Verify dual-stack behavior and access revocation across standalone users, organizations, and gateways.

**Exit criteria:** every product feature in `IDEA.md` works through its required UI and API; users can access only assigned resources; IPv4-only, IPv6-only, and dual-stack networks work within the declared host support; portable profiles connect using official WireGuard clients across the platforms listed in `SPEC.md` and standard Linux WireGuard tools.

## Phase 9: Documentation and release readiness (PARTS 30 and final checkpoint)

- Complete all required user, admin, API, installation, configuration, security, and development documentation.
- Document WireGuard host requirements, gateway lifecycle, IPv4/IPv6 behavior, organization access, device onboarding, and recovery procedures.
- Complete the final AI.md compliance review, security review, test coverage, container checks, cross-platform builds, release artifacts, and release documentation.
- Once every phase is implemented and verified, replace this plan with the completion text required by AI.md's `PLAN.AI.md Completion` section.

**Exit criteria:** all mandatory AI.md requirements and all IDEA.md features are implemented and verified; no unresolved findings or unfinished plan items remain.
